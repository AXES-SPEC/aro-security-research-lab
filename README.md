# ARO Security Research Lab

An independent, open-source research initiative focused on improving the security, reliability, and operational resilience of ARO Network node infrastructure.

## Mission

Produce careful, reproducible research, practical defensive guidance, and open-source diagnostic improvements for node operators.

## Research principles

- **Authorization first:** Test only systems we own or have explicit permission to assess.
- **Minimize impact:** Prefer read-only, non-destructive methods. No denial-of-service, brute force, credential attacks, or intrusive scanning.
- **Protect information:** Never commit credentials, private keys, tokens, personal data, or sensitive logs.
- **Reproducibility:** Record the environment, method, timestamps, evidence, and limitations.
- **Responsible disclosure:** Report suspected vulnerabilities privately and coordinate before publishing sensitive details.
- **Evidence over claims:** Clearly distinguish confirmed findings, observations, hypotheses, and recommendations.

## Research areas

- Node security and host hardening
- DNS and network resilience
- RPC and API security within an authorized scope
- Node integrity, service health, and uptime consistency
- Software supply-chain and dependency security

## ARO Node Doctor

This lab builds on [ARO Node Doctor](https://github.com/AXES-SPEC/Aro-node-doctor), an existing diagnostic project maintained separately by AXES-SPEC. We will reuse its capabilities and avoid duplicating its functionality.

The integration plan is in [tools/aro-node-doctor](tools/aro-node-doctor/README.md). The original repository remains the source of truth for the tool's implementation.

## Repository map

- `research/` — research plans and technical notes
- `reports/` — reviewed research reports
- `recommendations/` — defensive guidance
- `tools/` — tool integration notes and development
- `docs/` — methodology and report templates

## Responsible reporting

Do not publish exploitable vulnerabilities or sensitive evidence in public issues. See [SECURITY.md](SECURITY.md). This project is independent and is not an official ARO Network disclosure channel.

## Project status

Early-stage independent research initiative. Findings will be published only after review and when disclosure is safe and appropriate.

## Maintainer

[AXES-SPEC](https://github.com/AXES-SPEC)
