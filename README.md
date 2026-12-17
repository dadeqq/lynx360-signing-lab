# Signing lab

This is a public experiment with disposable keys and synthetic text. Nothing
here is a software release, a trusted identity, or evidence of human approval.

On a push to `main`, a hosted runner signs a short test message twice with
two independent, temporary RSA keys in parallel. Each signature must verify
only for its own message and key. The job also checks that a one-byte edit
breaks verification. Re-running a job is not supported.

The runner retains only the first sample, its public key and its signature
as a one-day test artifact. After extracting it, verify the signature with:

```sh
openssl dgst -sha256 -verify public.pem -signature sample.sig sample.txt
```

The public key is part of the sample itself. Verification demonstrates
internal consistency, not authenticity. The sample is public: removing the
artifact later will not retract copies. There is no approval workflow or
deployment environment in this exercise.
