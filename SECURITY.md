# Security

## Supported use

Use WorkSSH only on accounts and systems you own or are explicitly authorized
to access. Do not use it to bypass organizational policy, access controls, or
platform restrictions.

## Threat model

The Cloudflare Worker authenticates relay peers and groups them by an opaque
tunnel ID. Self-hosted Workers use a shared token by default and can set
`RELAY_AGENT_TOKEN` to require a separate agent credential. For Codex Cloud,
the controller approves each VM's agent token digest for its tunnel before
connecting. Only the controller token grants client access. SSH provides
end-to-end encryption and server/client authentication.

The relay token is not a substitute for SSH authentication. Treat it as a
secret anyway: anyone who has both the token and tunnel ID can join the byte
channel and attempt an SSH connection.

## Required practices

- Generate the relay token with at least 256 bits of randomness.
- Use a random tunnel ID and a dedicated SSH key.
- Verify the SSH host-key prompt on first connection.
- Never commit `.env`, `config.json`, private keys, live Worker URLs, or logs.
- Treat a workspace-protected Site bypass bearer like a password. Store it only
  in the sandbox Agent's `0600` runtime configuration, never in the local
  client, repository, shell history, screenshots, or logs.
- Rotate the relay token after accidental disclosure:
  `npx wrangler secret put RELAY_TOKEN`.
- Review your Cloudflare Worker logs and delete unused Workers.

## Deliberate restrictions

The current bundled SSH server implementation:

- listens only on `127.0.0.1`;
- rejects password authentication;
- accepts only one configured public key;
- rejects TCP forwarding and agent forwarding;
- supports shell and exec channels only.

These are restrictions enforced by this repository's server code, not settings
the user enabled in Cloudflare, macOS, or ChatGPT. Supporting forwarding or
other channels would require an explicit implementation and security review.

The optional Site ingress authenticates the relay token, strips Site identity
headers and cookies before proxying, and forwards only bounded HTTP polling
frames to the configured HTTPS Worker. It does not replace SSH authentication.

## Reporting a vulnerability

Do not open a public issue containing credentials, exploit details against a
live deployment, or personal data. Contact the repository owner privately
through the security-reporting method configured on the hosting platform.
