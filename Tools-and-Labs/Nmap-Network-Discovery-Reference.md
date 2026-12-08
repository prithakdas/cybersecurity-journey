# Nmap — Network Discovery & Service Enumeration Reference

> **Status:** Educational tool reference. Nmap is included in the documented cybersecurity tool inventory and has been used in the user's VAPT learning context. This guide describes safe, reproducible workflow concepts; it does not claim that every option or scan type has been practiced.

Use Nmap only against systems you own, isolated lab networks, CTF infrastructure where scanning is permitted, or assets explicitly covered by written authorization. Confirm exact IP ranges, exclusions, scan windows, permitted intensity, and rate limits first. A discovered host is not automatically in scope.

## 1. Purpose and mental model

Nmap (Network Mapper) helps identify reachable hosts, exposed TCP/UDP ports, and likely services. Optional probes can estimate service versions and operating-system characteristics. It supports network inventory and security assessment, but its output is an observation—not proof that a service is vulnerable.

A useful sequence is:

1. Confirm the authorized target list.
2. Perform low-impact host discovery where permitted.
3. Identify relevant ports.
4. Request service/version detection only where justified.
5. Validate important observations with an appropriate protocol-level check.
6. Save results, record scan options, and report uncertainty.

Avoid jumping straight to broad, high-intensity scans.

## 2. Scope-first preparation

Before running a command, record:

- Authorized IP address or CIDR range and any exclusions.
- Whether host discovery is permitted or hosts must be treated as online.
- TCP, UDP, or both; approved port range.
- Allowed timing and concurrency.
- Whether service probes, OS detection, or NSE scripts are permitted.
- Scan window, point of contact, and stop conditions.
- Output location and evidence-retention rules.

Use a small lab subnet or a single explicitly authorized lab host while learning. Never scan a public range just because it appears in DNS, a certificate, or another tool's output.

## 3. Basic workflow examples

The examples use documentation-only placeholders. Replace them only with an address inside an authorized lab or engagement scope.

### Check Nmap availability

```bash
nmap --version
```

Record the version when reproducibility matters. Options and probe databases can change between releases.

### Host discovery only

```bash
nmap -sn <AUTHORIZED_LAB_CIDR>
```

This performs host discovery without a port scan. Discovery may be blocked or filtered, so a host that appears down is not necessarily offline.

### A limited TCP port check

```bash
nmap -sT -p 22,80,443 <AUTHORIZED_LAB_IP>
```

A TCP connect scan asks the operating system to complete a connection. It is useful when raw-packet privileges are unavailable, but creates normal connection attempts that may be logged.

### Service/version identification on selected ports

```bash
nmap -sV -p 22,80,443 <AUTHORIZED_LAB_IP>
```

Version detection sends application probes to refine service identification. Use it only when allowed; it is more active than simply checking whether a port responds.

### Save results for later review

```bash
nmap -sT -p 22,80,443 -oA lab-service-review <AUTHORIZED_LAB_IP>
```

The `-oA` option writes normal, XML, and grepable output variants. Keep the files in approved storage and inspect them for internal addresses or other information before sharing.

These are restrained examples, not a recommendation to run every option on every target. Avoid defaulting to `-A`, broad UDP scans, NSE categories, spoofing/evasion options, or high timing templates without explicit approval and a clear need.

## 4. Understanding common port states

| State | Meaning | Important limitation |
|---|---|---|
| `open` | An application is accepting connections or packets on the port | Does not mean the service is vulnerable |
| `closed` | The host responded, but no application is listening on that port at scan time | State can change |
| `filtered` | A filter or network obstacle prevents Nmap from deciding whether the port is open | Not proof that a firewall is correctly configured |
| `unfiltered` | The probe reached the port, but Nmap cannot determine open versus closed | Commonly associated with certain scan types |
| `open|filtered` | Nmap cannot distinguish an open port from one whose probes are filtered | Common with some UDP and other probe conditions |
| `closed|filtered` | Nmap cannot distinguish closed from filtered | Treat as uncertainty, not a definitive state |

A service name beside a port may be based on the conventional port mapping. A service can run on a non-standard port; use version detection and protocol-aware validation when authorized.

## 5. Interpreting service and version results

Nmap may report a service name, product, version, device type, or CPE. Treat these as fingerprints with varying confidence:

- Confirm important versions using an authenticated inventory, vendor interface, package metadata, or a safe protocol-specific check where permitted.
- A banner may be hidden, customized, proxied, or misleading.
- Backported security fixes can make a version string appear old even when a vulnerability is patched.
- A version match does not establish exploitability. Check the vendor advisory, affected configuration, and exact build.
- Record the detection method and uncertainty instead of turning a guessed product/version into a confirmed finding.

## 6. Output and evidence handling

Prefer retaining the original output alongside a concise assessment note.

- **Normal output (`-oN`):** readable for manual review.
- **XML (`-oX`):** structured output suitable for tools and reproducible processing.
- **Grepable (`-oG`):** legacy line-oriented format; useful for simple text searches but not ideal for new integrations.
- **All formats (`-oA`):** convenient when both human review and later processing are needed.

For each scan, note the date/time, Nmap version, authorized target identifier, exact options, source network/context, and relevant limitations. Redact sensitive infrastructure details before publishing. Do not commit raw client scan output to a public repository.

## 7. Common limitations and false assumptions

- **Host discovery can be blocked:** firewalls, routing, VPNs, and endpoint policies can hide live systems.
- **A port state is time-specific:** services and filtering rules may change.
- **Port-to-service mapping is only a starting point:** services can use non-standard ports.
- **Version detection is imperfect:** banners can be absent, altered, proxied, or ambiguous.
- **Filtered does not mean secure:** it means the scan could not determine the state.
- **A scanner finding is not a vulnerability report:** manually validate exposure, configuration, affected version/build, and realistic impact.
- **Scanning can affect fragile systems:** even ordinary probes may trigger alerts, rate limits, or instability. Respect the agreed intensity and stop conditions.

## 8. Safe validation and reporting workflow

1. Compare discovered assets with the written scope; discard anything not explicitly authorized.
2. Confirm whether the port is expected to be exposed for the asset's role.
3. Identify the service with proportionate, approved probes.
4. Verify the software version and patch status using reliable owner/vendor evidence.
5. Determine whether the exposure creates a meaningful security impact in context.
6. Preserve minimal sanitized output and explain confidence/limitations.
7. Recommend disabling unnecessary services, restricting network access, patching supported software, and monitoring required services.
8. Retest only within the approved window and record the actual result.

Do not attempt exploitation merely because Nmap identifies a service or version.

## 9. Learning versus completed activity

This page is a tool reference. Its example commands are not a record of a new scan or lab completion. Record an actual exercise separately with:

- Lab ownership/authorization and a non-sensitive target description.
- Objective and exact command/options.
- Nmap version and environment.
- Key observations and interpretation.
- Limitations or unexpected behavior.
- What was manually validated.
- A sanitized output excerpt, if safe to publish.

Do not record a result unless the scan was actually performed.

## 10. Official references

- [Nmap documentation hub](https://nmap.org/docs.html)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Host discovery](https://nmap.org/book/man-host-discovery.html)
- [Service and version detection](https://nmap.org/book/man-version-detection.html)
- [Port scanning basics](https://nmap.org/book/man-port-scanning-basics.html)
- [Output formats](https://nmap.org/book/output.html)

---

`root@lordkraken:~/cybersecurity-journey/Tools-and-Labs$`
