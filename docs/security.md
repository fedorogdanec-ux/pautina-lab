# Security Rules

This repository is public. Everything committed here must be safe for anyone to read.

## Secrets

Never commit:
- passwords, access tokens, API keys, private keys, or session cookies;
- private server addresses or access details;
- personal data or private logs.

Use GitHub Actions secrets or another appropriate secrets manager for credentials. Do not copy secret values into command-line output, workflow logs, issue comments, or artifacts.

## Access

- Use a dedicated test identity where possible.
- Grant integrations only the permissions required for their task.
- Prefer short-lived credentials when the service supports them.
- Revoke and rotate a credential if it may have been exposed.

## Workflows

- Keep workflow permissions minimal. Start with read-only repository permissions.
- Do not expose secrets to workflows triggered by untrusted pull requests.
- Review third-party actions before adding them.
- Pin actions to reviewed immutable commit SHAs when the workflow becomes security-sensitive.

## Logs and artifacts

- Remove tokens, passwords, cookies, and private addresses before storing logs.
- Do not upload complete environment dumps.
- Keep diagnostic output limited to what is needed to reproduce a test.

## Obfuscation

Obfuscation may slow casual inspection of selected distributed components, but it is not a security boundary. It does not protect credentials and does not replace proper access control, secret storage, or log redaction.
