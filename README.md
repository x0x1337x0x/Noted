# First-Hour Assessment Assistant

> A beginner-friendly, low-noise, MITRE ATT&CK-aligned guide for authorized internal red team assessments.

![Project Status](https://img.shields.io/badge/status-concept-blue)
![Focus](https://img.shields.io/badge/focus-authorized%20assessment-green)
![Noise](https://img.shields.io/badge/noise-low-lightgrey)
![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-aligned-red)

---

## Why This Project Exists

Many beginners learn commands before they learn assessment thinking.

This project teaches a safer and more realistic mindset:

> Before scanning or exploiting anything, understand where you are, what the system already knows, what assets are visible, and what business impact those assets may have.

The goal is not to teach reckless hacking. The goal is to help junior assessors, internal security staff, blue teamers, and students learn how to build situational awareness during an authorized assessment.

---

## Core Idea

The application guides users through the first hour of an internal assessment using:

- Low-noise discovery methods
- Native operating system commands
- Expected output examples
- MITRE ATT&CK mapping
- Business/security impact explanation
- Flowcharts for decision-making
- A final asset and risk summary

---

## Assessment Flow

```mermaid
flowchart TD
    A[Start Authorized Assessment] --> B[Confirm Scope and Rules]
    B --> C[Understand Current User Context]
    C --> D[Identify Local Network Configuration]
    D --> E[Discover DNS and Domain Clues]
    E --> F[Review Routes and Reachable Networks]
    F --> G[Review Active Connections]
    G --> H[Identify Existing Shares and Mapped Drives]
    H --> I[Build Initial Asset Map]
    I --> J[Prioritize What Matters]
    J --> K[Generate Beginner-Friendly Assessment Notes]
```

---

## Noise Rating Guide

| Rating | Meaning |
|---|---|
| Very Low | Local command only. Usually no network traffic beyond normal system behavior. |
| Low | Small number of normal-looking queries, such as DNS lookup. |
| Medium | Broader enumeration or multiple remote requests. |
| High | Scanning, brute force, exploitation, or noisy automated activity. |

This project focuses mainly on **Very Low** and **Low** activities.

---

# Module 1: Confirm Scope First

## Objective

Make sure the user understands what is allowed before collecting anything.

## Method

Ask the user to record:

- Client or organization name
- Authorized IP ranges
- In-scope domains
- Out-of-scope systems
- Testing window
- Allowed tooling
- Emergency contact
- Whether testing is internal, external, or hybrid

## Flowchart

```mermaid
flowchart TD
    A[Receive Assessment Scope] --> B{Is scope written?}
    B -- No --> C[Stop and request written authorization]
    B -- Yes --> D{Are IP ranges/domains defined?}
    D -- No --> E[Clarify scope before testing]
    D -- Yes --> F[Begin low-noise discovery]
```

## Why This Method Is Used

Beginners often rush into commands. Scope confirmation prevents accidental testing against systems that are not authorized.

## Impact If Skipped

- Legal risk
- Business disruption
- Testing the wrong environment
- Invalid assessment results

## MITRE ATT&CK Category

This is not an ATT&CK technique. It is an assessment governance step.

---

# Module 2: Identify Current User Context

## Objective

Understand which user account is being used and whether the session is domain joined.

## Noise Level

Very Low

## Windows Commands

```powershell
whoami
hostname
echo %USERDOMAIN%
```

## Linux/macOS Commands

```bash
whoami
hostname
id
```

## Expected Output

```text
corp\\j.smith
WS-1042
CORP
```

## What You Learn

- Current username
- Hostname
- Domain or local context
- Whether the user appears to be part of an enterprise environment

## Why This Method Is Used

This is a local-only check. It teaches beginners to understand identity context before attempting broader discovery.

## Impact

Knowing the user context helps determine:

- Whether the assessment account has normal or privileged access
- Which domain the workstation belongs to
- Whether findings may relate to identity, privilege, or access control

## MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---|---|---|
| Discovery | System Owner/User Discovery | T1033 |

## Flowchart

```mermaid
flowchart TD
    A[Run whoami] --> B{Domain user?}
    B -- Yes --> C[Record domain and username]
    B -- No --> D[Record local account context]
    C --> E[Ask: is this standard user or privileged?]
    D --> E
```

---

# Module 3: Discover Local Network Configuration

## Objective

Understand the local IP address, subnet, default gateway, and DNS servers.

## Noise Level

Very Low

## Windows Command

```powershell
ipconfig /all
```

## Linux Command

```bash
ip addr
ip route
cat /etc/resolv.conf
```

## Expected Output

```text
IPv4 Address . . . . . . . . . . : 10.20.15.45
Subnet Mask . . . . . . . . . . : 255.255.255.0
Default Gateway . . . . . . . . : 10.20.15.1
DNS Servers . . . . . . . . . . : 10.20.15.10
                                      10.20.15.11
```

## What You Learn

- Current subnet
- Gateway
- DNS servers
- Possible internal infrastructure
- Potential network segmentation clues

## Why This Method Is Used

The local system already has this information. No scanning is needed.

## Impact

This information helps beginners identify likely infrastructure systems such as DNS servers, gateways, and possible domain controllers.

## MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---|---|---|
| Discovery | System Network Configuration Discovery | T1016 |

## Flowchart

```mermaid
flowchart TD
    A[Collect IP Configuration] --> B[Record IP Address]
    A --> C[Record Gateway]
    A --> D[Record DNS Servers]
    D --> E{DNS server is internal?}
    E -- Yes --> F[Mark as high-value infrastructure clue]
    E -- No --> G[Record as external/public resolver]
```

---

# Module 4: Discover Routes and Reachable Segments

## Objective

Understand which networks the workstation already knows how to reach.

## Noise Level

Very Low

## Windows Command

```powershell
route print
```

## Linux/macOS Command

```bash
ip route
netstat -rn
```

## Expected Output

```text
10.20.0.0/16 via 10.20.15.1
10.30.0.0/16 via 10.20.15.1
0.0.0.0/0 via 10.20.15.1
```

## What You Learn

- Local subnet
- Additional routed internal networks
- VPN routes
- Default route
- Possible segmentation boundaries

## Why This Method Is Used

Routing tables show reachable paths without probing those networks.

## Impact

This can help identify business units, data center networks, VPN ranges, or restricted segments that need careful handling.

## MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---|---|---|
| Discovery | System Network Configuration Discovery | T1016 |

## Flowchart

```mermaid
flowchart TD
    A[Review Route Table] --> B{More than one private subnet?}
    B -- Yes --> C[Record possible internal segments]
    B -- No --> D[Record local subnet only]
    C --> E[Prioritize based on scope]
    D --> E
```

---

# Module 5: Review Active Network Connections

## Objective

Identify systems the workstation is already communicating with.

## Noise Level

Very Low

## Windows Command

```powershell
netstat -ano
```

Alternative PowerShell:

```powershell
Get-NetTCPConnection
```

## Linux/macOS Command

```bash
ss -tunap
netstat -tunap
```

## Expected Output

```text
10.20.15.45:52100 -> 10.20.15.10:53
10.20.15.45:52120 -> 10.20.15.20:443
10.20.15.45:52135 -> 10.20.15.30:445
```

## What You Learn

- DNS servers in use
- Internal web services
- File servers
- Authentication or directory services
- Existing business application dependencies

## Why This Method Is Used

Active connections reveal systems the workstation naturally depends on. This is usually more useful and less noisy than blindly scanning a subnet.

## Impact

Helps identify high-value assets and normal traffic patterns. This can guide safer prioritization.

## MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---|---|---|
| Discovery | System Network Connections Discovery | T1049 |

## Flowchart

```mermaid
flowchart TD
    A[Review Active Connections] --> B{Connection to port 53?}
    B -- Yes --> C[Record DNS server]
    A --> D{Connection to port 445?}
    D -- Yes --> E[Record possible file server]
    A --> F{Connection to port 443/80?}
    F -- Yes --> G[Record possible internal web app]
    C --> H[Build asset list]
    E --> H
    G --> H
```

---

# Module 6: Discover Existing Shares and Mapped Drives

## Objective

Identify file shares the current user is already connected to.

## Noise Level

Very Low

## Windows Command

```powershell
net use
```

## Expected Output

```text
Z: \\FILE01\Finance
Y: \\FILE01\Shared
X: \\APP01\Deployments
```

## What You Learn

- File server names
- Department shares
- Shared business resources
- Existing access paths

## Why This Method Is Used

Mapped drives represent access that already exists. This teaches beginners to observe current permissions before looking for new access.

## Impact

File shares may contain sensitive business data, configuration files, scripts, or operational documents. They are often important for both red team assessment and defensive hardening.

## MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---|---|---|
| Discovery | Network Share Discovery | T1135 |

## Flowchart

```mermaid
flowchart TD
    A[Run net use] --> B{Mapped drives found?}
    B -- Yes --> C[Record server and share names]
    B -- No --> D[Record no mapped shares]
    C --> E{Share name suggests sensitive function?}
    E -- Yes --> F[Flag for careful authorized review]
    E -- No --> G[Keep in asset inventory]
```

---

# Module 7: Resolve Known Internal Names

## Objective

Use normal DNS lookups to resolve known internal hostnames such as intranet, fileserver, or domain names provided in scope.

## Noise Level

Low

## Windows/Linux/macOS Commands

```bash
nslookup intranet
nslookup fileserver
nslookup corp.local
```

## Expected Output

```text
Name: intranet.corp.local
Address: 10.20.15.50

Name: fileserver.corp.local
Address: 10.20.15.20
```

## What You Learn

- Internal hostnames
- IP addresses
- Naming conventions
- Likely business applications

## Why This Method Is Used

DNS queries are normal network activity and can reveal useful assets without broad scanning.

## Impact

DNS results help build the first version of the asset map and identify important internal services.

## MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---|---|---|
| Discovery | Remote System Discovery | T1018 |
| Discovery | System Network Configuration Discovery | T1016 |

## Flowchart

```mermaid
flowchart TD
    A[Start with known names] --> B[Run DNS lookup]
    B --> C{Resolved to internal IP?}
    C -- Yes --> D[Add hostname and IP to asset map]
    C -- No --> E[Mark unresolved and move on]
    D --> F[Classify asset by name and port clues]
```

---

# Module 8: Build the First Asset Map

## Objective

Turn raw observations into a simple picture of the environment.

## Example Asset Table

| Asset | IP Address | Source | Possible Role | Priority |
|---|---:|---|---|---|
| DNS01 | 10.20.15.10 | ipconfig / netstat | DNS / possible domain service | High |
| FILE01 | 10.20.15.20 | net use | File server | High |
| INTRANET01 | 10.20.15.50 | nslookup | Internal web app | Medium |
| GW01 | 10.20.15.1 | route table | Gateway | Medium |

## Flowchart

```mermaid
flowchart TD
    A[Collected Observations] --> B[Extract IPs]
    A --> C[Extract Hostnames]
    A --> D[Extract Services]
    B --> E[Asset Inventory]
    C --> E
    D --> E
    E --> F[Prioritize by business impact]
```

## Why This Method Is Used

Beginners need to learn how to convert output into understanding. The asset map makes the environment visible.

## Impact

A clear asset map helps prevent random testing and supports better reporting.

---

# Module 9: Prioritize What Matters

## Objective

Rank discovered systems by likely business and security impact.

## Beginner-Friendly Priority Rules

| Signal | Priority Reason |
|---|---|
| DNS server | Core infrastructure dependency |
| Domain-related hostname | Identity and authentication impact |
| File server | Possible sensitive data exposure |
| Internal web app | Business workflow or application risk |
| Database-like hostname | Potential sensitive data storage |
| Admin, mgmt, backup names | Administrative or recovery impact |

## Flowchart

```mermaid
flowchart TD
    A[Discovered Asset] --> B{Identity or DNS related?}
    B -- Yes --> C[High Priority]
    B -- No --> D{File, database, or business app?}
    D -- Yes --> E[Medium/High Priority]
    D -- No --> F[Normal Priority]
    C --> G[Document reason]
    E --> G
    F --> G
```

---

# Example Output Summary

```yaml
assessment_summary:
  mode: internal_authorized_assessment
  noise_profile: low
  current_user: CORP\\j.smith
  workstation: WS-1042
  local_ip: 10.20.15.45
  subnet: 10.20.15.0/24
  gateway: 10.20.15.1
  dns_servers:
    - 10.20.15.10
    - 10.20.15.11
  discovered_assets:
    - hostname: DNS01
      ip: 10.20.15.10
      source: ipconfig/netstat
      likely_role: DNS or directory infrastructure
      priority: high
    - hostname: FILE01
      ip: 10.20.15.20
      source: net use
      likely_role: file server
      priority: high
    - hostname: INTRANET01
      ip: 10.20.15.50
      source: nslookup
      likely_role: internal web application
      priority: medium
  mitre_coverage:
    - T1033 System Owner/User Discovery
    - T1016 System Network Configuration Discovery
    - T1049 System Network Connections Discovery
    - T1135 Network Share Discovery
```

---

# ATT&CK Coverage Dashboard Concept

```text
Discovery Coverage

T1033  System Owner/User Discovery             [DONE]
T1016  System Network Configuration Discovery  [DONE]
T1049  System Network Connections Discovery    [DONE]
T1135  Network Share Discovery                 [DONE]
T1018  Remote System Discovery                 [PARTIAL]
```

---

# Suggested App Features

## MVP

- Guided assessment checklist
- Command examples
- Expected output examples
- Noise rating
- ATT&CK mapping
- Manual asset entry
- Markdown report export

## Nice-to-Have

- Paste command output and auto-parse assets
- Mermaid asset graph generation
- MITRE coverage tracker
- YAML/JSON export
- Beginner explanation mode
- Blue-team detection notes
- Engagement scope reminder banner

---

# Safety and Ethics

This project is designed for:

- Authorized internal assessments
- Security training labs
- Blue-team education
- Defensive security awareness
- Junior consultant onboarding

It should not include exploit code, credential theft, stealth bypasses, persistence, or instructions for unauthorized access.

---

# Possible Repository Names

- first-hour-assessment
- redteam-first-hour
- attack-discovery-trainer
- low-noise-assessment-guide
- redteam-situational-awareness
- assessment-compass

---

# License

MIT License or Apache-2.0 are good choices for an open-source educational project.

---

# Disclaimer

Use only in environments where you have explicit written permission. This project is educational and intended to improve structured security assessment, documentation, and defensive understanding.
