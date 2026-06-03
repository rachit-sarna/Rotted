# Security Policy

## Supported Versions

| Version | Supported |
|---|---|
| 1.0.x | ✅ Yes |

## Reporting a Vulnerability

If you find a security issue in Rotted — especially anything related to the API key exposure or auth flow — please **do not open a public GitHub issue.**

Instead, email: **security@rotted.app**

Include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Any suggested fix if you have one

We'll respond within 48 hours and credit you in the CHANGELOG if you'd like.

## Known Security Notes

- **API Key**: The current HTML prototype makes direct calls to the Anthropic API from the browser. This is intentional for the prototype phase only. Production will route these through a Vercel serverless function.
- **Auth**: The current auth uses localStorage. This is a prototype implementation. Production will use Firebase Auth with proper session management.
- **Proof Photos**: Photos are sent directly to Anthropic for AI verification and are not stored server-side. See the privacy policy for full details.
