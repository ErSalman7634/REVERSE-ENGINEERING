# Reverse Engineering & Security Learning Archive

This repository is an archive of older scripts and experiments collected while learning Python, Android/Termux tooling and cybersecurity.

## Safety notice

A review found legacy scripts that automate third-party account login attempts, generate password guesses, collect session cookies or access tokens, and enumerate other users' account data. Those functions are not suitable for public distribution or authorized security testing.

On this improvement branch, identified account-abuse scripts are replaced with inert notices. They do not perform network requests, request credentials, process cookies, or attempt logins. The original `main` branch is left unchanged so the historical files remain available to the repository owner.

**Do not run old scripts from the original branch.** If any real access tokens, passwords, cookies or other credentials were ever committed, revoke or rotate them immediately. Removing a file in a later commit does not erase it from Git history.

## Safe learning direction

For a professional cybersecurity portfolio, focus on:
- Static code analysis and documenting suspicious behavior.
- Python utilities that operate on local sample files.
- Defensive network monitoring in a lab you own or have permission to test.
- Secure coding, input validation and dependency management.
- Reproducible write-ups that explain scope, authorization and limitations.

## Repository status

This branch is a cleanup proposal. Review its changes before merging it into `main`. Historical content on `main` has not been deleted or rewritten.
