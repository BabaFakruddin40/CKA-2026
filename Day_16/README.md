# Day 16: Kubernetes CertificateSigningRequests

Kubernetes provides the `certificates.k8s.io` API for requesting certificates. A CertificateSigningRequest (CSR) is submitted to the API, reviewed and approved by an authorized user or controller, and signed by a configured signer. Approval does not itself mean a certificate has been issued; the signer must support the CSR's signer name and usages.

> Certificate issuance is security-sensitive. Keep CA private keys outside ordinary cluster workloads, restrict who can approve CSRs, and use a trusted signer. The external CA commands below are illustrative and require compatible `cfssl` configuration and tooling.

## Typical workflow

1. Create a key pair and CSR using an appropriate tool. Keep the private key private.
2. Encode the CSR and create a `CertificateSigningRequest` manifest with a valid `signerName` and usages.
3. Submit the CSR and inspect its status.
4. An authorized reviewer approves or denies it.
5. A configured signer issues the certificate; retrieve the status certificate when available.
6. Verify the certificate and create a TLS Secret if it is for a workload.

```bash
kubectl apply -f csr.yaml
kubectl get csr
kubectl describe csr REQUEST_NAME
kubectl certificate approve REQUEST_NAME
kubectl get csr REQUEST_NAME -o jsonpath='{.status.certificate}' | base64 --decode > server.crt
kubectl create secret tls server-tls --cert=server.crt --key=server-key.pem
```

The sample retrieval command assumes a signer has populated `.status.certificate`. Do not manually patch CSR status or distribute private keys as a routine workflow. Use platform-supported certificate issuance mechanisms.

## Optional external signing tools

The original notes include a CFSSL-based flow for creating a CA and signing a request. That flow is not universally applicable to Kubernetes CSR resources: signer support and API policy depend on the cluster. Review the [CertificateSigningRequest documentation](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/) and your cluster's signer configuration before using it.

## References

- [Certificates in Kubernetes](https://kubernetes.io/docs/setup/best-practices/certificates/)
- [Issue a certificate for a Kubernetes API client](https://kubernetes.io/docs/tasks/tls/certificate-issue-client-csr/)
- `csr.yaml` — example CSR resource.
