# Day 15: TLS, Certificates, and Trust

TLS protects network communication by authenticating peers and establishing keys for encrypted data transfer. “SSL” is an older name; modern systems should use TLS.

## High-level TLS handshake

In a typical TLS connection, the client and server negotiate protocol parameters and cryptographic algorithms. The server presents a certificate, and the client validates its chain, identity, validity period, and other applicable constraints. The handshake establishes shared traffic keys, which are used for authenticated encryption. Exact details differ by TLS version and cipher suite; modern TLS does not simply encrypt a session key with the server's public key in every handshake.

## Certificates and trust chain

A certificate binds an identity (such as a DNS name) to a public key and contains a signature from an issuer. A certificate signing request (CSR) contains a public key and requested identity information; the corresponding private key remains with its owner. A certificate authority verifies the request according to its policy and signs a certificate.

A typical trust chain is:

1. Root CA certificate trusted by the client.
2. Optional intermediate CA certificate(s).
3. Leaf/server certificate for the service identity.

The client verifies signatures through the chain and checks that the requested hostname matches the certificate's subject alternative names.

## Symmetric and asymmetric cryptography

- Symmetric cryptography uses the same secret key for encryption and decryption and is efficient for application data.
- Asymmetric cryptography uses a public/private key pair for functions such as authentication and digital signatures; TLS handshake mechanisms vary by version and key exchange.

## Kubernetes context

Kubernetes commonly uses TLS for API server and workload communication. Workload certificates can be stored in a `kubernetes.io/tls` Secret and mounted or otherwise provided to the application. Protect private keys and avoid committing them to the repository.

## Further reading

- [Certificates](https://kubernetes.io/docs/setup/best-practices/certificates/)
- [Managing TLS in a cluster](https://kubernetes.io/docs/tasks/tls/managing-tls-in-a-cluster/)
- [Let's Encrypt: certificates for localhost](https://letsencrypt.org/docs/certificates-for-localhost/)
- [TLS video 1](https://www.youtube.com/watch?v=0yw-z6f7Mb4) · [TLS video 2](https://www.youtube.com/watch?v=EnY6fSng3Ew)
