# Changelog

Each release is a tag of this repository. Pin it in your pipeline's `resources` block (`ref: refs/tags/v1.0.0`).

## v1.0.0 (2026-10-29)

The first release, for Valystrum v0.21.0 and later.

- `templates/security-scan.yml`: leaked secrets, code analysis (SAST) and IaC checks on a pull request's changed
  files, each finding an error or warning on the run with its file and line, and the step failed on a critical or high
  finding.
- `templates/sbom.yml`: a CycloneDX SBOM made with the official CycloneDX generators (pinned, their dependencies locked
  by hash) and uploaded to your Valystrum software inventory, with a `complete` parameter that removes what the SBOM no
  longer lists.
