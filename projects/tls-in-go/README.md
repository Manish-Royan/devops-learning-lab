# Project: tls-in-go

A small Go project that creates my own Certificate Authority (CA), signs certificates with it, and uses those certificates in an HTTPS server and client. It also covers mutual TLS (mTLS), where the client proves its identity too.

I built it to understand what happens behind the padlock in a browser. Go's `crypto/tls` package already does the TLS protocol, so this project focuses on the part that is easy to get wrong: creating keys and certificates, and deciding who to trust. I wrote the certificate functions, the CLI and the test programs.


> ⚠️ NOTE: This is a learning project, not production software. I am not re-implementing the TLS protocol (Go's `crypto/tls` does that). I am simply building the certificate side of it, the same job `openssl` / `mkcert` / `cfssl` do.

---

## What the program does

The `tls` command creates certificates from a config file:

1. `tls create ca` creates a private key and a self-signed CA certificate.
2. `tls create cert --name <name>` creates a new key and a certificate for that name, signed by the CA.
3. `test-server` serves HTTPS with the certificate. With `-mtls` it also demands a client certificate.
4. `test-client` makes an HTTPS request, and trusts only the CA created by my tool.

Everything runs on localhost. No public domain or internet access is needed.

---

## Key words

| Word | What it means |
|---|---|
| **Private key** | A secret number that stays on one machine. It is used to sign things and to prove that you are the owner of a certificate. |
| **Public key** | The matching half of a private key. It can be shared freely and is stored inside the certificate. |
| **Certificate** | A document that binds a public key to an identity (a name, organisation, DNS names) and has a validity period. It is signed by someone else. |
| **CA (Certificate Authority)** | The party that signs certificates. Its certificate says *"I vouch for the certificates I signed"*. |
| **Self-signed** | A certificate that signs itself. The CA certificate is self-signed, because nobody is above it. |
| **Signed by a CA** | The CA's private key was used to sign the certificate. Anyone who trusts the CA can verify that signature. |
| **SAN (Subject Alternative Name)** | The list of DNS names or IP addresses a certificate is valid for. Modern clients check this list, not the common name. |
| **Trust store** | The list of CA certificates a client accepts. Browsers ship with a big built-in list. My client trusts only `ca.crt`. |
| **Handshake** | The first messages between client and server, where they agree on encryption and check certificates. |
| **mTLS (mutual TLS)** | A TLS handshake where the client also presents a certificate, so the server knows who is connecting. |

---

## How trust works

A certificate is only trusted if a chain of signatures leads back to a CA the client already trusts. In this project the chain is short:

```mermaid
flowchart TD
    CA["CA certificate (ca.crt)<br/>self-signed, CA:TRUE<br/>key stays on my machine"]
    SRV["Server certificate<br/>go-demo.localtest.me<br/>signed with the CA key"]
    CLI["Client certificate<br/>go-demo-client.localtest.me<br/>signed with the CA key"]
    TRUST["Client trust store<br/>contains ca.crt only"]

    CA -->|"signs"| SRV
    CA -->|"signs"| CLI
    TRUST -.->|"contains"| CA
```

When a client gets the server certificate, it checks four things:

1. The signature is valid, and it was made by the CA key matching `ca.crt`.
2. The current date is between `NotBefore` and `NotAfter`.
3. The hostname in the URL is listed in the certificate's SAN list.
4. The certificate is allowed to be used as a server (`ExtKeyUsage: ServerAuth`).

If any check fails, Go returns an error and no request is sent.

---

## The TLS handshake

This is a simplified view of TLS 1.3, showing only the parts that matter for certificates:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (versions and cipher options)
    S->>C: ServerHello, server certificate, handshake signature
    Note over C: check the chain against ca.crt<br/>check hostname in SAN<br/>check dates and ServerAuth
    C->>S: Finished (key agreement done)
    S->>C: Finished
    Note over C,S: Encrypted HTTP request and response
```

The handshake gives two things: the server is who it claims to be, and the traffic is encrypted with keys that only the two sides know.

### Adding mTLS

With mTLS the server asks for a certificate, and the client has to answer:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello
    S->>C: ServerHello, server certificate
    S->>C: CertificateRequest (send your certificate)
    C->>S: client certificate and proof of its private key
    Note over S: check client certificate against ClientCAs<br/>no valid certificate means the handshake fails
    S->>C: Finished
    C->>S: Finished
    Note over C,S: Encrypted request, server knows the client name
```

Both sides now know each other's identity. In this project, the `/whoami` endpoint reads the client name from the verified certificate.

---

## Project layout

```
tls-in-go/
├── tls.yaml                    what the CA and certificates look like
├── cmd/tls/main.go             starts the CLI
├── cmd/test-server/main.go     HTTPS server with optional mTLS
├── cmd/test-client/main.go     HTTPS client that trusts ca.crt
├── pkg/cmd/root.go             root command and the "create" group
├── pkg/cmd/ca.go               "tls create ca"
├── pkg/cmd/cert.go             "tls create cert"
├── pkg/cert/config.go          reads tls.yaml into Go structs
├── pkg/cert/types.go           the structs that match tls.yaml
├── pkg/cert/x509.go            CreateCACert and CreateCert (the core)
├── pkg/cert/pem.go             PEM to x509.Certificate
└── pkg/key/rsa.go              RSA key generation and PEM conversion
```

The packages depend on each other in one direction only:

```mermaid
flowchart LR
    CMD["cmd/tls"] --> PCMD["pkg/cmd"]
    PCMD --> PCERT["pkg/cert"]
    PCERT --> PKEY["pkg/key"]
    PCERT --> YAML["yaml.v3"]
    PCMD --> COBRA["cobra"]
```

`pkg/key` knows nothing about certificates. It only creates keys and converts them. `pkg/cert` builds certificates on top of keys. `pkg/cmd` handles flags and output, and calls `pkg/cert`. This keeps the logic that matters testable without the command line.

---

## Code walkthrough

### 1. The config file (`tls.yaml`)

```yaml
caCert:
  serial: 1
  validForYears: 10
  subject:
    commonName: CA Certificate
certs:
  go-demo.localtest.me:
    serial: 1
    validForYears: 1
    dnsNames: ["go-demo.localtest.me", "go-demo-2.localtest.me", "localhost"]
    subject:
      commonName: go-demo.localtest.me
```

The YAML describes what to create. It does not create anything itself. `config.go` reads it with `KnownFields(true)`, so a typo such as `dnsName` instead of `dnsNames` produces an error instead of being silently ignored.

### 2. Keys (`pkg/key/rsa.go`)

`CreateRSAPrivateKey` calls `rsa.GenerateKey` with 2048 bits. The key is converted to PEM text (`-----BEGIN RSA PRIVATE KEY-----`) so it can be saved as a file. `PrivateKeyPemToRSA` does the reverse when the CA key is read back.

### 3. Shared template (`pkg/cert/x509.go`, `newTemplate`)

Every certificate starts from an `x509.Certificate` template. `newTemplate` fills in the parts that CA and normal certificates have in common:

- the serial number
- the subject (country, organisation, common name, and so on)
- `NotBefore` (now) and `NotAfter` (now plus the validity in years)

The subject fields come from YAML as plain strings, but `pkix.Name` expects lists. The helper `emptyToNil` returns an empty list for an empty field, so the certificate does not contain an empty entry such as `O=""`.

### 4. Creating the CA (`CreateCACert`)

```mermaid
flowchart TD
    A["tls create ca"] --> B["load tls.yaml"]
    B --> C["newTemplate: serial, dates, subject"]
    C --> D["IsCA = true<br/>KeyUsage = CertSign and DigitalSignature"]
    D --> E["generate 2048-bit RSA key"]
    E --> F["x509.CreateCertificate<br/>parent = template (self-signed)"]
    F --> G["writeFiles<br/>ca.key with 0600<br/>ca.crt with 0644"]
```

The important line is:

```go
der, err := x509.CreateCertificate(rand.Reader, template, template, &privateKey.PublicKey, privateKey)
```

The second `template` is the parent. It is the same certificate, so the CA signs itself. `IsCA` and `CertSign` tell clients that this certificate is allowed to sign other certificates. Without them, Go refuses to build a chain through it.

### 5. Creating a signed certificate (`CreateCert`)

```mermaid
flowchart TD
    A["tls create cert --name X"] --> B["load tls.yaml and find X"]
    B --> C["read ca.key and ca.crt"]
    C --> D["PrivateKeyPemToRSA and PemToX509"]
    D --> E{"is the CA certificate<br/>IsCA = true?"}
    E -->|no| ERR["error: not a CA"]
    E -->|yes| F["newTemplate plus DNSNames<br/>ExtKeyUsage = ServerAuth and ClientAuth"]
    F --> G["generate a new 2048-bit key for X"]
    G --> H["x509.CreateCertificate<br/>parent = CA certificate<br/>signed with CA private key"]
    H --> I["writeFiles<br/>X.key with 0600<br/>X.crt with 0644"]
```

The line that makes the certificate trusted is:

```go
der, err := x509.CreateCertificate(rand.Reader, template, caCertParsed, &privateKey.PublicKey, caPrivateKey)
```

The new certificate's key is `privateKey`, which is generated fresh for it. The signature is made with `caPrivateKey`, the CA's key. Two things are kept apart on purpose:

- the **key that identifies X** (`X.key`, stays with the server or client it belongs to)
- the **key that signs** (`ca.key`, stays with the CA)

The normal certificates also get `ExtKeyUsage` with both ServerAuth and ClientAuth. That is why the same kind of certificate works for the HTTPS server and for the mTLS client. The CA certificate does not get it, because it is only used to sign.

### 6. Writing the files (`writeFiles`)

Keys and certificates are written with different permissions:

| File | Permission | Why |
|---|---|---|
| `*.key` | `0600` (`-rw-------`) | Only the owner can read a private key |
| `*.crt` | `0644` (`-rw-r--r--`) | A certificate is public information |

`os.Chmod` runs after `os.WriteFile`, because `WriteFile` only applies the permission when it creates a new file. If a key file already existed, its old permissions would stay.

### 7. The CLI (`pkg/cmd`)

- `root.go` creates the `tls` command and the `create` group. The `--config` flag is a *persistent* flag, so `tls create ca -c other.yaml` and `tls create cert -c other.yaml` both get it.
- `ca.go` reads the config and calls `CreateCACert`. The defaults are `ca.key` and `ca.crt`.
- `cert.go` looks up `--name` in the `certs:` section. If the name is missing, the error lists the names that do exist. It also reads the CA key and CA certificate (defaults `ca.key` and `ca.crt`, changeable with `--ca-key` and `--ca-cert`), and then calls `CreateCert`.

### 8. Test server (`cmd/test-server`)

Without `-mtls` the server uses `ListenAndServeTLS` with the certificate and key files. With `-mtls` it also sets:

```go
tlsConfig.ClientCAs = pool                              // which CAs are trusted for clients
tlsConfig.ClientAuth = tls.RequireAndVerifyClientCert   // no valid client certificate, no connection
```

`/whoami` reads `r.TLS.VerifiedChains`. That slice only contains something after Go has verified the client certificate, so the name it prints is trustworthy.

### 9. Test client (`cmd/test-client`)

The client builds a `CertPool` with only `ca.crt` and sets it as `RootCAs`. Go's default trust store is never used. If `-cert` and `-key` are given, the client sends that certificate during the handshake.

---

## Running it

```bash
go mod tidy
mkdir -p bin
go build -o bin/tls ./cmd/tls
go build -o bin/test-server ./cmd/test-server
go build -o bin/test-client ./cmd/test-client

./bin/tls create ca
./bin/tls create cert --name go-demo.localtest.me
./bin/tls create cert --name go-demo-client.localtest.me
```

Look at the CA and the server certificate with `openssl`:

```bash
openssl x509 -in ca.crt -noout -text | head -30
openssl x509 -in go-demo.localtest.me.crt -noout -subject -issuer -ext subjectAltName
openssl verify -CAfile ca.crt go-demo.localtest.me.crt go-demo-client.localtest.me.crt
```

`openssl verify` should print `OK` for both certificates. The issuer of the server certificate should match the subject of the CA.

### TLS mode

```bash
./bin/test-server                          # terminal 1
./bin/test-client                          # terminal 2: works
curl --cacert ca.crt https://localhost:8443/
curl https://localhost:8443/               # fails: curl does not trust my CA
```

### mTLS mode

Stop the server and start it with `-mtls`:

```bash
./bin/test-server -mtls
./bin/test-client -url https://localhost:8443/whoami \
  -cert go-demo-client.localtest.me.crt -key go-demo-client.localtest.me.key   # works
./bin/test-client -url https://localhost:8443/whoami                          # rejected
```

---

## What I checked

<img width="1920" height="1080" alt="Screenshot From 2026-12-06 17-05-35" src="https://github.com/user-attachments/assets/e40d2852-49a3-41fc-a588-7f8a79554fd4" />

I tested the project by running the commands in a terminal, including the failure cases. The results below come from the real output.

| Check | Expected | Result |
|---|---|---|
| `openssl verify` on server and client certificate | both OK | OK |
| CA has `CA:TRUE` and `Certificate Sign` | yes | yes |
| `test-client` in TLS mode | `200 OK`, body `it's working` | yes |
| `curl --cacert ca.crt` | works | works |
| `curl` without `--cacert` | fails with an unknown issuer error | fails, exit code 60 |
| connect to `127.0.0.1` | fails, no IP in SAN | fails |
| `test-client` in mTLS mode with a client certificate | `your common name is go-demo-client.localtest.me` | yes |
| `test-client` in mTLS mode without a certificate | rejected | `certificate required` |
| client certificate from a different CA | rejected | `unknown certificate authority` |
| CA key that does not match the CA certificate | error, no certificate created | `provided PrivateKey doesn't match parent's PublicKey` |
| unknown certificate name | error that lists the valid names | yes |

---

## Limitations 
- Keys are not encrypted on disk. Real systems protect them with a passphrase or a secrets manager.
- Serial numbers are set by hand in `tls.yaml`. Two certificates from the same CA must not reuse a serial, and a real CA tracks this automatically.
- There is no revocation. A stolen key stays valid until it expires.
- Let's Encrypt is not included. It needs a public domain and a publicly reachable server, which a laptop does not have.
