# Research 013 — ARO Node Software Supply-Chain and Update-Security Documentation Review

**Review date:** 2027-01-01  
**Review type:** Public documentation and public-source review only  
**Scope:** ARO Server and ARO Desktop distribution, installation, update and platform-security guidance  
**Testing:** No package download, installation, execution, unpacking, reverse engineering, endpoint probing, or live node interaction.

## 1. Objective

Research 011 found that public ARO materials describe node distribution and registration but do not expose the Edge Node runtime source. This review examines the software supply-chain trust boundary that remains visible from public documentation:

- Where users obtain installers.
- Whether the installation guide explains package authenticity and integrity verification.
- What is publicly documented about automatic updates.
- How platform security warnings are handled in installation guidance.
- What evidence is available about release provenance, rollback, and update policy.

The purpose is to identify documentation gaps and security questions, not to infer that an installer is malicious or that a deployed update mechanism is vulnerable.

## 2. Sources reviewed

Official ARO documentation:

- [ARO Server — Get ARO Server](https://docs.aro.network/node-operator-guide/aro-server/get-aro-server/)
- [ARO Server Installation Guide](https://docs.aro.network/node-operator-guide/aro-server/aro-server-installation-guide/)
- [ARO Server FAQ & Troubleshooting](https://docs.aro.network/node-operator-guide/aro-server/aro-server-faq-troubleshooting/)
- [ARO Desktop Installation Guide](https://docs.aro.network/node-operator-guide/aro-desktop/aro-desktop-installation-guide/)
- [ARO Desktop FAQ & Troubleshooting](https://docs.aro.network/node-operator-guide/aro-desktop/aro-desktop-faq-troubleshooting/)
- [ARO Developer Guide Overview](https://docs.aro.network/developer-guide/overview/)

Public repositories reviewed for related documentation references:

- [aro-network/aro-docs](https://github.com/aro-network/aro-docs)
- [aro-network/aro-official-website](https://github.com/aro-network/aro-official-website)

The public documentation describes the developer platform as early-stage and not yet open to third-party developers. No assumption is made that an undocumented public API or source repository is available.

## 3. Distribution and installation observations

### 3.1 ARO Server

The Server installation guide instructs Debian users to retrieve a fixed package named `aro-client-1.0.0.deb` from:

`https://download.aro.network/files/deb/aro-client-1.0.0.deb`

The documented sequence uses `wget` followed by local package installation with `apt install -f`.

The guide does not document a separate SHA-256 checksum, detached package signature, signed APT repository metadata, or a verification command for the downloaded file.

**Interpretation:** the integrity-verification procedure is not described in this installation guide. This does not establish that the package is unsigned, that HTTPS is misconfigured, or that the delivered file has been altered. The package and its transport were not fetched or tested in this review.

### 3.2 ARO Desktop

The Desktop installation guide says installers are downloaded from the ARO Dashboard. Linux instructions describe installing a downloaded versioned DEB or RPM package. Windows and macOS use platform-specific installers.

The reviewed public instructions do not provide a public release manifest containing artifact hashes, signing identity, provenance attestations, or a software bill of materials (SBOM).

**Interpretation:** public verification and provenance information was not found in the reviewed instructions. It may be provided within the Dashboard or through another channel that was not accessible from public documentation.

## 4. Automatic update behaviour

The ARO Server FAQ says that an unsupported or outdated Agent version may be resolved by keeping the node connected to the internet and allowing time for automatic updates.

The FAQ does not explain:

- Which component initiates or serves updates.
- Whether update metadata and payloads are cryptographically signed.
- How the node authenticates the update service.
- Whether the update is verified before installation.
- Whether updates are staged, atomic, or recoverable after interruption.
- Whether rollback to a previously trusted version is supported.
- Whether operators can view update history or pin/hold a version.
- How emergency security updates and failed updates are communicated.

These are unknowns in the public description, not evidence that the implementation lacks these protections.

## 5. Platform security guidance

### 5.1 macOS security prompt

The Desktop installation guide says users may encounter a macOS warning that the app cannot be opened because it is recognized as coming from an unidentified developer signature. It instructs users to use the system's “Open Anyway” flow.

The public guide does not provide the expected Developer ID, signing team identity, notarization status, or a command for verifying the downloaded app's signature before overriding the warning.

**Security concern:** asking users to override an operating-system trust warning without publishing the expected signer identity makes it harder for users to distinguish a legitimate release from an unexpected or substituted installer.

This is a documentation and release-transparency concern. It does not prove the application is unsigned in every release or that a particular installer is unsafe.

### 5.2 Windows Smart App Control and antivirus warnings

The Desktop FAQ says antivirus software may incorrectly flag the app and advises users to allowlist or ignore it. For a quarantined `libstudy.dll`, it instructs users to turn off Windows Smart App Control and reinstall or relaunch the application.

The guide does not provide a publisher identity, file hash, vendor analysis, or official false-positive report that a user can check before weakening a security control.

**Security concern:** a blanket instruction to disable a platform protection or allowlist an application without a verifiable artifact identity can reduce the user's protection against genuinely malicious or substituted files.

This does not prove the detection is correct or incorrect. The specific flagged binaries were not obtained or analysed.

## 6. Supply-chain controls not established by reviewed public material

| Control | Public evidence in reviewed documentation | Status |
|---|---|---|
| Official download location | Dashboard and ARO download domain documented | Documented |
| Transport encryption | Server package URL uses HTTPS | Documented for that URL |
| Artifact checksum | No published checksum in reviewed installation instructions | Not established |
| Package signature verification | No verification instructions found | Not established |
| macOS signer identity and notarization | Not specified in reviewed guide | Not established |
| Windows publisher identity | Not specified in reviewed guide | Not established |
| Release provenance / build attestations | Not found in reviewed public instructions | Not established |
| SBOM | Not found in reviewed public instructions | Not established |
| Automatic Agent updates | Mentioned in Server FAQ | Documented at high level |
| Update signature and authorization | Mechanism not described | Not established |
| Rollback / recovery | Mechanism not described | Not established |
| Operator-visible update history | Not described in reviewed FAQ | Not established |

## 7. Risk assessment

The observations support three documentation-level concerns:

1. **Installer verification guidance is incomplete in the reviewed public instructions.** Operators are not shown how to independently verify artifact integrity and publisher identity before installation.
2. **Automatic updates are described without a public explanation of trust and recovery controls.** For node software with privileged host access, operators need confidence that updates are authentic and recoverable.
3. **Some platform-warning instructions encourage bypassing or weakening security controls without first giving users an independently verifiable signer or artifact identity.** This creates avoidable user decision risk.

No exploit path, malicious package, compromised update server, signature failure, or deployed vulnerability has been demonstrated.

## 8. Recommended improvements for ARO

1. Publish SHA-256 hashes for every installer and a signed release manifest.
2. Publish expected signing identities for macOS, Windows, and Linux packages, with verification commands.
3. Provide a documented release page with version, build date, supported platforms, changes, and security advisories.
4. Publish an SBOM or equivalent dependency inventory for each release.
5. Document how automatic updates authenticate metadata and payloads, and how updates are installed safely.
6. Explain rollback and recovery behaviour when an update is interrupted or fails.
7. Replace blanket security-control bypass advice with a verification-first process: confirm the official download source, verify the artifact hash and publisher signature, and only then provide platform-specific remediation.
8. Provide a clear channel for reporting installer false positives and suspected supply-chain issues.

## 9. Questions for ARO maintainers

1. Are ARO Server and Desktop installers signed for each supported operating system? What publisher identities should operators expect?
2. Where can operators obtain official hashes or a signed manifest for each release?
3. How does the Server Agent authenticate automatic update metadata and payloads?
4. Are updates staged and recoverable, and is rollback supported?
5. Is an SBOM or dependency inventory available for node releases?
6. Can the macOS and Windows installation guides be updated with verification-first instructions instead of asking users to override trust controls without an independently verifiable signer identity?

## 10. Methodology and safety boundary

- Reviewed public ARO documentation and public repository references only.
- Did not download, install, execute, unpack, or reverse engineer ARO software.
- Did not contact update services or package distribution endpoints.
- Did not test certificate validation, signatures, package hashes, update channels, or rollback.
- Did not access private repositories, credentials, or infrastructure.
- No production node or endpoint was tested.
- Any future dynamic validation requires explicit written authorization and a defined test scope.

## 11. Conclusion

ARO's public materials establish that Server software can automatically update and that Desktop/Server installers are distributed through official channels. However, the reviewed instructions do not give operators a complete, independently verifiable account of artifact signing, release provenance, update authentication, or rollback.

The macOS and Windows support instructions also deserve revision so that users verify installer identity before overriding platform protections.

**Conclusion:** Research 013 identifies supply-chain transparency and installation-guidance gaps in the public documentation. It does not establish that ARO packages are unsigned, compromised, or vulnerable, and it makes no claim about the security of the undisclosed implementation.

---
Prepared as part of the independent ARO Security Research Lab.
