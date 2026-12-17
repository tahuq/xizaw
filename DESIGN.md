# xizaw design notes

These design notes explain why xizaw keeps its jwks score report sorted, small and free of runtime dependencies.

Goal: jwks score for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Base64url drops padding, so standard base64 decoders may fail, so this case is handled explicitly.
