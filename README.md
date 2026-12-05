# Windows Defender Firewall Administration: Inbound, Outbound & ICMP Rule Filtering

## 📖 Table of Contents
- [Introduction to Host-Based Firewalls](#-introduction-to-host-based-firewalls)
- [Project Overview](#-project-overview)
- [Objective](#-objective)
- [Lab Environment & Network Baseline](#️-lab-environment--network-baseline)
- [Firewall Traffic Architecture (ASCII Diagram)](#-firewall-traffic-architecture)
- [Step-by-Step Implementation](#-step-by-step-implementation)
  - [Phase 1: Launching Windows Defender Firewall (3 Administrative Methods)](#phase-1-launching-windows-defender-firewall-3-administrative-methods)
  - [Phase 2: Baseline IIS Web Server Check & Inbound TCP Port 80 Block](#phase-2-baseline-iis-web-server-check--inbound-tcp-port-80-block)
  - [Phase 3: Verifying & Reversing the Inbound Port 80 Block](#phase-3-verifying--reversing-the-inbound-port-80-block)
  - [Phase 4: Blocking Outbound Application Access (`msedge.exe`)](#phase-4-blocking-outbound-application-access-msedgeexe)
  - [Phase 5: Verifying & Reversing the Outbound Browser Block](#phase-5-verifying--reversing-the-outbound-browser-block)
  - [Phase 6: Blocking Inbound ICMPv4 Ping Requests](#phase-6-blocking-inbound-icmpv4-ping-requests)
  - [Phase 7: Verifying & Reversing the Inbound ICMPv4 Block](#phase-7-verifying--reversing-the-inbound-icmpv4-block)
- [Operational Takeaways & Hardening Best Practices](#-operational-takeaways--hardening-best-practices)
- [Disclaimer](#️-disclaimer)

---

## Introduction to Host-Based Firewalls
**Windows Defender Firewall with Advanced Security** (`wf.msc`) is a stateful, host-based packet filtering firewall built into Windows Server and client operating systems. While perimeter network firewalls inspect traffic entering and leaving a subnet, host-based firewalls enforce granular access control directly on the endpoint—governing traffic by **port**, **protocol**, **IP scope**, **network profile** (Domain, Private, Public), and **executable binary path**.

By default, Windows Defender Firewall blocks unsolicited inbound connections that do not match an explicit allow rule while permitting outbound connections unless explicitly blocked. Understanding how to create, test, disable, and audit custom inbound and outbound rules is essential for reducing endpoint attack surface and containing unauthorized lateral movement or egress traffic.

## Project Overview
This lab documents end-to-end host firewall administration on **Windows Server 2022**. Across 50 step-by-step captures, the project demonstrates three core firewall administrative workflows:
1. **Inbound Port Rule (`Block Port - 80`):** Blocking incoming HTTP traffic to a local IIS web server (`192.168.139.131/web/test.html`) and validating the state change using PowerShell (`Test-NetConnection`) and a web browser.
2. **Outbound Program Rule (`Block Edge Browser`):** Blocking a specific binary (`msedge.exe`) from establishing outbound internet connections across all network profiles.
3. **Inbound Custom Protocol Rule (`Block Inbound Ping (ICMPv4)`):** Filtering ICMPv4 echo requests to prevent host discovery via ping sweeps and validating packet loss from a remote host (`192.168.139.1`).

## Objective
1. Navigate to **Windows Defender Firewall with Advanced Security** using three administrative methods (Search, Control Panel, and `wf.msc`).
2. Create, test, and disable an **Inbound TCP Port 80** block rule against a live Windows Server 2022 IIS web server.
3. Create, test, and disable an **Outbound Program** block rule targeting `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`.
4. Create, test, and disable a **Custom Inbound ICMPv4** block rule to drop incoming ping requests.
5. Validate every rule transition empirically using PowerShell (`Test-NetConnection`), Command Prompt (`ping`), and browser requests.

## Lab Environment & Network Baseline
* **Target Server OS:** Windows Server 2022 (Active Private Profile: `Network 2`)
* **Target Server IPv4 (`Ethernet0`):** `192.168.139.131`
* **Client / Host IPv4 (`VMnet8`):** `192.168.139.1`
* **Hosted Web Service:** Internet Information Services (IIS) on `TCP/80` (`/web/test.html`)
* **Management Snap-In:** Windows Defender Firewall with Advanced Security (`wf.msc`)
* **Verification Utilities:** PowerShell 5.1 (`Test-NetConnection`), Command Prompt (`ping`), Microsoft Edge / Chromium

---

## Firewall Traffic Architecture

```text
+---------------------------------------------------------------------------------------------------+
|                   WINDOWS SERVER 2022 HOST FIREWALL FILTERING ARCHITECTURE (wf.msc)               |
+---------------------------------------------------------------------------------------------------+

  [ Remote Host / Client: 192.168.139.1 ]                  [ Windows Server 2022: 192.168.139.131 ]
                                                           |
  1. HTTP Request (TCP Port 80) -------------------------->|---> [ Inbound Rule: Block Port - 80 ]
     Test-NetConnection -Port 80                           |     - Active: TcpTestSucceeded = False
     [http://192.168.139.131/web/test.html](http://192.168.139.131/web/test.html)                  |     - Disabled: IIS Webpage Loads
                                                           |
  2. ICMP Echo Request (Ping) ---------------------------->|---> [ Inbound Rule: Block Inbound Ping ]
     ping 192.168.139.131                                  |     - Active: 100% Loss (Timed Out)
                                                           |     - Disabled: 0% Loss (TTL=128 Reply)
                                                           |
  [ Internet / External Web (443/80) ] <-------------------|<--- [ Outbound Rule: Block Edge Browser ]
                                                           |     - Target: ...\Application\msedge.exe
                                                           |     - Active: Page Unreachable
                                                           |     - Disabled: Google.com Loads
+---------------------------------------------------------------------------------------------------+
```

---

## Step-by-Step Implementation

### Phase 1: Launching Windows Defender Firewall (3 Administrative Methods)

Logged into the **Windows Server 2022** desktop environment to begin host firewall configuration.
<br>

![Windows Server 2022 Desktop](images/01-logged-into-windows-server-2022.png)

**Method 1 (Start Menu Search):** Typed `firewall` into the Windows search bar and selected **Windows Defender Firewall**.
<br>

![Search Firewall in Start Menu](images/02-searched-for-firewall.png)

Opened the **Windows Defender Firewall** overview, confirming the firewall was enabled across **Private networks** (`Network 2`, Connected) and **Guest or public networks**, then clicked **Advanced settings**.
<br>

![Windows Defender Firewall Control Panel](images/03-opened-windows-defender-firewall.png)

Opened **Windows Defender Firewall with Advanced Security**, showing default profile states (Domain, Private Active, and Public) configured to block unmatched inbound connections and allow unmatched outbound connections.
<br>

![Windows Defender Firewall with Advanced Security](images/04-opened-windows-defender-firewalls-advance-settings.png)

**Method 2 (Control Panel Navigation):** Alternatively, searched for **Control Panel** from the Start menu and opened **System and Security**.
<br>

![Open Control Panel](images/05-or-search-open-control-panel.png)

Selected **System and Security** inside the Control Panel category view.
<br>

![Select System and Security](images/06-click-system-and-security.png)

Clicked **Windows Defender Firewall** under System and Security.
<br>

![Click Windows Defender Firewall](images/07-click-windows-defender-firewall.png)

Arrived at the same **Windows Defender Firewall** status screen where **Advanced settings** can be accessed.
<br>

![Firewall Status Screen via Control Panel](images/08-same-screen-opens.png)

**Method 3 (Direct Administrative Shortcut):** Pressed `Win + R` to open the **Run** dialog and entered **`wf.msc`** to launch the firewall snap-in directly with administrative privileges.
<br>

![Run Shortcut wf.msc](images/09-or-use-win-r-run-type-shortcut.png)

Confirmed direct access to the **Windows Defender Firewall with Advanced Security** console.
<br>

![Advanced Security Console Opened](images/10-windows-defender-firewall-opens.png)

---

### Phase 2: Baseline IIS Web Server Check & Inbound TCP Port 80 Block

Selected **Inbound Rules** in the left navigation tree to inspect existing incoming firewall rules.
<br>

![Inspect Inbound Rules](images/11-opened-and-checked-inbound-rules.png)

Opened **Windows PowerShell** via the Start menu to verify baseline TCP port 80 connectivity.
<br>

![Open Windows PowerShell](images/12-open-powershell.png)

Executed `Test-NetConnection -ComputerName 192.168.139.131 -Port 80`, confirming the port was open and accepting connections (`TcpTestSucceeded : True`).
<br>

![Baseline PowerShell Port 80 Check](images/13-check-port-80-status.png)

Opened `http://192.168.139.131/web/test.html` in a web browser, confirming the Windows Server 2022 IIS webpage rendered normally prior to adding the block rule.
<br>

![Baseline IIS Webserver Page](images/14-check-port-80-webserver-page.png)

Clicked **New Rule...** in the Inbound Rules Actions pane and selected **Port** as the rule type.
<br>

![New Inbound Rule Wizard Port](images/15-create-new-inbound-rule.png)

Selected **TCP** and entered **`80`** under **Specific local ports**.
<br>

![Select TCP Port 80](images/16-select-tcp-type-port-80.png)

Selected **Block the connection** to deny incoming HTTP requests on port 80.
<br>

![Select Block Connection](images/17-select-block-to-block-port-80.png)

Checked all three network profiles (**Domain**, **Private**, and **Public**) so the rule applies regardless of active network zone.
<br>

![Apply to All Profiles](images/18-select-all-profiles.png)

Named the rule **`Block Port - 80`**, added a description, and clicked **Finish**.
<br>

![Name Block Port 80 Rule](images/19-name-the-rule.png)

Verified that **`Block Port - 80`** appeared as active (`Enabled: Yes`, `Action: Block`, `Local Port: 80`) in the Inbound Rules table.
<br>

![Block Port 80 Rule Visible](images/20-rule-block-port-80-is-visible.png)

---

### Phase 3: Verifying & Reversing the Inbound Port 80 Block

Re-ran `Test-NetConnection -ComputerName 192.168.139.131 -Port 80` from the remote host (`192.168.139.1`), confirming incoming TCP port 80 connections were blocked (`TcpTestSucceeded : False`).
<br>

![Verify Port 80 Blocked in PowerShell](images/21-verify-port-80-blocked.png)

Refreshed `http://192.168.139.131/web/test.html` in the browser, confirming the IIS site could no longer be reached (`ERR_CONNECTION_TIMED_OUT`).
<br>

![Verify Webserver Timed Out](images/22-verify-port-80-webserver-page.png)

Selected **`Block Port - 80`** in **Inbound Rules** and clicked **Disable Rule** in the right-hand Actions pane to test rule toggling without deleting the rule.
<br>

![Disable Block Port 80 Rule](images/23-to-unblock-select-block-port-80-rule-click-disable-rule.png)

Confirmed **`Block Port - 80`** changed to `Enabled: No`.
<br>

![Block Port 80 Rule Disabled](images/24-block-port-80-rule-disabled.png)

Re-ran `Test-NetConnection -ComputerName 192.168.139.131 -Port 80`, confirming connectivity was immediately restored (`TcpTestSucceeded : True`).
<br>

![Verify Port 80 Unblocked in PowerShell](images/25-port-80-unblocked.png)

Reloaded `http://192.168.139.131/web/test.html` in the browser, confirming the IIS webpage loaded again.
<br>

![Verify Webserver Accessible Again](images/26-port-80-webserver-unblocked.png)

---

### Phase 4: Blocking Outbound Application Access (`msedge.exe`)

Switched to **Outbound Rules** in the left navigation pane and clicked **New Rule...** (selecting **Custom**) to restrict outbound internet access for a specific executable.
<br>

![New Outbound Rule Wizard](images/27-new-outbound-rule-block-edge-browser.png)

In the **Program** step, selected **This program path** and clicked **Browse...** to locate the Microsoft Edge binary.
<br>

![Browse Program Path](images/28-browse-and-select-edge-browser.png)

Navigated to `C:\Program Files (x86)\Microsoft\Edge\Application\` and selected **`msedge.exe`**.
<br>

![Select msedge.exe Executable](images/29-select-msedge-exe.png)

Left **Protocol type** set to **Any** so all outbound ports and protocols initiated by `msedge.exe` are matched.
<br>

![Configure Outbound Protocol and Ports](images/30-config-port-and-protocol.png)

In the **Scope** step, left both local and remote IP addresses set to **Any IP address**.
<br>

![Configure Outbound IP Scope](images/31-config-scope.png)

In the **Action** step, selected **Block the connection**.
<br>

![Block Outbound Connection](images/32-block-outbound-connection.png)

Applied the outbound rule across **Domain**, **Private**, and **Public** profiles.
<br>

![Apply Outbound Rule to All Profiles](images/33-select-all-domains.png)

Named the rule **`Block Edge Browser`**, added a description, and clicked **Finish**.
<br>

![Name Block Edge Browser Rule](images/34-name-the-rule.png)

---

### Phase 5: Verifying & Reversing the Outbound Browser Block

Opened Microsoft Edge and navigated to `https://www.google.com`, verifying that outbound traffic from `msedge.exe` was blocked (*"Hmmm... can't reach this page"*).
<br>

![Verify Edge Outbound Blocked](images/35-verify-ms-edge-web-browser.png)

Selected **`Block Edge Browser`** in **Outbound Rules** and clicked **Disable Rule**.
<br>

![Disable Block Edge Browser Rule](images/36-select-the-rule-and-disable.png)

Confirmed **`Block Edge Browser`** changed to `Enabled: No`.
<br>

![Verify Edge Rule Disabled](images/37-verify-disabled-rule.png)

Refreshed `https://www.google.com` in Microsoft Edge, confirming outbound web access was restored immediately.
<br>

![Verify Edge Internet Restored](images/38-check-verify-ms-edge-web-browser.png)

---

### Phase 6: Blocking Inbound ICMPv4 Ping Requests

Returned to **Inbound Rules**, launched the **New Inbound Rule Wizard**, and selected **Custom** to block incoming ping probes.
<br>

![New Custom Inbound Rule for Ping](images/39-create-new-rule-block-ping.png)

In the **Program** step, selected **All programs** so incoming ICMP packets are filtered globally across the host.
<br>

![Select All Programs for ICMP Rule](images/40-select-all-programs.png)

In **Protocol and Ports**, changed **Protocol type** to **ICMPv4** (Protocol number `1`).
<br>

![Select ICMPv4 Protocol](images/41-protocol-type-icmp-v4.png)

Clicked **Customize...** next to ICMP settings, selected **All ICMP types**, and clicked **OK**.
<br>

![Select All ICMP Types](images/42-select-all-icmp-types.png)

Left the **Scope** set to **Any IP address** for both local and remote addresses.
<br>

![Configure ICMP Scope Any IP](images/43-scope-any-ip.png)

Selected **Block the connection** in the **Action** step.
<br>

![Block ICMP Connection](images/44-action-select-block-connection.png)

Applied the ICMPv4 rule across **Domain**, **Private**, and **Public** profiles.
<br>

![Apply ICMP Rule to All Profiles](images/45-select-all-profiles.png)

Named the rule **`Block Inbound Ping (ICMPv4)`**, added a description, and clicked **Finish**.
<br>

![Name Block Inbound Ping Rule](images/46-name-the-rule.png)

Confirmed **`Block Inbound Ping (ICMPv4)`** was active (`Enabled: Yes`, `Action: Block`, `Protocol: ICMPv4`) at the top of the **Inbound Rules** list.
<br>

![Verify Block Inbound Ping Rule Created](images/47-check-created-rule.png)

---

### Phase 7: Verifying & Reversing the Inbound ICMPv4 Block

Ran `ping 192.168.139.131` from Command Prompt (`C:\Users\dhana>`), verifying 100% packet loss (`4 x Request timed out.`) while the ICMPv4 block rule was active.
<br>

![Verify Ping Timed Out](images/48-verify-created-rule.png)

Disabled **`Block Inbound Ping (ICMPv4)`** (`Enabled: No`) in **Inbound Rules**.
<br>

![Disable Block Inbound Ping Rule](images/49-icmp-block-rule-disabled.png)

Re-ran `ping 192.168.139.131` in Command Prompt, confirming immediate ICMP echo replies (`bytes=32 time<=1ms TTL=128`, `0% loss`).
<br>

![Verify Ping Replies Restored](images/50-verified-rule-disabled.png)

---

## Operational Takeaways & Hardening Best Practices
* **Explicit Block Precedence:** In Windows Defender Firewall, explicit **Block** rules always take precedence over matching **Allow** rules (except when overridden by authenticated IPsec bypass rules), allowing administrators to rapidly quarantine specific ports or binaries during incident response.
* **Application-Level Egress Control:** Binding outbound rules to exact binary paths (such as `msedge.exe` or unauthorized administrative tools) prevents rogue processes or non-standard applications from establishing outbound command-and-control (C2) channels.
* **Reconnaissance Mitigation (ICMP Filtering):** Blocking unsolicited inbound ICMPv4 echo requests across Public and untrusted profiles reduces host visibility against automated network ping sweeps while still allowing diagnostic rules to be toggled on when needed.
* **Non-Destructive Rule Toggling:** Disabling rules (`Disable Rule`) rather than permanently deleting them preserves audit history and allows rapid re-enablement during maintenance windows.

---

## Disclaimer
This lab was conducted in an isolated local virtual lab environment (`192.168.139.0/24`) strictly for Windows Server systems administration, host firewall hardening, and educational documentation.
