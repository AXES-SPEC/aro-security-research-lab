# Research 015 — ARO Node Host Privileges and Process-Isolation Documentation Review

**Date:** 1 January 2027  
**Status:** Static review of public ARO installation and troubleshooting documentation  
**Scope:** Documented Linux installation privileges, startup model, service/process isolation visibility, and host-level operational guidance  
**Testing performed:** Documentation and public repository search only; no package downloaded, installed, unpacked, or executed; no host services changed  
**Confirmed vulnerabilities:** None

## 1. Objective

Review what ARO publicly documents about the privileges required to install and run ARO Server and ARO Desktop on Linux, and whether the public materials explain how node processes are isolated from the host operating system and other services.

This is a documentation/source-visibility review. It does not attempt to inspect the user's installed ARO services or infer their configuration from the separate ARO Node Doctor tool.

## 2. Sources reviewed

- [ARO Server Installation Guide](https://docs.aro.network/node-operator-guide/aro-server/aro-server-installation-guide/)
- [ARO Server FAQ & Troubleshooting](https://docs.aro.network/node-operator-guide/aro-server/aro-server-faq-troubleshooting/)
- [ARO Desktop Installation Guide](https://docs.aro.network/node-operator-guide/aro-desktop/aro-desktop-installation-guide/)
- [ARO Desktop FAQ & Troubleshooting](https://docs.aro.network/node-operator-guide/aro-desktop/aro-desktop-faq-troubleshooting/)
- Public documentation source repository: [aro-network/aro-docs](https://github.com/aro-network/aro-docs)

## 3. Documented Linux installation privilege requirements

### 3.1 ARO Server

The Server installation guide specifies Debian 11 or later and says the operator must have Admin (root) access. It instructs the operator to switch to root before running the package installation commands. It also states that installing as a non-root user results in an error and exit.

This establishes that the documented installation workflow requires administrative privileges. It does **not** establish that the long-running ARO Server agent itself runs as root. Installer privileges and runtime process privileges are separate questions.

The same guide describes a local Web Console on port 40001 and a 19-digit serial number used for Dashboard activation. It does not document the process account, service unit, filesystem permissions, Linux capabilities, or sandboxing configuration.

### 3.2 ARO Desktop

The Desktop guide instructs Debian/Ubuntu users to install a downloaded package using `sudo apt install`. It describes launching the desktop application from the user's desktop session and starting the node through the application UI.

The public guide does not explain whether the node worker is a child process of the desktop application, a separate system service, a per-user service, or a combination of components. It also does not specify the runtime account or whether privileged helper processes are installed.

### 3.3 Updates and troubleshooting

The Server FAQ says an outdated Agent version may resolve after the node is online and automatic updates have had time to run. The reviewed documentation does not explain whether the updater runs with elevated privileges, how it authenticates update metadata and payloads, or how it constrains which files and services can be modified.

The Desktop FAQ documents a process-kill command for the application and GNOME tray-extension troubleshooting. These are user-facing troubleshooting instructions, not a description of the node's internal process architecture.

## 4. Public implementation visibility

A targeted search of the public `aro-network` GitHub organization for service-unit and process-launch terms did not surface a public Linux service definition or runtime packaging source that would let this review verify:

- the effective `User=` and `Group=` for long-running processes;
- whether the agent runs as root or a dedicated unprivileged account;
- which directories and files the process can write;
- whether Linux capabilities are granted;
- whether systemd hardening options or AppArmor/SELinux profiles are used;
- how the updater obtains permission to replace binaries or restart services;
- whether the Web Console is bound only to loopback or to all host interfaces by default.

This is a bounded public search result, not proof that the source or controls do not exist. The package may contain the relevant files, or the implementation may be maintained in a repository not visible in the public organization search. The package was not downloaded or inspected.

## 5. Security questions and threat scenarios

The following are questions for a source-level review or an authorized test environment, not demonstrated weaknesses:

1. **Least privilege:** Does each long-running component run under a dedicated non-root identity where practical?
2. **Privilege separation:** Are the UI, node worker, updater, and local Web Console separated into distinct processes or security boundaries?
3. **Filesystem access:** Can the worker modify only its own state, logs, cache, and required data directories?
4. **Network exposure:** Is the local Web Console restricted to loopback or intentionally exposed on a host interface, and what authentication protects it?
5. **Service hardening:** Are systemd sandboxing controls, Linux capabilities, and AppArmor/SELinux policies used where compatible?
6. **Updater boundary:** What component can install updates, what privileges does it require, and how are update artifacts authenticated before privileged installation?
7. **Secrets:** Where are node credentials stored, which process identities can read them, and what are the file permissions?
8. **Shutdown and recovery:** Can an unprivileged operator stop or restart the node safely without granting broad administrative access?

Potential impact scenarios include compromise of a node worker with excessive host privileges, a local management interface exposed beyond its intended scope, or an updater with broad write access. None of these scenarios was tested or shown to exist.

## 6. Recommended evidence for a deeper review

ARO could make this area easier to assess by publishing or providing through an authorized disclosure channel:

- a component/process architecture diagram for Linux;
- the systemd unit files and any helper-service definitions;
- the intended runtime user/group and filesystem ownership model;
- the local Web Console binding and authentication design;
- a description of updater privilege and artifact-verification boundaries;
- applicable AppArmor/SELinux profiles or systemd hardening settings;
- a list of required Linux capabilities and why each is needed.

A safe review in a vendor-provided test VM could then compare the documented model with the installed unit definitions and process identities. Such work requires explicit authorization and an agreed scope.

## 7. Methodology and limitations

- Reviewed public documentation and searched public ARO GitHub source metadata.
- Did not inspect the user's running ARO node or local service files.
- Did not use ARO Node Doctor as evidence of ARO product implementation; it remains a separate, personal, nonofficial host-monitoring tool.
- Did not download, unpack, install, execute, or reverse-engineer ARO packages.
- Did not inspect live process tables, service units, permissions, network listeners, or host logs.
- Did not stop, restart, or modify any service.
- Public documentation gaps do not prove that technical controls are absent.

## 8. Conclusion

ARO's public Linux guides establish that administrative privileges are required for the documented Server installation workflow and that Desktop installation uses the system package manager with elevated privileges. They do not establish which identity the long-running node components use or how those components are isolated from the host.

The reviewed public materials and bounded GitHub search did not provide the runtime service definitions needed to verify least privilege, systemd hardening, local Web Console exposure, or updater privilege boundaries.

**Assessment:** Linux runtime privilege and process-isolation controls are not verifiable from the public materials reviewed. This is an implementation-visibility gap, not a confirmed vulnerability.

**No vulnerability has been demonstrated.**
