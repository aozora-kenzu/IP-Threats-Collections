<a id="top"></a>

<div align="center">

# 🛡️ IP Threats Collections

### Automated Cyber Threat Intelligence (CTI) Feeds, Verified Bot Validation & Cloud/Datacenter Detection

[![Daily Release Sync](https://img.shields.io/github/actions/workflow/status/aozora-kenzu/IP-Threats-Collections/update-feeds.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=Daily%20Release)](https://github.com/aozora-kenzu/IP-Threats-Collections/actions/workflows/update-feeds.yml)
[![Latest Release](https://img.shields.io/github/v/release/aozora-kenzu/IP-Threats-Collections?style=for-the-badge&logo=github&logoColor=white&label=Release&color=0284c7)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest)
[![Release Date](https://img.shields.io/github/release-date/aozora-kenzu/IP-Threats-Collections?style=for-the-badge&label=Last%20Updated&color=0891b2)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest)
[![Total Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgithub.com%2Faozora-kenzu%2FIP-Threats-Collections%2Freleases%2Flatest%2Fdownload%2Fstats.json&query=%24.total&style=for-the-badge&logo=github&label=Total%20Downloads&color=16a34a)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/aozora-kenzu/IP-Threats-Collections/total?style=for-the-badge&label=Downloads&color=16a34a)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest)
[![License: MIT](https://img.shields.io/github/license/aozora-kenzu/IP-Threats-Collections?style=for-the-badge&logo=opensourceinitiative&logoColor=white&color=22c55e)](LICENSE)
[![PHP >= 8.0](https://img.shields.io/badge/PHP-%3E%3D%208.0-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)

[![GitHub Stars](https://img.shields.io/github/stars/aozora-kenzu/IP-Threats-Collections?style=flat-square&logo=github&color=eab308)](https://github.com/aozora-kenzu/IP-Threats-Collections/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/aozora-kenzu/IP-Threats-Collections?style=flat-square&logo=github&color=3b82f6)](https://github.com/aozora-kenzu/IP-Threats-Collections/network/members)
[![GitHub Issues](https://img.shields.io/github/issues/aozora-kenzu/IP-Threats-Collections?style=flat-square&logo=github&color=ef4444)](https://github.com/aozora-kenzu/IP-Threats-Collections/issues)
[![Sync Schedule](https://img.shields.io/badge/Schedule-Daily%2003%3A00%20UTC-0891b2?style=flat-square)](.github/workflows/update-feeds.yml)
[![Distribution](https://img.shields.io/badge/Distribution-GitHub%20Releases-6366f1?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest)
[![Datasets](https://img.shields.io/badge/Feeds-11%20Datasets-7c3aed?style=flat-square)](#dataset-catalog)
[![Indicators](https://img.shields.io/badge/Indicators-3.4M%2B%20IOCs-ea580c?style=flat-square)](#dataset-catalog)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20External-059669?style=flat-square)](#getting-started)

<p>
  <a href="#overview">Overview</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#dataset-catalog">Datasets</a> •
  <a href="#direct-consumption">Direct Download</a> •
  <a href="#getting-started">Self-Hosting</a> •
  <a href="#automation">Automation</a> •
  <a href="#production-integrations">Integrations</a> •
  <a href="#license--attribution">License</a>
</p>

</div>

---

## Overview

**IP Threats Collections** is a lightweight, zero-dependency **Cyber Threat Intelligence (CTI)** aggregation and ETL pipeline built in pure PHP. Every day at **03:00 UTC**, it fetches, normalizes, validates, and deduplicates threat feeds from authoritative security communities and official cloud/search-engine APIs, then publishes clean flat-file datasets, compressed bundles, and SHA-256 checksums directly to **[GitHub Releases](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest)**.

> [!NOTE]
> **Why GitHub Releases instead of Git commits?**
> Large daily-changing datasets (such as ~2.94M open proxy CIDRs) bloat Git history over time. By publishing compiled datasets exclusively as **rolling GitHub Release assets**, this repository stays ultra-lightweight (~50 KB to clone) while providing permanent CDN-backed download URLs, compressed `.tar.gz`/`.zip` bundles, and `SHA256SUMS.txt` integrity verification.

Whether you are hardening a reverse proxy, tuning a WAF, building an anti-fraud scoring engine, or protecting against credential stuffing and scraper abuse, this project provides **daily-updated, machine-readable datasets** covering:

- **Malicious Infrastructure:** FireHOL Level 1 (malware/C2), FireHOL Level 2 (active 48h attackers), Spamhaus DROP (hijacked netblocks), and IPsum reputation scores.
- **Anonymizers & Proxies:** Commercial VPN CIDRs, Tor exit nodes, and ~2.94M aggregated open proxy endpoints.
- **Cloud & Datacenter Ranges (Anti-Bypass):** Direct integration with official AWS, Cloudflare, DigitalOcean, and Oracle Cloud (OCI) endpoints alongside community hosting lists.
- **Verified Bots (False-Positive Prevention):** Official IPv4 CIDR ranges for Googlebot, Bingbot, OpenAI GPTBot, OpenAI SearchBot, and Applebot to safely allowlist legitimate crawlers.
- **Global & Threat ASN Intelligence:** Malicious/datacenter ASN watchlists plus a 123K+ entry worldwide ASN-to-organization/country directory.

### Compatible Security Stack

![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![HAProxy](https://img.shields.io/badge/HAProxy-106DA9?style=flat-square)
![Cloudflare WAF](https://img.shields.io/badge/Cloudflare%20WAF-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Linux iptables / ipset](https://img.shields.io/badge/Linux%20iptables%20%2F%20ipset-FCC624?style=flat-square&logo=linux&logoColor=black)
![nftables](https://img.shields.io/badge/nftables-334155?style=flat-square)
![Fail2ban](https://img.shields.io/badge/Fail2ban-DC2626?style=flat-square)
![CrowdSec](https://img.shields.io/badge/CrowdSec-4F46E5?style=flat-square)
![Suricata / Snort](https://img.shields.io/badge/Suricata%20%2F%20Snort-B91C1C?style=flat-square)
![MikroTik RouterOS](https://img.shields.io/badge/MikroTik%20RouterOS-293239?style=flat-square&logo=mikrotik&logoColor=white)

---

## Architecture

The builder ([`gets.php`](gets.php) + [`helpers.php`](helpers.php)) executes a resilient **2-phase ETL pipeline** and publishes verified artifacts directly to GitHub Releases:

```mermaid
flowchart LR
    A["Upstream CTI & Official APIs\n(JSON · CSV · Netset · TXT)"] -->|"Phase 1: Streaming cURL\n+ Fallback URLs"| B["temp/\nIsolated Raw Staging"]
    B -->|"Phase 2: FeedNormalizer\nValidate IPv4 / CIDR / ASN"| C["FeedMerger\nHash-Indexed Deduplication"]
    C -->|"Clean Sorted Output"| D["dataset/*.txt\n11 Flat-File Feeds"]
    C -.->|"Auto Cleanup"| B
    D -->|"GitHub Actions (03:00 UTC)\nSHA-256 + .tar.gz / .zip"| E["GitHub Releases (latest)\nCDN-Backed Download URLs"]
```

### Core Pipeline Modules

| Component                  | File                         | Responsibility                                                                                                                           |
| :------------------------- | :--------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| **`ThreatDatasetBuilder`** | [`gets.php`](gets.php)       | Orchestrates Phase 1 downloads, Phase 2 merges, feed filtering (`--feed=`), and build summaries (CLI & Web).                             |
| **`FeedDownloader`**       | [`helpers.php`](helpers.php) | Memory-efficient streaming cURL downloader with automatic fallback URLs and custom User-Agent handling.                                  |
| **`FeedNormalizer`**       | [`helpers.php`](helpers.php) | Parses multi-format feeds (JSON, CSV, Netset, TXT), strips comments, validates IPv4/CIDR/ASN boundaries, and handles 32-bit subnet math. |
| **`FeedMerger`**           | [`helpers.php`](helpers.php) | Merges multi-source feeds, deduplicates entries via in-memory hash indexing, and writes normalized `.txt` artifacts.                     |
| **`FileUtils`**            | [`helpers.php`](helpers.php) | Manages isolated staging (`temp/`) and output (`dataset/`) directories with automatic post-build cleanup.                                |

---

## Dataset Catalog

All compiled feeds are published daily at **03:00 UTC** under the permanent **[`latest` Release](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest)**.

### Individual Feeds

| Dataset File | Direct Download | Category | Format | Approx. Entries | Upstream Sources |
| :--- | :---: | :--- | :--- | :---: | :--- |
| `vpn.txt` | [![Download](https://img.shields.io/badge/Download-TXT-0284c7?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/vpn.txt) | Commercial VPNs | `CIDR` | ~96K | [X4BNet](https://github.com/X4BNet/lists_vpn), [Joseph Rocca](https://github.com/josephrocca/is-vpn) |
| `datacenter.txt` | [![Download](https://img.shields.io/badge/Download-TXT-0284c7?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/datacenter.txt) | Cloud & Datacenters | `CIDR` | ~106K | [AWS](https://ip-ranges.amazonaws.com/ip-ranges.json), [Cloudflare](https://www.cloudflare.com/ips-v4), [DigitalOcean](https://digitalocean.com/geo/google.csv), [Oracle OCI](https://docs.oracle.com/en-us/iaas/tools/public_ip_ranges.json), [X4BNet](https://github.com/X4BNet/lists_vpn), [Jhassine](https://github.com/jhassine/server-ip-addresses) |
| `verified_bots.txt` | [![Download](https://img.shields.io/badge/Download-TSV-10b981?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/verified_bots.txt) | Verified Crawlers & AI Bots | `TSV (CIDR, Bot, Category)` | ~270 | [Googlebot](https://developers.google.com/static/search/apis/ipranges/googlebot.json), [Bingbot](https://www.bing.com/toolbox/bingbot.json), [OpenAI](https://platform.openai.com/docs/bots), [Applebot](https://search.developer.apple.com/applebot.json) |
| `firehol_proxies.txt` | [![Download](https://img.shields.io/badge/Download-TXT-0284c7?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/firehol_proxies.txt) | Open HTTP/SOCKS Proxies | `CIDR` | ~2.94M | [FireHOL Proxies](https://github.com/firehol/blocklist-ipsets) |
| `ipsum.txt` | [![Download](https://img.shields.io/badge/Download-TSV-10b981?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/ipsum.txt) | Scored Abusive IPs | `TSV (IP, Hits)` | ~145K | [Stamparm IPsum](https://github.com/stamparm/ipsum) |
| `firehol_level2.txt` | [![Download](https://img.shields.io/badge/Download-TXT-0284c7?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/firehol_level2.txt) | Active Attackers (48h) | `CIDR` | ~15.7K | [FireHOL Level 2](https://github.com/firehol/blocklist-ipsets) |
| `firehol_level1.txt` | [![Download](https://img.shields.io/badge/Download-TXT-0284c7?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/firehol_level1.txt) | Cybercrime, Malware & C2 | `CIDR` | ~4.6K | [FireHOL Level 1](https://github.com/firehol/blocklist-ipsets) |
| `spamhaus_drop.txt` | [![Download](https://img.shields.io/badge/Download-TXT-0284c7?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/spamhaus_drop.txt) | Hijacked Networks (DROP) | `CIDR` | ~1.7K | [Spamhaus DROP](https://www.spamhaus.org/drop/) |
| `tor_exit_nodes.txt` | [![Download](https://img.shields.io/badge/Download-TXT-0284c7?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/tor_exit_nodes.txt) | Tor Anonymity Exit Nodes | `IP` | ~1.3K | [SecOps Institute](https://github.com/SecOps-Institute/Tor-IP-Addresses), [The Tor Project](https://check.torproject.org/) |
| `datacenter_asns.txt` | [![Download](https://img.shields.io/badge/Download-TSV-10b981?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/datacenter_asns.txt) | Hosting, VPN & Bad ASNs | `TSV (ASN, Name)` | ~1K | [X4BNet](https://github.com/X4BNet/lists_vpn), [Enesutku](https://github.com/enesutku/ASN-List), [Brian Hama](https://github.com/brianhama/bad-asn-list) |
| `asn_names.txt` | [![Download](https://img.shields.io/badge/Download-TSV-10b981?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/asn_names.txt) | Global ASN Directory | `TSV (ASN, Name, Country)` | ~123K | [RIPE NCC](https://ftp.ripe.net/ripe/asnames/asn.txt), [BGP.tools](https://bgp.tools/asns.csv) |

### All-in-One Bundles & Integrity Checksums

| Release Asset | Direct Download | Description |
| :--- | :---: | :--- |
| `ip-threats-datasets-all.tar.gz` | [![Download](https://img.shields.io/badge/Download-TAR.GZ-7c3aed?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/ip-threats-datasets-all.tar.gz) | Compressed tarball containing all 11 datasets + `SHA256SUMS.txt` (ideal for Linux servers) |
| `ip-threats-datasets-all.zip` | [![Download](https://img.shields.io/badge/Download-ZIP-7c3aed?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/ip-threats-datasets-all.zip) | ZIP archive containing all 11 datasets + `SHA256SUMS.txt` |
| `SHA256SUMS.txt` | [![Download](https://img.shields.io/badge/Download-SHA256-475569?style=flat-square)](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/SHA256SUMS.txt) | SHA-256 cryptographic checksums for verifying downloaded `.txt` feeds |

> [!NOTE]
> Entry counts are approximate snapshots and fluctuate dynamically as upstream threat feeds and official provider IP ranges update daily. Exact live counts are automatically published in the [Latest Release Notes](https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest).

<details>
<summary><strong>Preview Dataset Formats (Sample Lines)</strong></summary>

#### Standard CIDR List (`vpn.txt`, `datacenter.txt`, `firehol_*.txt`, `spamhaus_drop.txt`)
```text
1.10.16.0/20
1.19.0.0/16
1.32.128.0/18
```

#### Standard IP List (`tor_exit_nodes.txt`)
```text
2.29.201.23
2.56.119.122
5.2.67.226
```

#### Verified Bots (`verified_bots.txt` — Tab-Separated: `CIDR`, `Bot`, `Category`)
```tsv
192.178.4.0/27	Googlebot	SEARCH_ENGINE
192.178.4.128/27	Googlebot	SEARCH_ENGINE
```

#### Scored Threat Feed (`ipsum.txt` — Tab-Separated: `IP`, `Blacklist Hits`)
```tsv
64.62.197.137	9
66.132.172.209	9
```

#### Threat ASNs (`datacenter_asns.txt` — Tab-Separated: `ASN`, `Organization`)
```tsv
1442	SureHosting Internet Solutions, Inc.
3223	VOXILITY, RO
```

#### Global ASN Directory (`asn_names.txt` — Tab-Separated: `ASN`, `Organization`, `ISO Country`)
```tsv
1	LVLT-1 - Level 3 Parent, LLC, US	US
2	UDEL-DCN - University of Delaware, US	US
```

</details>

---

## Direct Consumption

You do **not** need PHP or a Git clone to use these datasets. Pull any pre-built feed directly from the permanent `releases/latest/download/` endpoint:

### Pull Individual Feeds

```bash
BASE_URL="https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download"

# Download severe malware/C2, Spamhaus DROP & verified bot allowlist
curl -fsSLO "${BASE_URL}/firehol_level1.txt"
curl -fsSLO "${BASE_URL}/spamhaus_drop.txt"
curl -fsSLO "${BASE_URL}/verified_bots.txt"
```

### Pull Compressed Bundle & Verify SHA-256 Integrity

```bash
mkdir -p threat-datasets && cd threat-datasets
curl -fsSL https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download/ip-threats-datasets-all.tar.gz | tar -xz
sha256sum -c SHA256SUMS.txt
```

---

## Repository Structure

```text
IP-Threats-Collections/
├── .github/
│   └── workflows/
│       └── update-feeds.yml     # Automated daily GitHub Releases publisher
├── gets.php                     # 2-phase ETL pipeline orchestrator (CLI & Web)
├── helpers.php                  # FileUtils, FeedDownloader, FeedNormalizer, FeedMerger
├── LICENSE                      # MIT License & upstream data disclaimer
├── .gitignore                   # Excludes generated dataset/, temp/, and archives
└── README.md                    # Project documentation
```

---

## Getting Started

Run the builder yourself if you want custom sync intervals, local overrides, or private mirrors.

### Prerequisites

- **PHP** `8.0+` (`8.2` / `8.3` / `8.4` recommended)
- **Extensions:** `ext-curl`, `ext-mbstring`
- **Memory Limit:** `512M` minimum (`1024M` recommended when processing the full ~51MB `firehol_proxies.txt` dataset)

### 1. Clone the Repository

```bash
git clone https://github.com/aozora-kenzu/IP-Threats-Collections.git
cd IP-Threats-Collections
```

### 2. Run via Terminal (CLI)

Build **all 11 datasets** into `dataset/`:

```bash
php gets.php
```

Or isolate a **specific feed category** using `--feed=<name>`:

```bash
php gets.php --feed=bots       # Verified bots only (Googlebot, Bingbot, OpenAI, Applebot)
php gets.php --feed=dc         # Cloud & datacenter ranges only
php gets.php --feed=vpn        # Commercial VPN CIDRs only
php gets.php --feed=tor        # Tor exit nodes only
php gets.php --feed=proxies    # FireHOL aggregated proxies only (~51MB)
```

<details>
<summary><strong>Complete CLI <code>--feed</code> Filter Reference</strong></summary>

| Target Argument | Accepted Aliases | Output File(s) |
| :--- | :--- | :--- |
| `--feed=vpn` | — | `dataset/vpn.txt` |
| `--feed=dc` | `dch`, `cloud` | `dataset/datacenter.txt` |
| `--feed=bots` | `bot`, `crawler` | `dataset/verified_bots.txt` |
| `--feed=tor` | — | `dataset/tor_exit_nodes.txt` |
| `--feed=ipsum` | — | `dataset/ipsum.txt` |
| `--feed=firehol` | — | `firehol_level1.txt`, `firehol_level2.txt`, `firehol_proxies.txt` |
| `--feed=firehol1` | — | `dataset/firehol_level1.txt` |
| `--feed=firehol2` | — | `dataset/firehol_level2.txt` |
| `--feed=proxies` | — | `dataset/firehol_proxies.txt` |
| `--feed=spamhaus` | `drop` | `dataset/spamhaus_drop.txt` |
| `--feed=asn` | `custom_asn` | `dataset/datacenter_asns.txt` |
| `--feed=asn_names` | `directory`, `names` | `dataset/asn_names.txt` |

</details>

### 3. Run via Web Browser

Start PHP's built-in development server (or serve via Laragon, Apache, or Nginx):

```bash
php -S 127.0.0.1:8000
```

Trigger builds directly from your browser with real-time streamed plain-text logs:

- **Build All Datasets:** `http://127.0.0.1:8000/gets.php`
- **Build Verified Bots:** `http://127.0.0.1:8000/gets.php?feed=bots`
- **Build Cloud & Datacenters:** `http://127.0.0.1:8000/gets.php?feed=dc`

> [!WARNING]
> Do **not** expose `gets.php` publicly on a production web server without authentication or IP restrictions, as anyone could trigger resource-intensive outbound downloads.

---

## Automation

### 1. GitHub Actions (Serverless Release Publisher — Recommended)

This repository includes a pre-configured workflow in [`.github/workflows/update-feeds.yml`](.github/workflows/update-feeds.yml):

- Runs **serverlessly** on `ubuntu-latest` with PHP `8.2` (`memory_limit=1024M`).
- Scheduled automatically **every day at 03:00 UTC**.
- Supports on-demand execution anytime via the **Actions** tab (`workflow_dispatch`).
- Builds all 11 datasets, computes `SHA256SUMS.txt`, creates compressed `.tar.gz` and `.zip` bundles, and publishes everything to the rolling **`latest` GitHub Release** — **without creating bot commits** in your Git history.

> [!IMPORTANT]
> If you fork this repository, ensure workflow write access is enabled so GitHub Actions can publish releases:
>
> **Settings → Actions → General → Workflow permissions → Select "Read and write permissions" → Save**

### 2. Linux Cron Job (Self-Hosted Server)

For self-hosted VPS or dedicated infrastructure, configure `crontab -e`:

```cron
# Full daily synchronization at 03:00 AM
0 3 * * * /usr/bin/php -d memory_limit=1024M /path/to/IP-Threats-Collections/gets.php >> /var/log/threat-feeds.log 2>&1

# High-frequency Tor Exit Node refresh every 2 hours
0 */2 * * * /usr/bin/php /path/to/IP-Threats-Collections/gets.php --feed=tor >> /var/log/tor-sync.log 2>&1
```

---

## Production Integrations

### 1. Nginx IP Blocking (`geo` Module)

Pull directly from GitHub Releases, convert into Nginx `geo` format (`<cidr> 1;`), and reload cleanly:

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE_URL="https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download"
{
  curl -fsSL "${BASE_URL}/firehol_level1.txt"
  curl -fsSL "${BASE_URL}/spamhaus_drop.txt"
} | awk '{print $1 " 1;"}' > /etc/nginx/conf.d/threat_blocklist.geo

nginx -t && systemctl reload nginx
```

```nginx
# /etc/nginx/nginx.conf (inside http {} block)
geo $is_threat {
    default 0;
    include /etc/nginx/conf.d/threat_blocklist.geo;
}

server {
    listen 80;
    server_name example.com;

    if ($is_threat) {
        return 403 "Access Denied by Threat Intelligence Policy";
    }
}
```

### 2. Linux Kernel Filtering (`ipset` + `iptables`)

Block severe threat networks at wire speed with minimal CPU overhead using atomic `ipset` swaps directly from the latest release:

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE_URL="https://github.com/aozora-kenzu/IP-Threats-Collections/releases/latest/download"

# Build a temporary ipset atomically (zero downtime during reload)
ipset create threat_blocklist_tmp hash:net maxelem 262144 -exist
ipset flush threat_blocklist_tmp

{
  curl -fsSL "${BASE_URL}/firehol_level1.txt"
  curl -fsSL "${BASE_URL}/spamhaus_drop.txt"
} | awk '{print "add threat_blocklist_tmp " $1 " -exist"}' | ipset restore

# Swap into production set
ipset create threat_blocklist hash:net maxelem 262144 -exist
ipset swap threat_blocklist_tmp threat_blocklist
ipset destroy threat_blocklist_tmp

# Enforce drop rule in iptables (add once)
iptables -C INPUT -m set --match-set threat_blocklist src -j DROP 2>/dev/null || \
  iptables -I INPUT -m set --match-set threat_blocklist src -j DROP
```

> [!TIP]
> Always evaluate `verified_bots.txt` as an **allowlist before** blocking `datacenter.txt` or `vpn.txt` to avoid accidentally blocking legitimate Google, Bing, Apple, or OpenAI crawlers hosted on cloud ranges.

---

## License & Attribution

### License

The pipeline source code ([`gets.php`](gets.php), [`helpers.php`](helpers.php), and workflow configurations) is open-source and licensed under the **[MIT License](LICENSE)**.

### Disclaimer

> [!CAUTION]
> These datasets are compiled strictly for **cybersecurity research, abuse mitigation, and fraud prevention**. Threat intelligence feeds are dynamic and may occasionally produce false positives. Always test blocking rules in monitor/log-only mode before enforcing hard blocks in production. Neither the maintainers nor upstream providers assume liability for downtime or blocking decisions.

### Upstream Data Providers

All rights to underlying threat intelligence and official IP ranges belong to their respective maintainers:

- **Official Crawlers & AI Bots:** [Google Search Central](https://developers.google.com/search/docs/crawling-indexing/googlebot-ip-ranges) · [Microsoft Bingbot](https://www.bing.com/toolbox/bingbot.json) · [OpenAI Crawlers](https://platform.openai.com/docs/bots) · [Applebot](https://support.apple.com/en-us/HT204683)
- **Cloud & Hosting Providers:** [Amazon Web Services (AWS)](https://docs.aws.amazon.com/general/latest/gr/aws-ip-ranges.html) · [Cloudflare](https://www.cloudflare.com/ips/) · [DigitalOcean](https://www.digitalocean.com/) · [Oracle Cloud (OCI)](https://docs.oracle.com/en-us/iaas/tools/public_ip_ranges.json) · [Jhassine Server IPs](https://github.com/jhassine/server-ip-addresses)
- **Threat Intelligence & Anonymizers:** [FireHOL IP Lists](https://iplists.firehol.org/) · [The Spamhaus Project](https://www.spamhaus.org/) · [The Tor Project](https://check.torproject.org/) · [SecOps Institute](https://github.com/SecOps-Institute/Tor-IP-Addresses) · [IPsum by Stamparm](https://github.com/stamparm/ipsum) · [X4BNet](https://github.com/X4BNet) · [Joseph Rocca](https://github.com/josephrocca/is-vpn)
- **ASN Intelligence & Directories:** [RIPE NCC](https://ftp.ripe.net/ripe/asnames/) · [BGP.tools](https://bgp.tools/) · [Enesutku ASN-List](https://github.com/enesutku/ASN-List) · [Brian Hama Bad ASN List](https://github.com/brianhama/bad-asn-list)

---

<div align="center">

If you find these threat intelligence feeds useful, consider giving the repository a ⭐!

**[⬆ Back to Top](#top)**

</div>