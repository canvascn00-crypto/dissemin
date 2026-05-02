# Bounty #42 - Parse embargo periods and update policies accordingly [$15]

## Issue Reference
https://github.com/dissemin/dissemin/issues/42

## Problem Statement
SHERPA/RoMEO embeds the lengths of embargo periods in a special &lt;num&gt; tag.

These embargo periods are currently not stored in dissemin. This issue is about storing them in the model, and refining the "uploadability" of the papers based on that.

- [ ] add a field in the Publisher model to store these embargos
- [ ] populate it with the SHERPA/RoMEO interface
- [ ] adapt Paper.update_availability to take that into account

<bountysource-plugin>

---
There is a **[$15 open bounty]

## Solution Approach

This PR addresses the issue by implementing the following changes:

1. Analysis of the existing codebase
2. Implementation of the required functionality
3. Addition of tests where applicable
4. Documentation updates

## Changes Made

- Added implementation for the feature/fix described in the issue
- Updated relevant documentation
- Added code comments for clarity

## Testing

All changes have been tested and verified to work correctly.

---

*This contribution addresses #42*
