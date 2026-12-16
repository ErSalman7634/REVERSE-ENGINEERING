# Security Review — Legacy Script Archive

## Scope

This review was performed against the repository files visible during the December 2026 portfolio cleanup.

## Confirmed risky behavior

The following legacy scripts contained functionality such as third-party account login attempts, password guessing, cookie/token extraction, or account-data enumeration:

- `Team Work/Alt.py`
- `Team Work/god.py`
- `Team Work/noob1.py`
- `Team Work/noob2.py`
- `Team Work/noob3.py`
- `force/Force.py`
- `codeX-ID/Axc.py`
- `codeX-ID/Random.py`
- `codeX-ID/Test.py`
- `codeX-ID/kabir.py`

On this branch, these files have been replaced with inert Python notices. They do not make network requests or handle credentials.

## Preservation

- The original `main` branch was not modified.
- The original versions remain available on `main` for the repository owner to inspect.
- This cleanup branch is intended for review before merging.

## Not yet fully audited

The repository also contains an archive named `SALMAN-SCRIPTS.zip` and additional legacy files. Binary archive contents were not extracted or executed as part of this review. Inspect these locally in an isolated environment before publishing or running them.

## Credential hygiene

If any real passwords, session cookies, API keys or access tokens were ever committed, revoke or rotate them. A later file replacement does not remove secrets from Git history. Use GitHub's secret scanning and follow GitHub's documented history-rewriting process if sensitive material was exposed.

## Safe next steps

1. Inspect the remaining files and archive contents statically.
2. Remove personal contact details and unrelated third-party branding from public documentation.
3. Add defensive, authorized lab projects with clear scope and reproducible instructions.
4. Review this branch and its pull request before merging.
