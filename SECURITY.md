# Security policy

## Supported versions

Security fixes are made for the latest release only. Please update to it before reporting.

| Version | Supported |
|---|---|
| latest release (1.0.0 at the time of writing) | yes |
| older releases | no |

## Reporting a vulnerability

Report security problems by opening an issue on the GitHub page (https://github.com/hamzaturkistani/HTQP/issues). Include the HTQP version, attacker
impact, and reproduction steps. Because issues are public, provide a short description first if details could enable
misuse. State that more details are available. Do not include unpublished images or data.

Reports are acknowledged as soon as possible. A fixed problem is noted in the
changelog, crediting the reporter unless they ask otherwise.

## What HTQP does that matters for security

- HTQP is not code-signed. Download it only from the releases page (https://github.com/hamzaturkistani/HTQP/releases) or Zenodo
  (https://doi.org/10.5281/zenodo.25105291). Verify every download against `SHA256SUMS.txt` (see
  [Troubleshooting](docs/troubleshooting.md#checking-the-download)).
- The program unpacks its analysis script to `%LOCALAPPDATA%\HTQP\` every run and executes it in QuPath with your
  user rights. The script runs only if its SHA-256 matches the built-in value, which detects a damaged or casually
  changed copy, not a deliberate change by someone with access to your user account. No other downloaded code runs.
- HTQP uses the network only during First-Time Setup to download the QuPath 0.7.0 installer from the QuPath GitHub
  release. It verifies the installer size and SHA-256 first.
- HTQP reads your images and writes results only to the results folder or a second folder if requested. It sends no
  data anywhere. Configuration files and mask manifests are read as JSON data, with naming regular expressions
  checked first.
