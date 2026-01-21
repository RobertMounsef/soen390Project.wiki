# 9. Refactoring Report

## Overview

This section documents refactoring activities performed throughout the project. Refactoring is a systematic and tool-assisted method to improve the internal design quality of software without changing its external behavior.

## Refactoring Guidelines

### Types of Refactoring

We will apply a variety of refactoring types including:

- **Low-level:** Extract Variable, Rename Variable
- **Medium-level:** Extract Method
- **High-level:** Extract Class, Extract Component

### Commit Message Format

To keep track of refactoring activity effectively, commits including refactoring should be tagged with `[Refactoring]` prefix in the commit message.

**Example:** `[Refactoring] Extract Method: Simplify route calculation logic`

### Documentation Requirements

For each refactoring:
1. Commit link should point exactly to the lines where refactoring took place
2. Brief explanation about the reason(s) for performing the refactoring
3. Link should open directly to the file and modified lines

**Example Format:**
```
Refactoring type | Commit Link | Reason
Extract Method | [commit-link#diff...R172](link) | Simplified complex function by extracting reusable logic
Extract Variable | [commit-link#diff...R137](link) | Improved readability by extracting magic number
```

## Refactoring Catalogues

**Resources:**
- [Refactoring.com Catalog](https://refactoring.com/catalog/)
- [Refactoring.guru Catalog](https://refactoring.guru/refactoring/catalog)

## Refactoring Mining Tools

We can use refactoring mining tools to systematically detect and document applied refactorings.

**Resources:**
- [RefactoringMiner](https://github.com/tsantalis/RefactoringMiner)

## Promoting Refactoring in PRs

Refactoring activities should be promoted in Pull Request discussions to:
- Explain why refactoring was necessary
- Show how it improves code quality
- Demonstrate that external behavior remains unchanged

## Sprint Reports

For each Sprint, we will list commits containing refactoring information in a table format.

### Sprint 1 Refactoring

| Refactoring Type | Commit | Reason |
|-----------------|--------|--------|
| To be populated | | |

## Status

**Status:** To be populated as refactoring activities are performed during development.
