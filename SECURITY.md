# Security Policy: Renewable Energy in R

## Reporting a vulnerability

Please **don't open a public issue** for security problems. Use GitHub's private reporting instead:
[**Report a vulnerability**](https://github.com/Kaathihan/Data-Manipulation-Using-R/security/advisories/new).
I'll acknowledge within 5 business days and keep you updated until it's fixed. Credit is given unless you prefer otherwise.

## What this repository contains

An R Markdown report on public World Bank data. No credentials, personal data, network services or user input.

## Things to know

- **Download the data from the World Bank yourself** (link in the README) over HTTPS, rather than from a third-party mirror. The file isn't checksum-pinned because the World Bank revises it each year.
- **R Markdown executes code** when knitted. Only knit `.Rmd` files from sources you trust.
- Install packages from CRAN over HTTPS. For a fully reproducible environment, `renv::init()` would record exact package versions.

## Automated checks on this repository

- Secret scanning with push protection, plus private vulnerability reporting
- Dependabot alerts, malware alerts and security update PRs
