# ARO Node Doctor integration

Existing project: https://github.com/AXES-SPEC/Aro-node-doctor

ARO Node Doctor is an existing diagnostic tool maintained in its own repository. This lab will treat it as a research instrument and integration point, not recreate its existing checks.

## Integration principles

- Keep the original ARO Node Doctor repository as the source of truth.
- Review its actual capabilities before proposing extensions.
- Prefer read-only checks and explicit operator consent.
- Avoid collecting or printing secrets and unnecessary personal data.
- Document false-positive risks and test coverage for each new check.
- Respect the original project's license and attribution requirements.

## Planned work

1. Map existing diagnostics to the lab's research areas.
2. Identify gaps using evidence from the current implementation.
3. Propose small, independently testable defensive checks.
4. Validate checks on an owned node before release.
5. Publish findings with limitations and remediation guidance.

No code is copied into this directory at this stage.
