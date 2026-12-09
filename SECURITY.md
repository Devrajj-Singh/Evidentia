# Security Policy

EVIDENTIA is an academic prototype for digital evidence lifecycle management. It is not a production forensic platform.

## Reporting a vulnerability

Do not publish exploit details, credentials, private keys, real evidence files or personal data in public issues. Contact the project maintainers privately through the repository owner's GitHub contact channel. Provide a concise description, impact and reproducible steps that do not expose sensitive data.

## Security practices

- Never commit real `.env` files, passwords, access tokens, signing keys or encryption keys.
- Use `.env.example` only for non-secret placeholders.
- Do not upload real, private, confidential or case-related evidence to this repository.
- Keep evidence objects in restricted storage and check authorisation before access.
- Use parameterised database operations.
- Validate uploads and restrict accepted file types, sizes and filenames.
- Manage encryption keys separately from encrypted evidence.
- Use unique, securely generated nonces for AES-GCM; never reuse a nonce with the same key.
- Preserve original evidence bytes; perform examination on working copies.
- Verify signed audit checkpoints. A signature does not make the entire database immutable.
- Apply current PostgreSQL permissions before returning semantic-search results from the optional AI extension.

## Scope limitation

Security controls in this repository are design and implementation goals until they have been implemented, tested and documented. Do not describe the prototype as tamper-proof, legally admissible or production-ready.
