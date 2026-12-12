# Security policy

## Supported releases
All Griddie versions currently supplied are **development betas**. There are no security-maintained stable releases yet.

## Vulnerability reporting
Please report suspected security issues privately to the repository owner, @iamopekan, through GitHub rather than posting exploit details in public issues. No dedicated security email address has been established.

## Threat model
Griddie operates inside creative applications and can read or alter the current design document when commanded. Primary risks include accidental deletion of user artwork, local storage corruption, untrusted document content, bundled dependency vulnerabilities, and unsafe external links.

## Requirements
- Limit destructive operations to Griddie-owned, clearly tagged groups.
- Avoid evaluating untrusted user strings as executable code.
- Escape/sanitise values passed between UI and host scripting.
- Do not bundle tokens, API keys or credentials.
- Use explicit network allowlists; maintain offline-first behaviour.
- Validate inputs and cap element counts to avoid freezing the host.
- Keep backups and test recovery before publicly distributing updates.
- Audit dependencies and verify third-party licensing.
- Review Figma manifest permissions and Adobe CEP permissions on each release.

## Current limitations
No independent penetration test, completed accessibility audit, Illustrator/Figma in-host regression test, or legal review is claimed.
