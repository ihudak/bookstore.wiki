# GitHub Copilot CLI Dev Container

## End-to-end setup

This document shows you how to run GitHub Copilot CLI inside a locked-down dev container for **[https://github.com/ihudak/bookstore](https://github.com/ihudak/bookstore)**.

Some AI tasks take hours, so the **goal** is: make long Copilot workflows easier to approve without giving the agent broad access to your workstation or confidential data.

Copilot often asks to read files, modify files, fetch content from the internet, and run commands.
Approving each step manually does not scale for long sessions, but pre-approving everything on your laptop increases the risk of unwanted file changes, accidental data exposure, and unnecessary external calls.

The container setup reduces that risk. You can mount only the project you want Copilot to change, reuse your existing host credentials and configs, and restrict outbound network access to the destinations you approve. You can then review the resulting diffs in your IDE like you normally would.

That narrower blast radius makes broader approvals more practical for long-running tasks. It also lets you run more than one Copilot session at a time, with each container scoped to a different task.

This setup is:

- CLI-only, with no VS Code requirement
- Container-isolated
- Network allowlisted
- Reuses existing developer credentials and configs from the host

---

## 1. Scope & Design Principles

- Copilot runs **only inside a disposable container**
- No secrets baked into images
- All credentials mounted from the host
- Outbound network access is **deny‑by‑default**
- Everything is reproducible and auditable

---

## 2. Target Repository

```
https://github.com/ihudak/bookstore
```

Clone it on your workstation and use the directory as the mount point inside the container:

```bash
/workspace
```

Trust this directory the first time you launch Copilot CLI.

If Git reports `fatal: detected dubious ownership in repository at '/workspace'`, mark the mounted repository as safe inside the container:

```bash
git config --global --add safe.directory /workspace
```

Because the container is disposable, you may need to run that command again in a fresh container unless you also persist the container user's Git config.

---

## 3. Tooling Included in the Dev Container

The container image installs the following tools:

### Core

- `git`
- `vim`
- `grep`

### GitHub

- GitHub CLI (`gh`)
- GitHub Copilot CLI

### Languages & Runtimes

- **Java 21** (OpenJDK)
- **Node.js (LTS)** + `npm`

### Frontend Tooling

- Angular CLI (`@angular/cli`, provides `ng`)

### Cloud / Infra

- `kubectl`
- **AWS CLI v2** (if the app is deployed on EKS)
- **Azure CLI** (if the app is deployed on AKS)

All tools are installed at **image build time**.

---

## 4. Network Allow‑List Policy

Outbound traffic from the container is restricted using `iptables`.

### ✅ Allowed destinations

| Purpose                    | Domain                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GitHub UI & API            | `github.com`, `api.github.com`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| GitHub Container Registry  | `ghcr.io`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Copilot concrete endpoints | `copilot-proxy.githubusercontent.com`, `origin-tracker.githubusercontent.com`, `copilot-telemetry.githubusercontent.com`,  `collector.github.com`, `default.exp-tas.com`, `api.business.githubcopilot.com`, `telemetry.business.githubcopilot.com`, `uploads.github.com`, `user-images.githubusercontent.com`, `api.individual.githubcopilot.com`, `api.business.githubcopilot.com`, `api.enterprise.githubcopilot.com`, `api.githubcopilot.com`, `origin-tracker.business.githubcopilot.com`, `origin-tracker.enterprise.githubcopilot.com`, `origin-tracker.individual.githubcopilot.com`, `proxy.business.githubcopilot.com` |
| Copilot wildcard endpoints | `*.githubcopilot.com`, `*.individual.githubcopilot.com`, `*.business.githubcopilot.com`, `*.enterprise.githubcopilot.com`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Maven Central              | `repo.maven.apache.org`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| npm registry               | `registry.npmjs.org`, `npmjs.org`, `npmjs.com`, `registry.npmjs.com`, `skimdb.npmjs.com`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Example documentation      | `docs.example.com`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

If you use MCP servers, also allowlist the systems those MCP servers call. For example, if you use an MCP server for an observability platform, add the concrete environment URLs that server connects to.

### ❌ Everything else

- Blocked by default
- No access to unapproved regions or sites

Important:

- Plain `iptables` rules alone cannot pre-resolve wildcard FQDNs, and the backing IPs can change over time.
- The working pattern is:
  - use runtime DNS refresh into separate IPv4 and IPv6 `ipset` sets for concrete hostnames
  - allow or block IPv6 deliberately; do not ignore it
  - use the self-healing daemon to reactively auto-allow IPs that match wildcard patterns in `allowlist-proxy-domains.txt`
  - optionally, send Copilot wildcard traffic through an HTTP proxy or another FQDN-aware firewall for proactive enforcement

This applies to:

- Copilot CLI
- build tools
- package managers
- scripts run by Copilot

---

## 5. Docker Image

### `Dockerfile`

```Dockerfile
FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive

# Sandbox user: created at container startup by the entrypoint using
# the SANDBOX_UID/SANDBOX_GID env vars that runme.sh passes automatically
# (defaults to the host user's id -u / id -g).
# No user is baked into the image so that the same image works for every
# team member without rebuilding.

# Base utilities and capture tools
RUN apt update && apt install -y \
  ca-certificates curl gnupg lsb-release \
  git vim grep mc \
  wget iputils-ping \
  iptables ipset dnsutils \
  openssh-client \
  libcap2-bin \
  openjdk-21-jdk \
  unzip \
  tcpdump \
  tshark && \
  rm -rf /var/lib/apt/lists/*

# Node.js + npm (LTS)
RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash - && \
  apt update && apt install -y nodejs && \
  rm -rf /var/lib/apt/lists/*

# kubectl
RUN curl -fsSL https://dl.k8s.io/release/stable.txt | \
  xargs -I{} curl -LO https://dl.k8s.io/release/{}/bin/linux/amd64/kubectl && \
  install kubectl /usr/local/bin/kubectl && rm kubectl

# AWS CLI v2
RUN curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip && \
  unzip awscliv2.zip && ./aws/install && rm -rf aws awscliv2.zip

# Azure CLI
RUN curl -sL https://aka.ms/InstallAzureCLIDeb | bash

# GitHub CLI
RUN curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | \
  dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg && \
  chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg && \
  echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] \
  https://cli.github.com/packages stable main" \
  > /etc/apt/sources.list.d/github-cli.list && \
  apt update && apt install -y gh && \
  rm -rf /var/lib/apt/lists/*

# Copilot CLI + Angular CLI
RUN npm install -g @github/copilot @angular/cli

COPY refresh-ipset-allowlist.sh /usr/local/bin/
COPY capture-copilot-destinations.sh /usr/local/bin/
COPY capture-blocked-traffic.sh /usr/local/bin/
COPY allowlist-domains.txt /tmp/
COPY allowlist-cidrs.txt /tmp/
COPY allowlist-proxy-domains.txt /tmp/
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /usr/local/bin/refresh-ipset-allowlist.sh \
  /usr/local/bin/capture-copilot-destinations.sh \
  /usr/local/bin/capture-blocked-traffic.sh \
  /entrypoint.sh

# The sandbox user is NOT created here.
# The entrypoint creates it at startup using SANDBOX_UID/SANDBOX_GID env vars.

ENTRYPOINT ["/entrypoint.sh"]
WORKDIR /workspace
```

---

## 6. Network Enforcement

The original one-time `dig +short A` approach is too weak for Copilot. It misses three important details:

1. A hostname can return many IPv4 addresses, not just one.
2. The addresses can change after the image is built.
3. GitHub Copilot requires wildcard FQDNs such as `*.githubcopilot.com`, which plain `iptables` cannot pre-resolve into IP addresses.

The fix is to split network control into three layers:

- `ipset` + `iptables` for concrete hostnames and CIDRs
- the self-healing daemon for reactive wildcard domain matching (auto-allows IPs when their resolved domain matches a pattern in `allowlist-proxy-domains.txt`)
- optionally, an HTTP proxy or other FQDN-aware firewall for proactive wildcard enforcement

Also block IPv6 unless you explicitly maintain a separate IPv6 allowlist. Otherwise the application can bypass your IPv4-only rules by connecting over IPv6.

### GitHub Copilot allowlist to preserve

These entries come from the current GitHub firewall guidance. If you use an upstream proxy or FQDN-aware firewall, keep them in that policy as well:

```text
github.com
api.github.com
copilot-proxy.githubusercontent.com
origin-tracker.githubusercontent.com
copilot-telemetry.githubusercontent.com
api.business.githubcopilot.com
telemetry.business.githubcopilot.com
collector.github.com
default.exp-tas.com
*.githubcopilot.com
*.individual.githubcopilot.com
*.business.githubcopilot.com
*.enterprise.githubcopilot.com
```

Optional when you use GitHub Enterprise Cloud tenant routing or Copilot reports:

```text
*.SUBDOMAIN.ghe.com
SUBDOMAIN.ghe.com
copilot-reports-*.b01.azurefd.net
```

Practical direct-connect note:

- GitHub's public guidance still treats the Copilot domains above as wildcard requirements.
- Without a corporate proxy, the self-healing daemon provides reactive coverage: it auto-allows IPs whose resolved domains match these wildcard patterns. The first packet to a previously-unseen IP is dropped, but TCP retransmit succeeds within seconds.
- The concrete hosts in `allowlist-domains.txt` below cover the known endpoints proactively; the wildcard patterns in `allowlist-proxy-domains.txt` catch the rest via self-healing.

#### `allowlist-domains.txt` (concrete domains resolved into `ipset`)
```text
# GitHub UI and API
github.com
api.github.com
uploads.github.com

# GitHub and Copilot concrete endpoints observed in direct-connect setups
copilot-proxy.githubusercontent.com
origin-tracker.githubusercontent.com
copilot-telemetry.githubusercontent.com
api.business.githubcopilot.com
telemetry.business.githubcopilot.com
collector.github.com
default.exp-tas.com
api.githubcopilot.com
api.individual.githubcopilot.com
api.business.githubcopilot.com
api.enterprise.githubcopilot.com
origin-tracker.business.githubcopilot.com
origin-tracker.enterprise.githubcopilot.com
origin-tracker.individual.githubcopilot.com
proxy.business.githubcopilot.com
githubcopilot.com
# individual.githubcopilot.com
# business.githubcopilot.com
# enterprise.githubcopilot.com

# GitHub Models / multi-model support (required by newer Copilot CLI versions)
models.inference.ai.azure.com

# GitHub content
raw.githubusercontent.com
objects.githubusercontent.com
codeload.github.com
lfs.github.com
github-cloud.githubusercontent.com
github-cloud.s3.amazonaws.com
api.mcp.github.com
scanning-api.github.com
user-images.githubusercontent.com
release-assets.githubusercontent.com

# Dockerfile build hosts
archive.ubuntu.com
security.ubuntu.com
ppa.launchpad.net
keyserver.ubuntu.com
deb.nodesource.com
dl.k8s.io
awscli.amazonaws.com
aka.ms
packages.microsoft.com
cli.github.com
registry.npmjs.org
npmjs.org
npmjs.com
registry.npmjs.com
skimdb.npmjs.com

# Runtime and docs
repo.maven.apache.org
plugins.gradle.org
plugins-artifacts.gradle.org
services.gradle.org

# MCP targets
# Add the concrete endpoints for every MCP server you configure.
# Example: the concrete environment URLs used by your MCP server.
# your-managed-environment.example.com
```

#### `allowlist-cidrs.txt` (explicit IPv4 and IPv6 addresses or CIDRs)
```text
# Loopback
127.0.0.1/32
::1/128

# GitHub / Copilot / API published ranges (from https://api.github.com/meta).
# These cover github.com, api.github.com, and Copilot backend IPs.
# Refresh periodically — GitHub updates these ranges over time.
# IPv4
192.30.252.0/22
185.199.108.0/22
140.82.112.0/20
143.55.64.0/20
# IPv6
2a0a:a440::/29
2606:50c0::/32
# Copilot-specific /32s
20.85.130.105/32
4.237.22.41/32
4.228.31.153/32
4.249.131.160/32
20.199.39.224/32
52.175.140.176/32
52.140.63.241/32
4.225.11.192/32
20.250.119.64/32
138.91.182.224/32
13.107.5.93/32
# API-specific /32s (not already covered by the ranges above)
20.201.28.148/32
20.205.243.168/32
20.87.245.6/32
4.237.22.34/32
4.228.31.149/32
20.207.73.85/32
20.27.177.116/32
20.200.245.245/32
20.175.192.149/32
20.233.83.146/32
20.29.134.17/32
20.199.39.228/32
20.217.135.0/32
4.225.11.201/32
4.208.26.200/32
20.26.156.210/32
# Web-specific /32s (not already covered above)
20.201.28.151/32
20.205.243.166/32
20.87.245.0/32
4.237.22.38/32
4.228.31.150/32
20.207.73.82/32
20.27.177.113/32
20.200.245.247/32
20.175.192.147/32
20.233.83.145/32
20.29.134.23/32
20.199.39.232/32
20.217.135.5/32
4.225.11.194/32
4.208.26.197/32
20.26.156.215/32

# This file cannot be used to "enable the whole Internet". For unrestricted egress,
# disable the filtering policy in `entrypoint.sh` instead of adding a catch-all CIDR here.
#
# Add only explicit proxy IPs or narrow CIDRs here when you route Copilot traffic through a proxy.
# Examples:
# 10.20.30.40/32
# 2001:db8:1234::/48
# Do not use broad catch-all entries such as 0.0.0.0/0 in this file.
# Do not use broad catch-all entries such as ::/0 in this file.
```

#### `allowlist-proxy-domains.txt` (wildcard patterns — enforced by self-healing daemon and optionally by an upstream proxy)
```test
*.githubcopilot.com
*.individual.githubcopilot.com
*.business.githubcopilot.com
*.enterprise.githubcopilot.com
```

#### `refresh-ipset-allowlist.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail

domains_file="${1:-/tmp/allowlist-domains.txt}"
cidrs_file="${2:-/tmp/allowlist-cidrs.txt}"
ipv4_set_name="${3:-allowed_ipv4}"
ipv6_set_name="${4:-allowed_ipv6}"

if [[ ! -f "$domains_file" ]]; then
  printf 'Domains file not found: %s\n' "$domains_file" >&2
  exit 1
fi

if [[ ! -f "$cidrs_file" ]]; then
  printf 'CIDR file not found: %s\n' "$cidrs_file" >&2
  exit 1
fi

trim() {
  local value="$1"
  value="${value#"${value%%[![:space:]]*}"}"
  value="${value%"${value##*[![:space:]]}"}"
  printf '%s' "$value"
}

is_ipv4() {
  [[ "$1" =~ ^([0-9]{1,3}\.){3}[0-9]{1,3}$ ]]
}

is_ipv4_cidr() {
  [[ "$1" =~ ^([0-9]{1,3}\.){3}[0-9]{1,3}/([0-9]|[12][0-9]|3[0-2])$ ]]
}

is_ipv6_or_cidr() {
  [[ "$1" == *:* ]]
}

require_command() {
  local command_name="$1"
  if ! command -v "$command_name" >/dev/null 2>&1; then
    printf 'Required command not found: %s\n' "$command_name" >&2
    exit 1
  fi
}

require_command ipset
require_command getent

ipset create "$ipv4_set_name" hash:net family inet -exist
ipset create "$ipv6_set_name" hash:net family inet6 -exist
ipset flush "$ipv4_set_name"
ipset flush "$ipv6_set_name"

while IFS= read -r raw_line || [[ -n "$raw_line" ]]; do
  line="$(trim "$raw_line")"
  if [[ -z "$line" || "${line:0:1}" == "#" ]]; then
    continue
  fi

  if is_ipv4 "$line" || is_ipv4_cidr "$line"; then
    ipset add "$ipv4_set_name" "$line" -exist
    continue
  fi

  if is_ipv6_or_cidr "$line"; then
    ipset add "$ipv6_set_name" "$line" -exist
    continue
  fi

  mapfile -t resolved_ipv4 < <(getent ahostsv4 "$line" | awk '{print $1}' | sort -u)
  mapfile -t resolved_ipv6 < <(getent ahostsv6 "$line" | awk '{print $1}' | sort -u)

  if [[ ${#resolved_ipv4[@]} -eq 0 && ${#resolved_ipv6[@]} -eq 0 ]]; then
    printf 'Warning: no IPv4 or IPv6 addresses resolved for %s; continuing\n' "$line" >&2
    continue
  fi

  for ip in "${resolved_ipv4[@]}"; do
    ipset add "$ipv4_set_name" "$ip" -exist
  done

  for ip in "${resolved_ipv6[@]}"; do
    ipset add "$ipv6_set_name" "$ip" -exist
  done
done < "$domains_file"

while IFS= read -r raw_line || [[ -n "$raw_line" ]]; do
  line="$(trim "$raw_line")"
  if [[ -z "$line" || "${line:0:1}" == "#" ]]; then
    continue
  fi

  if is_ipv4 "$line" || is_ipv4_cidr "$line"; then
    ipset add "$ipv4_set_name" "$line" -exist
    continue
  fi

  if is_ipv6_or_cidr "$line"; then
    ipset add "$ipv6_set_name" "$line" -exist
    continue
  fi

  printf 'Invalid IP address or CIDR in %s: %s\n' "$cidrs_file" "$line" >&2
  exit 1
done < "$cidrs_file"
```

#### `capture-copilot-destinations.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail

command="${1:-start}"
capture_dir="${2:-/workspace/.copilot-discovery}"
pcap_file="$capture_dir/copilot-traffic.pcap"
dns_out="$capture_dir/copilot-dns.txt"
sni_out="$capture_dir/copilot-sni.txt"
pid_file="$capture_dir/tcpdump.pid"
log_file="$capture_dir/tcpdump.log"

require_command() {
  local command_name="$1"
  if ! command -v "$command_name" >/dev/null 2>&1; then
    printf 'Required command not found: %s\n' "$command_name" >&2
    exit 1
  fi
}

ensure_capture_dir() {
  if [[ -e "$capture_dir" && ! -d "$capture_dir" ]]; then
    printf 'Capture path exists but is not a directory: %s\n' "$capture_dir" >&2
    exit 1
  fi
  mkdir -p "$capture_dir"
}

tcpdump_running() {
  [[ -f "$pid_file" ]] && kill -0 "$(cat "$pid_file")" >/dev/null 2>&1
}

extract_capture() {
  ensure_capture_dir
  require_command tshark

  if [[ ! -f "$pcap_file" ]]; then
    printf 'No capture file found at %s\n' "$pcap_file" >&2
    exit 1
  fi

  tshark -r "$pcap_file" -Y "dns.qry.name" -T fields -e dns.qry.name 2>/dev/null | sort -u > "$dns_out" || true
  tshark -r "$pcap_file" -Y "tls.handshake.extensions_server_name" -T fields -e tls.handshake.extensions_server_name 2>/dev/null | sort -u > "$sni_out" || true

  printf 'DNS queries saved to %s\n' "$dns_out"
  printf 'TLS SNI hostnames saved to %s\n' "$sni_out"
}

start_capture() {
  ensure_capture_dir
  require_command tcpdump

  if tcpdump_running; then
    printf 'Capture already running with PID %s\n' "$(cat "$pid_file")"
    exit 0
  fi

  : > "$log_file"
  nohup tcpdump -i any -n -s 0 -U -w "$pcap_file" 'port 53 or port 443' </dev/null >>"$log_file" 2>&1 &
  local tcpdump_pid=$!
  disown "$tcpdump_pid" 2>/dev/null || true
  echo "$tcpdump_pid" > "$pid_file"

  printf 'Capture started with PID %s\n' "$tcpdump_pid"
  printf 'Writing pcap to %s\n' "$pcap_file"
  printf 'Capture log: %s\n' "$log_file"
}

stop_capture() {
  if ! [[ -f "$pid_file" ]]; then
    printf 'No capture PID file found at %s\n' "$pid_file" >&2
    exit 1
  fi

  local tcpdump_pid
  tcpdump_pid="$(cat "$pid_file")"

  if kill -0 "$tcpdump_pid" >/dev/null 2>&1; then
    kill "$tcpdump_pid"
    wait "$tcpdump_pid" 2>/dev/null || true
  fi

  rm -f "$pid_file"
  extract_capture
}

status_capture() {
  if tcpdump_running; then
    printf 'Capture is running with PID %s\n' "$(cat "$pid_file")"
  else
    printf 'Capture is not running\n'
  fi

  if [[ -f "$pcap_file" ]]; then
    printf 'Capture file: %s\n' "$pcap_file"
  fi
}

case "$command" in
  start)
    start_capture
    ;;
  stop)
    stop_capture
    ;;
  extract)
    extract_capture
    ;;
  status)
    status_capture
    ;;
  *)
    printf 'Usage: %s {start|stop|extract|status} [capture-dir]\n' "$0" >&2
    exit 1
    ;;
esac
```

Notes:

- `getent ahostsv4` and `getent ahostsv6` return all current A and AAAA answers instead of only one record.
- The script warns and continues if a concrete hostname does not resolve at refresh time.
- Run this script at container startup and refresh it periodically so GitHub/CDN IP rotation does not break Copilot mid-session.
- `allowlist-proxy-domains.txt` contains wildcard patterns (e.g. `*.githubcopilot.com`) used by the self-healing daemon to reactively auto-allow blocked IPs whose resolved domain matches a pattern. If you also have an upstream proxy or FQDN firewall, keep these patterns there too for proactive enforcement.
- IPv6 is worth handling in 2026 because many networks and CDN edges already return AAAA answers.
- Dual-stack filtering only helps if your Docker daemon and network are configured to provide IPv6 connectivity to the container.

### Recommended runtime behavior

- Use `iptables` for localhost, DNS, and the `allowed_ipv4` set of currently resolved IPv4 targets.
- Use `ip6tables` for localhost, DNS, and the `allowed_ipv6` set of currently resolved IPv6 targets.
- If you have a corporate proxy, set `HTTP_PROXY` and `HTTPS_PROXY` for the container and allow only the proxy IP in `allowlist-cidrs.txt`.
- If you do not have a proxy, the self-healing daemon handles wildcard Copilot domains reactively: the first packet to a new IP is dropped, but the daemon auto-allows it within seconds if the resolved domain matches a wildcard pattern in `allowlist-proxy-domains.txt`. A proxy is still the most robust option but is no longer strictly required.
- If you want unrestricted Internet access, do not try to express it through `allowlist-cidrs.txt`. Switch the firewall policy itself to `ACCEPT`.

---

## 7. Capture Copilot traffic for allowlist discovery

Use this workflow when Copilot works with unrestricted egress but fails with your allowlist. The goal is to run one successful discovery session, capture DNS and TLS destinations, and then add the concrete hostnames you actually observed.

The reusable `Dockerfile` already installs `tcpdump` and `tshark`, and `runme.sh discovery` starts `capture-copilot-destinations.sh` in the background for you.

Start discovery mode:

```bash
bash ./runme.sh discovery /path/to/repository
```

Discovery mode stores capture data in `/workspace/.copilot-discovery`, which means it is written back into the mounted repository on the host.

After you reproduce one successful Copilot request, exit the container (Ctrl+D). The pcap file persists on the host because it is written to the bind-mounted workspace. Then extract the hostname lists:

```bash
docker run --rm --entrypoint capture-copilot-destinations.sh \
  -v "<your-workspace-dir>:/workspace" "${IMAGE_NAME:-copilot-sandbox}" extract /workspace/.copilot-discovery
```

Interpret the results like this:

- DNS queries show what names the container attempted to resolve.
- TLS SNI hostnames show the HTTPS hostnames the client presented during TLS handshakes.
- Add concrete Copilot or GitHub hostnames that appear in both the successful run and your restricted-run failures.
- Keep wildcard Copilot domains in `allowlist-proxy-domains.txt` — the self-healing daemon uses them to auto-allow matching IPs, and they also serve as the reference for any upstream proxy or FQDN-aware firewall.
- The raw capture, DNS list, and SNI list are saved under `.copilot-discovery` in the mounted repository.

---

## 8. Reviewing blocked traffic in restricted mode

#### `capture-blocked-traffic.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail

# Background daemon: captures outbound traffic that is blocked in restricted mode.
# Must be started as a root process before exec capsh so it retains CAP_NET_RAW.
# Reads blocked packets via tshark on the NFLOG netlink group that entrypoint.sh
# configures (default group 100).
#
# Usage: capture-blocked-traffic.sh [capture_dir]
#
# Writes to <capture_dir>:
#   blocked.log          timestamped log of every blocked destination
#   blocked-domains.txt  deduplicated domains  → copy-paste into allowlist-domains.txt
#   blocked-ips.txt      deduplicated IPs      → copy-paste into allowlist-cidrs.txt
#
# Internal state (dns-map, caches) is stored under a root-only directory
# (/run/copilot-blocked-internal by default) so the sandbox user cannot
# tamper with the self-healing lookup tables.

capture_dir="${1:-/workspace/.copilot-blocked}"
nflog_group="${NFLOG_GROUP:-100}"
domains_file="${ALLOWLIST_DOMAINS_FILE:-/tmp/allowlist-domains.txt}"
proxy_domains_file="${ALLOWLIST_PROXY_DOMAINS_FILE:-/tmp/allowlist-proxy-domains.txt}"
ipv4_set_name="${ALLOWLIST_IPV4_SET:-allowed_ipv4}"
ipv6_set_name="${ALLOWLIST_IPV6_SET:-allowed_ipv6}"
self_healing="${SELF_HEALING_ENABLED:-1}"

# Internal state directory — root-only, not on the bind-mounted workspace.
internal_dir="/run/copilot-blocked-internal"
mkdir -p "$internal_dir"
chmod 700 "$internal_dir"

dns_map="$internal_dir/dns-map.txt"
blocked_log="$capture_dir/blocked.log"
blocked_domains="$capture_dir/blocked-domains.txt"
blocked_ips="$capture_dir/blocked-ips.txt"

mkdir -p "$capture_dir"
: > "$dns_map"

# Build a flat list of allowlisted domains (comments and blanks stripped) for
# fast grep lookups in the self-healing path.
allowed_domains_cache="$internal_dir/allowed-domains-cache"
if [[ -f "$domains_file" ]]; then
  grep -v '^\s*#' "$domains_file" | grep -v '^\s*$' | sed 's/^[[:space:]]*//;s/[[:space:]]*$//' \
    > "$allowed_domains_cache"
else
  : > "$allowed_domains_cache"
fi

# Build a list of wildcard domain patterns from the proxy-domains file.
# Each line like "*.example.com" becomes a suffix match so that
# "anything.example.com" or "deep.sub.example.com" is auto-allowed.
wildcard_patterns_cache="$internal_dir/wildcard-patterns-cache"
if [[ -f "$proxy_domains_file" ]]; then
  grep -v '^\s*#' "$proxy_domains_file" | grep -v '^\s*$' | sed 's/^[[:space:]]*//;s/[[:space:]]*$//' \
    > "$wildcard_patterns_cache"
else
  : > "$wildcard_patterns_cache"
fi

init_output_files() {
  if [[ ! -f "$blocked_domains" ]]; then
    cat > "$blocked_domains" <<'HEADER'
# Blocked domains — copy-paste these lines into allowlist-domains.txt
# Generated automatically while the container runs in restricted mode.
# Each domain below was attempted but rejected by the outbound firewall.

HEADER
  fi
  if [[ ! -f "$blocked_ips" ]]; then
    cat > "$blocked_ips" <<'HEADER'
# Blocked IPs with no known domain — copy-paste into allowlist-cidrs.txt
# If you can identify the owning service, prefer adding the domain to allowlist-domains.txt instead.
# Generated automatically while the container runs in restricted mode.

HEADER
  fi
  if [[ ! -f "$blocked_log" ]]; then
    printf '%-25s  %-10s  %-42s  %s\n' "TIMESTAMP" "PROTO:PORT" "IP" "DOMAIN" >> "$blocked_log"
    printf '%s\n' "$(printf '─%.0s' {1..100})" >> "$blocked_log"
  fi
}

lookup_domain() {
  grep -m1 "^${1} " "$dns_map" 2>/dev/null | awk '{print $2}' || true
}

is_allowlisted_domain() {
  local domain="$1"
  [[ -z "$domain" ]] && return 1
  grep -qxF "$domain" "$allowed_domains_cache" 2>/dev/null
}

matches_wildcard_domain() {
  local domain="$1"
  [[ -z "$domain" ]] && return 1
  while IFS= read -r pattern; do
    # pattern is e.g. "*.example.com" — strip the "*" prefix to get ".example.com"
    local suffix="${pattern#\*}"
    # match if domain ends with the suffix (e.g. "foo.bar.example.com" ends with ".example.com")
    [[ "$domain" == *"$suffix" ]] && return 0
  done < "$wildcard_patterns_cache"
  return 1
}

auto_allow_ip() {
  local ip="$1"
  if [[ "$ip" == *:* ]]; then
    ipset add "$ipv6_set_name" "$ip" -exist 2>/dev/null
  else
    ipset add "$ipv4_set_name" "$ip" -exist 2>/dev/null
  fi
}

log_blocked() {
  local timestamp="$1" proto="$2" dst_ip="$3" dst_port="$4"
  local domain
  domain="$(lookup_domain "$dst_ip")"

  # Self-healing: if the blocked IP maps to an allowlisted domain (exact or
  # wildcard), add it to the ipset immediately so subsequent packets go through
  # without waiting for the next scheduled refresh.
  if [[ "$self_healing" == "1" ]] && { is_allowlisted_domain "$domain" || matches_wildcard_domain "$domain"; }; then
    auto_allow_ip "$dst_ip"
    printf '%-25s  %-10s  %-42s  %s (auto-allowed)\n' \
      "$timestamp" "$proto:$dst_port" "$dst_ip" "$domain" >> "$blocked_log"
    return
  fi

  printf '%-25s  %-10s  %-42s  %s\n' \
    "$timestamp" "$proto:$dst_port" "$dst_ip" "${domain:-(no domain)}" >> "$blocked_log"
  if [[ -n "$domain" ]]; then
    grep -qxF "$domain" "$blocked_domains" 2>/dev/null || printf '%s\n' "$domain" >> "$blocked_domains"
  else
    grep -qxF "$dst_ip" "$blocked_ips" 2>/dev/null || printf '%s\n' "$dst_ip" >> "$blocked_ips"
  fi
}

start_dns_map_builder() {
  # Captures DNS responses and builds a live IP → FQDN map.
  (
    tshark -i any -n -l \
      -f "port 53" \
      -Y "dns.flags.response == 1 and (dns.a or dns.aaaa)" \
      -T fields -e dns.resp.name -e dns.a -e dns.aaaa \
      2>"$capture_dir/tshark-dns-errors.log" | \
    while IFS=$'\t' read -r raw_name a_list aaaa_list; do
      # dns.resp.name can return comma-separated duplicates; take the first.
      local name="${raw_name%%,*}"
      [[ -z "$name" ]] && continue
      for ip in ${a_list//,/ }; do
        [[ -z "$ip" ]] && continue
        grep -qxF "$ip $name" "$dns_map" 2>/dev/null || printf '%s %s\n' "$ip" "$name" >> "$dns_map"
      done
      for ip in ${aaaa_list//,/ }; do
        [[ -z "$ip" ]] && continue
        grep -qxF "$ip $name" "$dns_map" 2>/dev/null || printf '%s %s\n' "$ip" "$name" >> "$dns_map"
      done
    done
  ) &
}

start_blocked_watcher() {
  # Reads blocked packets from the NFLOG netlink group via tshark.
  # entrypoint.sh adds an NFLOG rule at the END of the OUTPUT chain (after all
  # ACCEPT rules) with --nflog-group 100.  Every packet that reaches it is
  # about to be dropped by the default DROP policy.
  #
  # NFLOG delivers packets to userspace via netlink, which works reliably in
  # all environments including WSL2 with the nf_tables backend.  The older LOG
  # target (dmesg) silently fails in many container/WSL2 setups.
  (
    tshark -i "nflog:$nflog_group" -l -n \
      -T fields -e ip.dst -e tcp.dstport -e udp.dstport \
      2>"$capture_dir/tshark-nflog-errors.log" | \
    while IFS=$'\t' read -r dst tcp_port udp_port; do
      local port="${tcp_port:-$udp_port}"
      [[ -z "$dst" || -z "$port" ]] && continue
      local proto="TCP"
      [[ -n "$udp_port" && -z "$tcp_port" ]] && proto="UDP"
      ts="$(date -u '+%Y-%m-%dT%H:%M:%S')"
      log_blocked "$ts" "$proto" "$dst" "$port"
    done
  ) &
}

init_output_files
start_dns_map_builder
start_blocked_watcher

printf 'Blocked traffic capture started → %s\n' "$capture_dir"
if [[ "$self_healing" == "1" ]]; then
  printf '  self-healing: ON (exact + wildcard domain matching)\n'
else
  printf '  self-healing: OFF (logging only)\n'
fi
printf '  blocked.log         — full timestamped log\n'
printf '  blocked-domains.txt — copy-paste to allowlist-domains.txt\n'
printf '  blocked-ips.txt     — copy-paste to allowlist-cidrs.txt\n'
```

When the container runs in **restricted** mode, a background daemon (`capture-blocked-traffic.sh`) captures every outbound connection that is **dropped by the firewall** and logs it for later review.Use these logs to refine your allowlist without having to manually reproduce failures in discovery mode.

### What it captures

Two tshark pipelines run as root in the background (started before `capsh` drops capabilities in the agent shell):

1. **DNS map builder** — captures all DNS A and AAAA responses and builds an IP→hostname index in `/workspace/.copilot-blocked/dns-map.txt`.
2. **Blocked watcher** — reads packets from the NFLOG netlink group (group 100) that iptables sends just before dropping them, and logs the destination IP, port, and resolved domain.
3. **Self-healing allowlist** — when a blocked IP maps (via the DNS map) to a domain that is already in `allowlist-domains.txt`, or matches a wildcard pattern from `allowlist-proxy-domains.txt` (e.g. `*.githubcopilot.com`), the daemon adds the IP to the active ipset immediately and marks the log entry as `(auto-allowed)`. This handles DNS/CDN IP rotation for allowlisted domains — including previously-unseen subdomains under wildcarded parent domains — without waiting for the next scheduled ipset refresh.

**Self-healing security model.** The self-healing cannot be exploited by a rogue agent running in the sandbox shell to open access to arbitrary destinations. The mechanism only auto-allows an IP when its domain name was observed in a real DNS response (captured by a root-owned tshark process) and that domain matches the user-defined allowlists. The internal lookup tables (DNS map, domain caches) are stored in a root-only directory (`/run/copilot-blocked-internal`, mode 700) that the sandbox user cannot read or write — even on WSL2 bind-mounted filesystems where `/workspace` files appear as world-writable. The sandbox user's `CAP_NET_RAW` is dropped via `capsh`, preventing DNS response spoofing. To disable self-healing entirely, set `SELF_HEALING_ENABLED=0`.

### Output files

All output is written to `/workspace/.copilot-blocked/` which is inside the host-mounted workspace, so the files survive container restarts.

| File               | Contents                                                            |
| ------------------ | ------------------------------------------------------------------- |
| `dns-map.txt`      | `IP → FQDN` mapping, updated in real time                          |
| `blocked.log`      | Timestamped raw log of every blocked connection attempt             |
| `blocked-domains.txt` | Deduplicated FQDNs of blocked destinations (copy-paste ready)   |
| `blocked-ips.txt`  | Deduplicated IPs with no known hostname (copy-paste ready)          |

### Reviewing the output

Read the deduplicated files at any time from inside the container:

```bash
cat /workspace/.copilot-blocked/blocked-domains.txt
cat /workspace/.copilot-blocked/blocked-ips.txt
```

Or from the host (assuming your workspace is mounted at `/path/to/repository`):

```bash
cat /path/to/repository/.copilot-blocked/blocked-domains.txt
cat /path/to/repository/.copilot-blocked/blocked-ips.txt
```

### Updating the allowlist from blocked traffic

`blocked-domains.txt` is formatted so you can select all and paste it directly into `allowlist-domains.txt`. `blocked-ips.txt` is formatted for `allowlist-cidrs.txt` (CIDR notation; `/32` for IPv4, `/128` for IPv6 single addresses).

Steps:

1. Run the container in restricted mode and trigger a Copilot operation that fails.
2. Read `blocked-domains.txt` and `blocked-ips.txt`.
3. Review the entries and add the legitimate ones to `allowlist-domains.txt` and `allowlist-cidrs.txt`.
4. Rebuild the image (`./runme.sh build`) or, for a quicker iteration, restart the container — the ipset refresh runs on startup.

### Disabling blocked traffic capture

If you do not need this feature, set `BLOCKED_CAPTURE_ENABLED=0` when running the container:

```bash
BLOCKED_CAPTURE_ENABLED=0 bash ./runme.sh restricted /path/to/repository
```

Or pass `-e BLOCKED_CAPTURE_ENABLED=0` directly to `docker run`.

---

## 9. Entrypoint

### `entrypoint.sh`

The entrypoint has two jobs in restricted mode: set up the firewall as root, then hand control to a non-root sandbox user (matching your host identity) with `NET_ADMIN` and `NET_RAW` dropped via `capsh`.

Background processes forked **before** the `exec capsh` call are unaffected — they retain their root capabilities. This allows the ipset refresh loop and the blocked-traffic capture daemon to keep running with `NET_ADMIN` and `NET_RAW` while the agent shell has neither.

```bash
#!/usr/bin/env bash
set -euo pipefail

mode="${DEV_CONTAINER_MODE:-restricted}"
domains_file="${ALLOWLIST_DOMAINS_FILE:-/tmp/allowlist-domains.txt}"
cidrs_file="${ALLOWLIST_CIDRS_FILE:-/tmp/allowlist-cidrs.txt}"
ipv4_set_name="${ALLOWLIST_IPV4_SET:-allowed_ipv4}"
ipv6_set_name="${ALLOWLIST_IPV6_SET:-allowed_ipv6}"
capture_dir="${DISCOVERY_CAPTURE_DIR:-/workspace/.copilot-discovery}"
capture_enabled="${DISCOVERY_CAPTURE_ENABLED:-1}"
blocked_capture_dir="${BLOCKED_CAPTURE_DIR:-/workspace/.copilot-blocked}"
blocked_capture_enabled="${BLOCKED_CAPTURE_ENABLED:-1}"
sandbox_user="${SANDBOX_USER:-user}"

# Create the sandbox user at startup with the host user's name, UID, and GID so
# that files in bind-mounted volumes (/workspace, /repos/*) are accessible
# without any chown. useradd -m creates the home directory with correct ownership.
setup_sandbox_user() {
  local uid="${SANDBOX_UID:-1000}"
  local gid="${SANDBOX_GID:-1000}"
  local username="${SANDBOX_USER:-user}"
  local groupname="${SANDBOX_GROUP:-user}"

  # Create group only if the GID is not yet known; fall back to a synthetic name
  # if the requested group name is already taken by a different GID.
  if ! getent group "$gid" &>/dev/null; then
    if getent group "$groupname" &>/dev/null; then
      groupname="sandbox_${gid}"
    fi
    groupadd -g "$gid" "$groupname"
  fi

  # Create or adopt the user for this UID.
  if getent passwd "$uid" &>/dev/null; then
    # UID already exists (e.g. ubuntu:24.04 ships 'ubuntu' at UID 1000).
    # Rename it to the desired username so $HOME paths align with bind-mount targets.
    local current_name
    current_name="$(getent passwd "$uid" | cut -d: -f1)"
    if [[ "$current_name" != "$username" ]]; then
      if getent passwd "$username" &>/dev/null; then
        username="sandbox_${uid}"
      fi
      # Rename without -m: the home dir may already exist as a Docker bind-mount
      # target; usermod -m refuses to move into an existing directory.
      usermod -l "$username" -d "/home/$username" -g "$gid" "$current_name"
    fi
  else
    # UID is new — create the user without a home dir; we set it up below.
    if getent passwd "$username" &>/dev/null; then
      username="sandbox_${uid}"
    fi
    useradd -M -s /bin/bash -u "$uid" -g "$gid" -d "/home/$username" "$username"
  fi

  # Ensure the home directory exists with skel defaults and correct ownership.
  # cp -rn (no-clobber) won't overwrite bind-mounted subdirectories like .ssh.
  # chown uses -xdev to recurse fully without crossing into bind-mounted volumes.
  local home_dir="/home/$username"
  mkdir -p "$home_dir"
  cp -rn /etc/skel/. "$home_dir/" 2>/dev/null || true
  # Recursively chown only the container's own filesystem, skipping bind-mounted
  # volumes (.ssh, .copilot, .config/gh, .local/share/kiro-cli, etc.) by using
  # -xdev to stay on the same filesystem as $home_dir.
  chown "$uid:$gid" "$home_dir"
  find "$home_dir" -xdev -exec chown "$uid:$gid" {} + 2>/dev/null || true

  sandbox_user="$(getent passwd "$uid" | cut -d: -f1)"
}

apply_restricted_firewall() {
  /usr/local/bin/refresh-ipset-allowlist.sh \
    "$domains_file" \
    "$cidrs_file" \
    "$ipv4_set_name" \
    "$ipv6_set_name"

  iptables -F OUTPUT
  iptables -P OUTPUT DROP
  iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
  iptables -A OUTPUT -o lo -j ACCEPT
  iptables -A OUTPUT -p udp --dport 53 -j ACCEPT
  iptables -A OUTPUT -p tcp --dport 53 -j ACCEPT
  iptables -A OUTPUT -m set --match-set "$ipv4_set_name" dst -j ACCEPT
  # Send blocked packets to userspace via NFLOG so capture-blocked-traffic.sh
  # can read them with tshark.  The classic LOG target writes to the kernel ring
  # buffer (dmesg), but many environments — notably WSL2 with the nf_tables
  # backend — silently drop those messages.  NFLOG works everywhere.
  iptables -A OUTPUT -j NFLOG --nflog-prefix "BLOCKED" --nflog-group 100

  # IPv6 firewall — some WSL2 / container kernels lack ip6table_filter; skip gracefully.
  if ip6tables -F OUTPUT 2>/dev/null; then
    ip6tables -P OUTPUT DROP
    ip6tables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
    ip6tables -A OUTPUT -o lo -j ACCEPT
    ip6tables -A OUTPUT -p udp --dport 53 -j ACCEPT
    ip6tables -A OUTPUT -p tcp --dport 53 -j ACCEPT
    ip6tables -A OUTPUT -m set --match-set "$ipv6_set_name" dst -j ACCEPT
    ip6tables -A OUTPUT -j NFLOG --nflog-prefix "BLOCKED" --nflog-group 100
  else
    printf 'Warning: ip6tables not available — IPv6 egress is unrestricted.\n' >&2
  fi

  # Background ipset refresh: runs as root, retains NET_ADMIN after exec capsh below.
  (
    while sleep 60; do
      /usr/local/bin/refresh-ipset-allowlist.sh \
        "$domains_file" \
        "$cidrs_file" \
        "$ipv4_set_name" \
        "$ipv6_set_name"
    done
  ) &
}

apply_discovery_firewall() {
  iptables -F OUTPUT
  iptables -P OUTPUT ACCEPT

  ip6tables -F OUTPUT 2>/dev/null || true
  ip6tables -P OUTPUT ACCEPT 2>/dev/null || true

  if [[ "$capture_enabled" == "1" ]]; then
    /usr/local/bin/capture-copilot-destinations.sh start "$capture_dir"
    local host_workspace="${HOST_WORKSPACE_DIR:-\$(pwd)}"
    printf 'Discovery capture started in %s\n' "$capture_dir"
    printf 'When done, exit the container (Ctrl+D). The pcap file persists on the host.\n'
    printf 'Then extract DNS and TLS hostname lists with:\n'
    printf '  docker run --rm --entrypoint capture-copilot-destinations.sh \\\n'
    printf '    -v "%s:/workspace" %s extract %s\n' "$host_workspace" "${IMAGE_NAME:-copilot-sandbox}" "$capture_dir"
  fi
}

case "$mode" in
  restricted)
    apply_restricted_firewall
    setup_sandbox_user

    # Start the blocked-traffic capture daemon before dropping capabilities.
    # This process is forked here as root and retains CAP_NET_RAW after the exec below.
    if [[ "$blocked_capture_enabled" == "1" ]]; then
      mkdir -p "$blocked_capture_dir"
      /usr/local/bin/capture-blocked-traffic.sh \
        "$blocked_capture_dir" &
    fi

    # Hand control to the sandbox user with dangerous capabilities dropped.
    # Background processes forked above are unaffected by this exec and keep their capabilities.
    exec capsh \
      --drop=cap_net_admin,cap_net_raw \
      --user="$sandbox_user" \
      -- -l
    ;;
  discovery)
    apply_discovery_firewall
    setup_sandbox_user

    # Run the interactive shell as the sandbox user so that files created
    # during discovery (e.g. Copilot sessions in ~/.copilot, ~/.config/gh)
    # are owned by the sandbox UID/GID — not root. This prevents permission
    # errors when the container is later run in restricted mode.
    # NET_RAW is kept (not dropped) so the sandbox user can run tcpdump if needed.
    exec capsh \
      --drop=cap_net_admin \
      --user="$sandbox_user" \
      -- -l
    ;;
  *)
    printf 'Unsupported DEV_CONTAINER_MODE: %s\n' "$mode" >&2
    exit 1
    ;;
esac
```

If you use an HTTP proxy for Copilot, export it when you start the container:

```bash
-e HTTP_PROXY=http://PROXY_HOST:PROXY_PORT \
-e HTTPS_PROXY=http://PROXY_HOST:PROXY_PORT \
-e NO_PROXY=localhost,127.0.0.1
```

If your proxy uses a custom root certificate, mount it and point Node.js to it:

```bash
-v "$HOME/.certs/corporate-root.pem:/usr/local/share/ca-certificates/corporate-root.pem:ro" \
-e NODE_EXTRA_CA_CERTS=/usr/local/share/ca-certificates/corporate-root.pem
```

---

## 10. Run helper

Keep these reusable files together in one asset folder.

Use `runme.sh` as the main entry point for building the image and starting the container in either mode.

### `runme.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
  cat <<'EOF'
Usage:
  ./runme.sh build [image-name]
  ./runme.sh restricted [workspace-dir]
  ./runme.sh discovery [workspace-dir]

Commands:
  build       Build the dev-container image from this asset directory
  restricted  Run the container with the firewall enabled (agent runs as non-root, NET_ADMIN/NET_RAW dropped)
  discovery   Run the container with unrestricted egress and background capture (runs as sandbox user)

Environment variables:
  IMAGE_NAME          Image to use or build (default: copilot-sandbox)
  SSH_SCOPE_DIR       Host SSH subdirectory to mount as ~/.ssh (default: ~/.ssh)
  SANDBOX_UID         UID for the container user (default: host user's id -u)
  SANDBOX_GID         GID for the container user (default: host user's id -g)
  SANDBOX_USER        Username for the container user (default: host username from id -un)
  SANDBOX_GROUP       Group name for the container user (default: host primary group from id -gn)
  EXTRA_MOUNTS        Space-separated list of extra host directories to mount under /repos.
                      Append :ro or :rw to control access per directory (default: rw).
                      Examples:
                        EXTRA_MOUNTS="/path/to/repo"              # read-write (default)
                        EXTRA_MOUNTS="/path/to/repo:ro"           # read-only
                        EXTRA_MOUNTS="/path/to/a:ro /path/to/b"  # a=read-only, b=read-write
  SELF_HEALING_ENABLED  Set to 0 to disable self-healing allowlist (default: 1).
                        When disabled, blocked traffic is logged but IPs are never auto-allowed.
EOF
}

command="${1:-restricted}"
script_dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
image_name="${IMAGE_NAME:-copilot-sandbox}"

build_image() {
  local build_image_name="${1:-$image_name}"
  docker build -t "$build_image_name" "$script_dir"
}


# Resolve symlinks to their real path; falls back to the original if not found.
# Passing resolved paths to Docker avoids cross-distro symlink resolution issues
# in Rancher Desktop / WSL2 rootless mode (e.g. ~/.aws → /mnt/c/Users/...).
resolve_path() { readlink -f "$1" 2>/dev/null || printf '%s' "$1"; }

# Append bind-mount flags to an array only if the resolved source directory exists.
# Warns and skips silently if the directory is missing — avoids Docker creating
# an empty directory at the mount target instead of mounting real content.
add_mount_if_exists() {
  local -n _flags=$1
  local original_src="$2" dst="$3" opts="${4:-rw}"
  local src
  src="$(resolve_path "$original_src")"
  if [[ -d "$src" ]]; then
    _flags+=(-v "$src:$dst:$opts")
  else
    printf 'WARNING: skipping mount — directory not found: %s\n' "$original_src" >&2
  fi
}

run_container() {
  local mode="$1"
  local workspace_dir
  workspace_dir="$(resolve_path "${2:-$PWD}")"
  local capture_dir_name="${DISCOVERY_CAPTURE_DIR_NAME:-.copilot-discovery}"
  local capture_enabled="0"
  local ssh_scope_dir
  ssh_scope_dir="$(resolve_path "${SSH_SCOPE_DIR:-$HOME/.ssh}")"

  if [[ ! -d "$workspace_dir" ]]; then
    printf 'ERROR: workspace directory does not exist: %s\n' "${2:-$PWD}" >&2
    exit 1
  fi

  # NET_ADMIN: required in both modes for iptables setup.
  # NET_RAW: required in both modes — restricted uses it for the background blocked-traffic capture daemon;
  #          discovery uses it for tcpdump. The agent shell has NET_RAW dropped in restricted mode via capsh.
  local capabilities=(--cap-add=NET_ADMIN --cap-add=NET_RAW)

  # In restricted mode, config dirs are mounted into the sandbox user's home.
  # In discovery mode, configs also mount into the sandbox user's home so that
  # files created during discovery (e.g. Copilot sessions) have correct ownership
  # when the container is later run in restricted mode.
  local sandbox_username="${SANDBOX_USER:-$(id -un)}"
  local dev_home="/home/$sandbox_username"
  if [[ "$mode" == "discovery" ]]; then
    capture_enabled="1"
    mkdir -p "$workspace_dir/$capture_dir_name"
  fi

  # Validate and build EXTRA_MOUNTS flags; abort early if any path is missing.
  local extra_mount_flags=()
  if [[ -n "${EXTRA_MOUNTS:-}" ]]; then
    for entry in $EXTRA_MOUNTS; do
      local dir opt real_dir
      dir="${entry%%:*}"
      opt="${entry##*:}"
      [[ "$opt" == "$dir" ]] && opt="rw"
      real_dir="$(resolve_path "$dir")"
      if [[ ! -d "$real_dir" ]]; then
        printf 'ERROR: EXTRA_MOUNTS path does not exist: %s\n' "$dir" >&2
        exit 1
      fi
      extra_mount_flags+=(-v "$real_dir:/repos/$(basename "$dir"):$opt")
    done
  fi

  # Build optional config mount flags; skip and warn for any directory not found.
  local config_mount_flags=()
  add_mount_if_exists config_mount_flags "$ssh_scope_dir"     "$dev_home/.ssh"       ro
  add_mount_if_exists config_mount_flags "$HOME/.config/gh"   "$dev_home/.config/gh"
  add_mount_if_exists config_mount_flags "$HOME/.copilot"     "$dev_home/.copilot"
  add_mount_if_exists config_mount_flags "$HOME/.aws"         "$dev_home/.aws"
  add_mount_if_exists config_mount_flags "$HOME/.azure"       "$dev_home/.azure"
  add_mount_if_exists config_mount_flags "$HOME/.kube"        "$dev_home/.kube"

  docker run -it --rm \
    "${capabilities[@]}" \
    --add-host=host.docker.internal:host-gateway \
    --cpus="4.0" \
    --memory="8g" \
    -e DEV_CONTAINER_MODE="$mode" \
    -e DISCOVERY_CAPTURE_ENABLED="$capture_enabled" \
    -e DISCOVERY_CAPTURE_DIR="/workspace/$capture_dir_name" \
    -e HOST_WORKSPACE_DIR="$workspace_dir" \
    -e IMAGE_NAME="$image_name" \
    -e SANDBOX_UID="${SANDBOX_UID:-$(id -u)}" \
    -e SANDBOX_GID="${SANDBOX_GID:-$(id -g)}" \
    -e SANDBOX_USER="${SANDBOX_USER:-$(id -un)}" \
    -e SANDBOX_GROUP="${SANDBOX_GROUP:-$(id -gn)}" \
    ${SELF_HEALING_ENABLED:+-e SELF_HEALING_ENABLED="$SELF_HEALING_ENABLED"} \
    -v "$workspace_dir:/workspace" \
    "${extra_mount_flags[@]}" \
    "${config_mount_flags[@]}" \
    -w /workspace \
    "$image_name"
}

case "$command" in
  build)
    build_image "${2:-$image_name}"
    ;;
  restricted|discovery)
    run_container "$command" "${2:-$PWD}"
    ;;
  -h|--help|help)
    usage
    ;;
  *)
    usage >&2
    exit 1
    ;;
esac
```

---

## 11. Build the image

The reusable folder contains:

- `Dockerfile`
- `entrypoint.sh`
- `refresh-ipset-allowlist.sh`
- `capture-copilot-destinations.sh`
- `capture-blocked-traffic.sh`
- `allowlist-domains.txt`
- `allowlist-cidrs.txt`
- `allowlist-proxy-domains.txt`
- `runme.sh`

To build the image, change into that folder and run:

```bash
bash ./runme.sh build
```

This command creates the `copilot-sandbox` image used later in the run step. If you prefer, you can still run `docker build -t copilot-sandbox .` directly from the asset folder.

---

## 12. Mounting Host Credentials & Configs

All secrets and configs live **outside** the container.

### Host → Container mounts

| Host path           | Restricted mode container path         | Discovery mode container path | Purpose                                           |
| ------------------- | --------------------------------------- | ----------------------------- | ------------------------------------------------- |
| `~/.ssh` (or `SSH_SCOPE_DIR` subdir) | `/home/$SANDBOX_USER/.ssh` (read-only) | `/root/.ssh` (read-only) | SSH keys and config |
| `~/.config/gh`      | `/home/$SANDBOX_USER/.config/gh`        | `/root/.config/gh`            | GitHub CLI auth                                   |
| `~/.copilot`        | `/home/$SANDBOX_USER/.copilot`          | `/root/.copilot`              | Copilot CLI config and MCP settings               |
| `~/.aws`            | `/home/$SANDBOX_USER/.aws`              | `/root/.aws`                  | AWS CLI credentials                               |
| `~/.azure`          | `/home/$SANDBOX_USER/.azure`            | `/root/.azure`                | Azure CLI tokens                                  |
| `~/.kube`           | `/home/$SANDBOX_USER/.kube`             | `/root/.kube`                 | `kubectl` config                                  |

**Sandbox user identity matching.** `runme.sh` passes your host UID, GID, username, and primary group to the container as `SANDBOX_UID`, `SANDBOX_GID`, `SANDBOX_USER`, and `SANDBOX_GROUP`. The entrypoint creates the sandbox user with those values so the user inside the container has exactly the same numeric identity and name as the user on the host. Files in `/workspace` and `/repos/*` (bind-mounted from the host) already carry the host UID on disk, so the container user can read and write them without any ownership changes. Your IDE on the host continues to see the files as owned by you.

Build the image once, push to a registry, and every team member gets correct file ownership without rebuilding.

To override (e.g. for CI or a different UID):

```bash
SANDBOX_UID=1002 SANDBOX_GID=1002 bash ./runme.sh restricted /path/to/repository
```

### Safer SSH reuse with a scoped subdirectory

By default, `runme.sh` mounts your full `~/.ssh` directory into the container. For tighter isolation, you can instead mount only a project-specific subdirectory that contains:

- a local `config`
- only the keys that this project needs
- optionally `known_hosts`

Set `SSH_SCOPE_DIR` to point to the subdirectory before running:

```bash
SSH_SCOPE_DIR="$HOME/.ssh/myproject" bash ./runme.sh restricted /path/to/repository
```

Example host layout:

```text
~/.ssh/
  myproject/
    config
    known_hosts
    id_rsa_github_myproject_backend_repo
    id_rsa_github_myproject_frontend_repo
    id_rsa_bitbucket_myproject_ci_repo
```

Example host file `~/.ssh/myproject/config`:

```sshconfig
Host github-myproject-backend
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_rsa_github_myproject_backend_repo
  IdentitiesOnly yes

Host github-myproject-frontend
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_rsa_github_myproject_frontend_repo
  IdentitiesOnly yes

Host bitbucket-myproject-ci
  HostName bitbucket.org
  User git
  IdentityFile ~/.ssh/id_rsa_bitbucket_myproject_ci_repo
  IdentitiesOnly yes
```

Inside the container, the mounted host folder becomes `~/.ssh`. In both restricted and discovery modes that is `/home/$SANDBOX_USER/.ssh`. That means:

- host `~/.ssh/myproject/config` becomes container `~/.ssh/config`
- host `~/.ssh/myproject/known_hosts` becomes container `~/.ssh/known_hosts`
- host `~/.ssh/myproject/id_rsa_github_myproject_backend_repo` becomes container `~/.ssh/id_rsa_github_myproject_backend_repo`

So yes, SSH still reads the standard `~/.ssh/config` path inside the container. The trick is that the host subdirectory is mounted directly onto the container's `.ssh` directory.

If the container needs access to more than one repository, update each repository remote to use the local SSH host alias instead of `github.com` or `bitbucket.org`.

Examples:

```bash
git remote set-url origin git@github-myproject-backend:your-org/myproject-backend.git
git remote set-url frontend git@github-myproject-frontend:your-org/myproject-frontend.git
git remote set-url ci git@bitbucket-myproject-ci:your-workspace/myproject-ci.git
```

This keeps the hostnames in Git remotes aligned with the identities declared in the scoped SSH config, so each remote uses only its intended key.

Advantages of this pattern:

- least-privilege repository access inside the container
- no need to copy key material into images or workspaces
- one host-managed SSH scope can be reused by multiple containers for the same project
- easier review, because the mounted directory shows exactly which repos the container can reach
- easier key rotation or revocation for a single repository without touching unrelated access
- lower risk of accidental pushes or data disclosure to the wrong repository

Symlink note:

- Symlinks work only when the symlink target is also inside the mounted subtree.
- If you mount only `~/.ssh/myproject` into `~/.ssh`, then a symlink such as `~/.ssh/myproject/id_rsa_github_myproject_backend_repo -> ../id_rsa` will not resolve correctly inside the container, because it points outside the mounted subtree.
- If you want indirection, keep both the symlink and its target inside `~/.ssh/myproject`.
- Even without symlinks, this pattern still keeps SSH key management centralized under `~/.ssh` on the host instead of spreading copies across containers.

### Run container

Use `restricted` mode for normal day-to-day work:

```bash
bash ./runme.sh restricted /path/to/repository
```

Use `discovery` mode when you want unrestricted egress plus automatic destination capture:

```bash
bash ./runme.sh discovery /path/to/repository
```

To mount additional repositories alongside the primary workspace, set `EXTRA_MOUNTS` to a space-separated list of host paths. Append `:ro` or `:rw` to each entry to control access mode (default is read-write):

```bash
# Multi-repo project: backend is the primary workspace, ui is read-write, ci is read-only
EXTRA_MOUNTS="/path/to/myproject-ui /path/to/myproject-ci:ro" \
  bash ./runme.sh restricted /path/to/myproject-backend

# Two repos: primary workspace plus a read-only reference repo
EXTRA_MOUNTS="/path/to/reference-repo:ro" \
  bash ./runme.sh restricted /path/to/primary-repo
```

Inside the container the layout looks like this:

```text
/workspace          ← primary repo (CWD, where Copilot edits files)
/repos/myproject-ui ← extra repo
/repos/myproject-ci ← extra repo
```

This example limits the container to four CPUs and 8 GB of memory. Adjust these values if your project needs more or less capacity.

`runme.sh` mounts the repository you pass as the second argument into `/workspace`, mounts the host SSH scope directory directly onto the container's `~/.ssh` directory, reuses only the scoped host credentials and configs you mounted, and selects the right container capabilities for each mode. Config dirs are mounted into `/home/$SANDBOX_USER/` in both modes. Extra repositories passed via `EXTRA_MOUNTS` appear at `/repos/<name>` with the specified access mode.

If your proxy runs on the host, use `host.docker.internal` as `PROXY_HOST`.

### Verify everything
```bash
java -version
node -v
npm -v
ng version
kubectl version --client
git status
gh auth status
copilot
```

If `git status` fails with:

```text
fatal: detected dubious ownership in repository at '/workspace'
```

run:

```bash
git config --global --add safe.directory /workspace
```

That tells Git to trust the bind-mounted repository path inside the container.

If you mounted extra repositories with `EXTRA_MOUNTS`, register each one as well:

```bash
git config --global --add safe.directory /repos/myproject-ui
git config --global --add safe.directory /repos/myproject-ci
```

---

## 13. Authentication (Once)

Inside the container:

```bash
gh auth login
copilot
```

If Copilot prompts you to sign in, run:

```bash
/login
```

and follow the on-screen steps.

Use your **GitHub or GitHub Enterprise account**.

Tokens persist via mounted directories.

---

## 14. Trust the Workspace for Copilot CLI
Launch Copilot in `/workspace`:

```bash
copilot
```

If Copilot asks whether to trust the directory, select:

```
Trust this directory for future sessions
```

This allows Copilot to read and write files under `/workspace`.

---

## 15. Optional: Copilot Guardrails

### `.copilot-instructions.md`
```
You are working in Example.com Engineering.

Rules:
- Do not modify licensing or billing logic
- Prefer existing project conventions
- Avoid new dependencies unless requested
- Explain changes before applying them
```

Usage:
```bash
copilot "$(cat .copilot-instructions.md)
Refactor the Java code for clarity"
```


---

## 16. Security Summary

The container uses six layers of defense:

1. **Firewall** — iptables `OUTPUT DROP` with an explicit allowlist; all unlisted destinations are blocked.
2. **Capability drop** — the agent shell runs via `capsh --drop=cap_net_admin,cap_net_raw`, preventing iptables modification or raw socket creation even if the agent attempts it.
3. **Non-root user** — the agent shell runs as the sandbox user (matching your host username and UID/GID), not root. This prevents accidental or intentional system-wide changes and ensures files written to host-mounted volumes have correct ownership.
4. **Self-healing allowlist** — when a blocked IP maps to a domain in `allowlist-domains.txt` or matching a wildcard pattern in `allowlist-proxy-domains.txt`, the daemon adds the IP to the active ipset immediately. This is tamper-proof: the internal lookup tables (DNS map, domain caches) live in a root-only directory (`/run/copilot-blocked-internal`, mode 700) that the sandbox user cannot read, write, or list. DNS responses cannot be spoofed because `CAP_NET_RAW` is dropped. Set `SELF_HEALING_ENABLED=0` to disable self-healing entirely if your security policy requires strictly static allowlists.
5. **Blocked traffic log** — a background root daemon captures dropped connections to `/workspace/.copilot-blocked/` so you can review and refine the allowlist without switching to discovery mode.
6. **Secrets isolation** — credentials and keys live on the host and are mounted read-only; nothing sensitive is baked into the image.

**Admin access.** If you need root inside the container for a one-off operation, use `docker exec` from the host:

```bash
docker exec -it -u root <container-id> bash
```

This does not require a password and keeps the agent shell unprivileged.

This setup is suitable for **enterprise security review**.

---

## 17. Lifecycle

- Rebuild image when tooling changes
- Rotate credentials on host
- Reuse across projects
- No state loss except what you persist intentionally
