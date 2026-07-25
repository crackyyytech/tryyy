# Security Policy

## Reporting a Vulnerability

If you find a security issue, please do not open a public issue with exploit details. Contact the maintainer privately through the email listed on the GitHub profile, then include:

- A short description of the issue
- Steps to reproduce
- Impact and affected area
- Suggested fix, if known

## Scope

This project may handle user accounts, orders, and environment-based secrets. Security-sensitive areas include authentication, authorization, file uploads, database access, and deployment configuration.

## Secret Handling

Never commit `.env` files, API keys, database URLs, JWT secrets, tokens, private keys, or customer data. Use local environment files and deployment-provider secret storage.
