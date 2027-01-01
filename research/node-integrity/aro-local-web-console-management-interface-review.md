# Research 016 — ARO Local Web Console and Management Interface Security Review

**Project:** ARO Security Research Lab  
**Review type:** Public documentation and interface-boundary review  
**Status:** Completed — implementation details remain unverified  
**Date:** 1 January 2027

## 1. Objective

Review the security-relevant information publicly documented for the ARO Server Local Web Console, including its documented address, purpose, network exposure, authentication, access control, and relationship to node onboarding.

This is a documentation review, not a penetration test or assessment of a live console.

## 2. Scope and methodology

Reviewed public ARO documentation:

- ARO Server Installation Guide
- ARO Server FAQ & Troubleshooting
- ARO Desktop Installation Guide
- ARO Desktop FAQ & Troubleshooting

The review compared the documented local-console workflow with the published port guidance and the previously documented node serial-number/device-binding workflow.

No live ARO server, dashboard, Web Console, API, or network endpoint was accessed. No port scan, request, credential attempt, endpoint enumeration, or authentication test was performed. No ARO package was downloaded, unpacked, installed, or executed.

## 3. Documented behaviour

### 3.1 Local Web Console address

The ARO Server Installation Guide instructs an operator to open the Web Console at `[Your IP:40001]`. It gives a public-IP example and says the 19-digit serial number is displayed near the top of the console.

The guide also says network connection settings can be adjusted in the Web Console.

**What this establishes:** the documentation presents a local management interface on port 40001 and describes it as part of initial node setup.

**What it does not establish:** whether the example is intended to be reachable from the public internet, whether the service binds to loopback, a LAN interface, or all interfaces, whether a reverse proxy is involved, or whether access is restricted by firewall rules.

### 3.2 Relationship to node activation

The installation guide instructs operators to retrieve the serial number from the Web Console and enter it in the ARO Dashboard to start activation. The dashboard is described as recognizing the software image instance.

This confirms that the console exposes an identifier used in the documented onboarding process. It does not establish that possession of the serial number alone authorizes node binding, nor does it describe the full authentication or proof-of-device process.

Research 014 separately reviews the documented serial-number and device-binding lifecycle. This report focuses on the local management interface and its exposure boundary.

### 3.3 Published port guidance

The ARO Server FAQ lists the following ports:

- Inbound: UDP all ports; TCP 80, 443, and 9500–9700
- Outbound: UDP 40001–40100; TCP 443 and 30002 and 40001–40100

The installation guide separately documents the Web Console at port 40001.

The documentation does not explain how the port guidance relates to the local Web Console. In particular, it does not state whether TCP 40001 is expected to be reachable inbound from an operator's LAN, from the public internet, only through a local proxy, or through another connection path.

The port list and console instructions should therefore not be treated as proof of an exposed internet-facing service or as proof that the console is safely restricted.

### 3.4 Authentication and session controls

The reviewed documentation does not describe:

- Whether the console requires login or another authentication step
- How credentials are provisioned, stored, changed, or recovered
- Whether authentication is tied to the operating-system account or ARO account
- Whether sessions expire or can be revoked
- Whether login attempts are rate-limited or audited
- Whether management actions require re-authentication or authorization by role
- Whether CSRF protections or equivalent request-origin controls are used

These are undocumented implementation details, not confirmed weaknesses.

### 3.5 Transport and network binding

The installation guide shows an IP-and-port address without specifying an HTTPS scheme or describing TLS certificate handling. The reviewed material does not document:

- Whether console traffic is encrypted with TLS
- Certificate identity, trust, renewal, or validation behaviour
- Interface binding (loopback, LAN, or all interfaces)
- Firewall defaults or recommended source-address restrictions for port 40001
- Whether a local reverse proxy or authenticated tunnel is required
- Whether the console is disabled after initial setup

The absence of these details in the reviewed guides does not prove that encryption or access restrictions are absent in the software.

## 4. Security-relevant observations

| ID | Observation | Evidence boundary |
|---|---|---|
| O-01 | The Server Installation Guide documents a Web Console at the server IP on port 40001. | Directly documented. Actual bind address and reachability unknown. |
| O-02 | The console displays a 19-digit serial number used in the Dashboard activation flow. | Directly documented. Serial-number authorization properties unknown. |
| O-03 | The console can be used to adjust network connection settings. | Directly documented. Available actions and authorization checks unknown. |
| O-04 | The Server FAQ lists inbound and outbound port ranges but does not explain the console's specific exposure model. | Directly documented gap. |
| O-05 | The reviewed guides do not explain console authentication, session management, TLS, or interface binding. | Documentation gap only; implementation may contain controls not described in the guides. |

No observation above is a confirmed vulnerability.

## 5. Questions for ARO

1. Is the Local Web Console intended to be reachable only from the host or trusted LAN, or can it be exposed on a public interface?
2. Which interface does the console bind to by default, and can operators restrict it to loopback or a trusted management network?
3. Is access protected by authentication? If so, how are credentials provisioned, stored, rotated, and recovered?
4. Does the console use HTTPS/TLS by default? If so, how are certificates and trust handled?
5. Is port 40001 intended to be inbound-reachable, despite the FAQ listing it in the outbound range?
6. Can the console be disabled or restricted after initial node activation?
7. Are management actions and authentication events logged, and are there rate limits or session-expiry controls?
8. Is there a recommended secure deployment configuration for operators managing servers remotely?

## 6. Recommended documentation improvements

ARO could make the management-interface security boundary clearer by publishing:

- The default bind address and intended network reachability
- A clear explanation of port 40001 and how it relates to the published firewall table
- Authentication requirements and credential lifecycle
- TLS behaviour and certificate verification guidance
- Recommended firewall rules, including trusted-source restrictions
- Guidance for disabling or restricting the console after onboarding
- Session timeout, rate-limiting, and audit-log behaviour

## 7. Limitations

This review is limited to the cited public documentation. It does not establish the behaviour of any deployed ARO Server version, package, or production environment.

No console was accessed. No endpoint or port was probed. No credentials or serial numbers were collected or tested. No package was downloaded, unpacked, reverse-engineered, or executed. No host configuration was inspected or modified.

A documentation gap must not be represented as proof that a control is missing in the implementation.

## 8. Conclusion

Public ARO documentation describes a Local Web Console at port 40001, used to view a node serial number and adjust network settings during server setup. It also publishes general inbound and outbound port guidance, but does not explain the console's authentication model, TLS protection, interface binding, or precise network exposure.

The main result is an **interface-security documentation gap**. The available evidence is insufficient to determine whether the console is appropriately restricted or exposed in any deployed environment. No vulnerability has been confirmed.

Further assessment would require implementation documentation or a test environment and written authorization from ARO defining the permitted scope.
