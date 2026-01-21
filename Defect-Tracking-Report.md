# 7. Defect Tracking Report

## Overview

This section tracks all bug reports and defects found during development. For each release, we will include links to bug reports organized by Sprint.

## Bug Report Format

Bug reports should be documented in detail with:
- Clear replication steps
- Screenshots (if applicable)
- Expected vs. actual behavior
- Environment information (device, OS version, app version)
- Commits fixing the bug should be linked using `#Issue_number`

## GitHub Labels

We use GitHub labels to distinguish between:
- **bug** - Functionality-related bugs
- **performance** - Performance-related bugs
- **security** - Security vulnerabilities

## Bug Report Template

We use a bug report template to ensure consistent documentation. See `.github/ISSUE_TEMPLATE/bug_report.yml`

## Release Reports

For each release, we will include links to bug reports for each Sprint using the following GitHub query format:

### Sprint 1 Bugs
`issues?q=label%3Abug+is%3Aclosed+milestone%3A"Sprint+1"`

### Sprint 2 Bugs
`issues?q=label%3Abug+is%3Aclosed+milestone%3A"Sprint+2"`

### Sprint 3 Bugs
`issues?q=label%3Abug+is%3Aclosed+milestone%3A"Sprint+3"`

**Format:** `issues?q=label%3Abug+is%3A[open|closed]+milestone%3A"Sprint+X"`

Where:
- `label` indicates the label used for bug-related issues (typically `bug`)
- `is` indicates the status of the bug (open or closed)
- `milestone` indicates the Sprint

## Status

**Status:** To be populated as bugs are reported and fixed during development.
