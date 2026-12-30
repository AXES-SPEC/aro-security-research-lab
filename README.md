# ARO Security Research Lab

An independent, open-source research initiative studying the security, reliability, and resilience of ARO Network.

## Mission

Produce careful, reproducible research, technical analysis, defensive guidance, and responsible security disclosures where appropriate.

## Research principles

- **Authorization first:** Test only systems we own or have explicit permission to assess.
- **Minimize impact:** Prefer documentation review, source review, and safe read-only methods. No denial-of-service, brute force, credential attacks, or intrusive scanning.
- **Protect information:** Never commit credentials, private keys, tokens, personal data, or sensitive logs.
- **Reproducibility:** Record sources, environment, method, timestamps, evidence, and limitations.
- **Responsible disclosure:** Report suspected vulnerabilities privately and coordinate before publishing sensitive details.
- **Evidence over claims:** Clearly distinguish official documentation, independent analysis, hypotheses, observations, and verified findings.

## Research areas

- ARO architecture and trust assumptions
- Edge Node and Keeper Node security
- Peer-to-peer communication and network resilience
- Workload verification and consensus security
- RPC, APIs, software integrity, and update mechanisms where scope and evidence permit

## Independence

This is an independent community research project. It is not operated, endorsed, or maintained by ARO Network or its developers, and it is not an official ARO security audit or disclosure channel.

Research will begin with publicly available ARO documentation and source code. Any testing of live ARO infrastructure requires explicit authorization from the relevant owner.

## ARO Node Doctor

[ARO Node Doctor](https://github.com/AXES-SPEC/Aro-node-doctor) is a separate, independently maintained diagnostic utility. It is not an official ARO tool and is not the foundation or prerequisite of this research lab. It may be referenced only when its own diagnostic data is relevant to a clearly scoped investigation.

## Repository map

- `research/` — research plans and technical notes
- `reports/` — reviewed research reports
- `recommendations/` — defensive guidance
- `tools/` — optional research utilities
- `docs/` — methodology and report templates

## Responsible reporting

Do not publish exploitable vulnerabilities or sensitive evidence in public issues. See [SECURITY.md](SECURITY.md).

## Project status

Early-stage independent research initiative. Findings will be published only after review and when disclosure is safe and appropriate.

## Maintainer

[AXES-SPEC](https://github.com/AXES-SPEC)
