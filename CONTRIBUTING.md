# Contributing to ROSSO — The Art of Speed

## Local development

Keep `index.html`, versioned CSS/JS, and `media/` together; serve locally using `python -m http.server 8000`.

Read the project [README](README.md) for platform-specific instructions and current limitations.

## Validate a change

`node --check app.v10.js`; confirm all local media, JS and CSS references resolve.

Test intro, forward/reverse scroll, chapter selection, keyboard controls, touch behavior, reduced motion and the final driving sequence.

Run the relevant checks before submitting a change. Do not claim an untested platform, deployment or integration is verified.

## Change guidelines

- Keep changes focused and explain the user-facing behavior.
- Preserve existing functionality, accessibility and supported platforms.
- Include relevant tests or manual verification steps.
- Update the README when setup, interfaces, or configuration changes.
- Submit small, descriptive commits. Review the diff for unrelated generated files and confidential information.

## Privacy and security

Keep private source files or deployment tokens outside Git. Preserve photography credits, visual asset rights and generated-media provenance.

Use synthetic test fixtures and never test against a production account or data store without explicit authorization. See [SECURITY.md](SECURITY.md) for how to report security issues.

## Licensing

Review any license and asset credits included with the repository before contributing or redistributing work. If a license has not been supplied, seek the maintainer's permission instead of assuming an open-source license.
