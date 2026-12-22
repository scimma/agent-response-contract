# agent-response-contract

How AstroDash, Crossmatch and SELDON answer agents: responses, refusals, caveats, provenance.

The contract is one document, [SPEC.md](SPEC.md). It fixes the shape of an error or refusal and its codes, how a service says when to retry, how it answers several inputs at once, and the caveats, provenance and calibration status a response carries. There is nothing to install: each service implements the contract in its own code and keeps its own conformance tests.

## Using it

- Cite a tagged version, such as `v1.0`, never `main`.
- Report that version in every contract response as `provenance.contract_version`.
- List your contract routes, and any service-specific codes and members, in your own OpenAPI document.

## Changing it

- Open a pull request that edits `SPEC.md` and adds a `CHANGELOG.md` entry.
- A change an older reader can ignore (a new code, an optional member) is a minor version. A change an older reader would misread is a major version. Section 2 of the spec has the rule.
- After merge, the maintainer tags the release `v<major>.<minor>`.
- Update the conformance table (section 13) when a service closes a gap.
