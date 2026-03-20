<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="GitHub Copilot CLI Dev Container">GitHub Copilot CLI Dev Container</h1>
<h2 data-heading="End-to-end setup">End-to-end setup</h2>
<p>This document shows you how to run GitHub Copilot CLI inside a locked-down dev container for <strong><a href="https://github.com/ihudak/bookstore" class="external-link" target="_blank" rel="noopener nofollow">https://github.com/ihudak/bookstore</a></strong>.</p>
<p>Some AI tasks take hours, so the <strong>goal</strong> is: make long Copilot workflows easier to approve without giving the agent broad access to your workstation or confidential data.</p>
<p>Copilot often asks to read files, modify files, fetch content from the internet, and run commands.<br>
Approving each step manually does not scale for long sessions, but pre-approving everything on your laptop increases the risk of unwanted file changes, accidental data exposure, and unnecessary external calls.</p>
<p>The container setup reduces that risk. You can mount only the project you want Copilot to change, reuse your existing host credentials and configs, and restrict outbound network access to the destinations you approve. You can then review the resulting diffs in your IDE like you normally would.</p>
<p>That narrower blast radius makes broader approvals more practical for long-running tasks. It also lets you run more than one Copilot session at a time, with each container scoped to a different task.</p>
<p>This setup is:</p>
<ul>
<li>CLI-only, with no VS Code requirement</li>
<li>Container-isolated</li>
<li>Network allowlisted</li>
<li>Reuses existing developer credentials and configs from the host</li>
</ul>
<hr>
<h2 data-heading="1. Scope &#x26; Design Principles">1. Scope &#x26; Design Principles</h2>
<ul>
<li>Copilot runs <strong>only inside a disposable container</strong></li>
<li>No secrets baked into images</li>
<li>All credentials mounted from the host</li>
<li>Outbound network access is <strong>deny‑by‑default</strong></li>
<li>Everything is reproducible and auditable</li>
</ul>
<hr>
<h2 data-heading="2. Target Repository">2. Target Repository</h2>
<pre><code>https://github.com/ihudak/bookstore
</code></pre>
<p>Clone it on your workstation and use the directory as the mount point inside the container:</p>
<pre><code>/workspace
</code></pre>
<p>Trust this directory the first time you launch Copilot CLI.</p>
<hr>
<h2 data-heading="3. Tooling Included in the Dev Container">3. Tooling Included in the Dev Container</h2>
<p>The container image installs the following tools:</p>
<h3 data-heading="Core">Core</h3>
<ul>
<li><code>git</code></li>
<li><code>vim</code></li>
<li><code>grep</code></li>
</ul>
<h3 data-heading="GitHub">GitHub</h3>
<ul>
<li>GitHub CLI (<code>gh</code>)</li>
<li>GitHub Copilot CLI</li>
</ul>
<h3 data-heading="Languages &#x26; Runtimes">Languages &#x26; Runtimes</h3>
<ul>
<li><strong>Java 21</strong> (OpenJDK)</li>
<li><strong>Node.js (LTS)</strong> + <code>npm</code></li>
</ul>
<h3 data-heading="Frontend Tooling">Frontend Tooling</h3>
<ul>
<li>Angular CLI (<code>@angular/cli</code>, provides <code>ng</code>)</li>
</ul>
<h3 data-heading="Cloud / Infra">Cloud / Infra</h3>
<ul>
<li><code>kubectl</code></li>
<li><strong>AWS CLI v2</strong> (if the app is deployed on EKS)</li>
<li><strong>Azure CLI</strong> (if the app is deployed on AKS)</li>
</ul>
<p>All tools are installed at <strong>image build time</strong>.</p>
<hr>
<h2 data-heading="4. Network Allow‑List Policy">4. Network Allow‑List Policy</h2>
<p>Outbound traffic from the container is restricted using <code>iptables</code>.</p>
<h3 data-heading="✅ Allowed destinations">✅ Allowed destinations</h3>

Purpose | Domain
-- | --
GitHub UI & API | github.com, api.github.com
GitHub Container Registry | ghcr.io
Copilot concrete endpoints | copilot-proxy.githubusercontent.com, origin-tracker.githubusercontent.com, copilot-telemetry.githubusercontent.com, collector.github.com, default.exp-tas.com
Copilot wildcard endpoints | *.githubcopilot.com, *.individual.githubcopilot.com, *.business.githubcopilot.com, *.enterprise.githubcopilot.com
Maven Central | repo.maven.apache.org
npm registry | registry.npmjs.org
Example documentation | docs.example.com


<h3 data-heading="Run container">Run container</h3>
<p>Build the image as specified in <a class="internal-link" href="#Build the image" data-href="#Build the image">Build the image</a>.</p>
<p>Use <code>restricted</code> mode for normal day-to-day work:</p>
<pre><code class="language-bash">bash ./runme.sh restricted /path/to/repository
</code></pre>
<p>Use <code>discovery</code> mode when you want unrestricted egress plus automatic destination capture:</p>
<pre><code class="language-bash">bash ./runme.sh discovery /path/to/repository
</code></pre>
<p>This example limits the container to four CPUs and 8 GB of memory. Adjust these values if your project needs more or less capacity.</p>
<p><code>runme.sh</code> mounts the repository you pass as the second argument into <code>/workspace</code>, reuses your host credentials, and selects the right container capabilities for each mode.</p>
<p>If your proxy runs on the host, use <code>host.docker.internal</code> as <code>PROXY_HOST</code>.</p>
<h3 data-heading="Verify everything">Verify everything</h3>
<pre><code>java -version
node -v
npm -v
ng version
kubectl version --client
gh auth status
copilot
</code></pre>
<hr>
<h2 data-heading="11. Capture Copilot traffic for allowlist discovery">11. Capture Copilot traffic for allowlist discovery</h2>
<p>Use this workflow when Copilot works with unrestricted egress but fails with your allowlist. The goal is to run one successful discovery session, capture DNS and TLS destinations, and then add the concrete hostnames you actually observed.</p>
<p>The reusable <code>Dockerfile</code> already installs <code>tcpdump</code> and <code>tshark</code>, and <code>runme.sh discovery</code> starts <code>capture-copilot-destinations.sh</code> in the background for you.</p>
<p>Start discovery mode:</p>
<pre><code class="language-bash">bash ./runme.sh discovery /path/to/repository
</code></pre>
<p>Discovery mode stores capture data in <code>/workspace/.copilot-discovery</code>, which means it is written back into the mounted repository on the host.</p>
<p>After you reproduce one successful Copilot request, stop capture and extract the hostname lists inside the container:</p>
<pre><code class="language-bash">capture-copilot-destinations.sh stop /workspace/.copilot-discovery
</code></pre>
<p>Interpret the results like this:</p>
<ul>
<li>DNS queries show what names the container attempted to resolve.</li>
<li>TLS SNI hostnames show the HTTPS hostnames the client presented during TLS handshakes.</li>
<li>Add concrete Copilot or GitHub hostnames that appear in both the successful run and your restricted-run failures.</li>
<li>Keep wildcard Copilot domains in <code>allowlist-proxy-domains.txt</code> as the documented ideal, even if your direct-connect allowlist happens to work for your current session.</li>
<li>The raw capture, DNS list, and SNI list are saved under <code>.copilot-discovery</code> in the mounted repository.</li>
</ul>
<hr>
<h2 data-heading="12. Authentication (Once)">12. Authentication (Once)</h2>
<p>Inside the container:</p>
<pre><code>gh auth login
copilot
</code></pre>
<p>If Copilot prompts you to sign in, run:</p>
<pre><code>/login
</code></pre>
<p>and follow the on-screen steps.</p>
<p>Use your <strong>GitHub or GitHub Enterprise account</strong>.</p>
<p>Tokens persist via mounted directories.</p>
<hr>
<h2 data-heading="13. Trust the Workspace for Copilot CLI">13. Trust the Workspace for Copilot CLI</h2>
<p>Launch Copilot in <code>/workspace</code>:</p>
<pre><code>copilot
</code></pre>
<p>If Copilot asks whether to trust the directory, select:</p>
<pre><code>Trust this directory for future sessions
</code></pre>
<p>This allows Copilot to read and write files under <code>/workspace</code>.</p>
<hr>
<h2 data-heading="14. Optional: Copilot Guardrails">14. Optional: Copilot Guardrails</h2>
<h3 data-heading="&#x60;.copilot-instructions.md&#x60;"><code>.copilot-instructions.md</code></h3>
<pre><code>You are working in Example.com Engineering.

Rules:
- Do not modify licensing or billing logic
- Prefer existing project conventions
- Avoid new dependencies unless requested
- Explain changes before applying them
</code></pre>
<p>Usage:</p>
<pre><code>copilot "$(cat .copilot-instructions.md)
Refactor the Java code for clarity"
</code></pre>
<hr>
<h2 data-heading="15. Security Summary">15. Security Summary</h2>
<ul>
<li>Container boundary limits blast radius</li>
<li>Network access is explicitly allow‑listed</li>
<li>Secrets never baked into images</li>
<li>All changes are visible via git</li>
<li>Container can be destroyed at any time</li>
</ul>
<p>This setup is suitable for <strong>enterprise security review</strong>.</p>
<hr>
<h2 data-heading="16. Lifecycle">16. Lifecycle</h2>
<ul>
<li>Rebuild image when tooling changes</li>
<li>Rotate credentials on host</li>
<li>Reuse across projects</li>
<li>No state loss except what you persist intentionally</li>
</ul><!--EndFragment-->
</body>
</html># GitHub Copilot CLI Dev Container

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

```
/workspace
```

Trust this directory the first time you launch Copilot CLI.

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

| Purpose                    | Domain                                                                                                                                                                  |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GitHub UI & API            | `github.com`, `api.github.com`                                                                                                                                          |
| GitHub Container Registry  | `ghcr.io`                                                                                                                                                               |
| Copilot concrete endpoints | `copilot-proxy.githubusercontent.com`, `origin-tracker.githubusercontent.com`, `copilot-telemetry.githubusercontent.com`, `collector.github.com`, `default.exp-tas.com` |
| Copilot wildcard endpoints | `*.githubcopilot.com`, `*.individual.githubcopilot.com`, `*.business.githubcopilot.com`, `*.enterprise.githubcopilot.com`                                               |
| Maven Central              | `repo.maven.apache.org`                                                                                                                                                 |
| npm registry               | `registry.npmjs.org`                                                                                                                                                    |
| Example documentation      | `docs.example.com`                                                                                                                                                      |

If you use MCP servers, also allowlist the systems those MCP servers call. For example, if you use an MCP server for an observability platform, add the concrete environment URLs that server connects to.

### ❌ Everything else

- Blocked by default
- No access to unapproved regions or sites

Important:

- Plain `iptables` rules are not enough for Copilot by themselves, because GitHub requires wildcard FQDNs and the backing IPs can change over time.
- The working pattern is:
  - use runtime DNS refresh into separate IPv4 and IPv6 `ipset` sets for concrete hostnames
  - allow or block IPv6 deliberately; do not ignore it
  - send Copilot wildcard traffic through an HTTP proxy or another FQDN-aware firewall

This applies to:

- Copilot CLI
- build tools
- package managers
- scripts run by Copilot

---

## 5. Docker Image

### `Dockerfile`

```
FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive

# Base utilities and capture tools
RUN apt update && apt install -y \
  ca-certificates curl gnupg lsb-release \
  git vim grep mc \
  wget iputils-ping \
  iptables ipset dnsutils \
  openssh-client \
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
COPY allowlist-domains.txt /tmp/
COPY allowlist-cidrs.txt /tmp/
COPY allowlist-proxy-domains.txt /tmp/
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /usr/local/bin/refresh-ipset-allowlist.sh \
  /usr/local/bin/capture-copilot-destinations.sh \
  /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
WORKDIR /workspace
```

---

## 6. Network Enforcement

The original one-time `dig +short A` approach is too weak for Copilot. It misses three important details:

1. A hostname can return many IPv4 addresses, not just one.
2. The addresses can change after the image is built.
3. GitHub Copilot requires wildcard FQDNs such as `*.githubcopilot.com`, which plain `iptables` cannot express safely.

The fix is to split network control into two layers:

- `ipset` + `iptables` for concrete hostnames and CIDRs
- an HTTP proxy or other FQDN-aware firewall for Copilot wildcard domains

Also block IPv6 unless you explicitly maintain a separate IPv6 allowlist. Otherwise the application can bypass your IPv4-only rules by connecting over IPv6.

### GitHub Copilot allowlist to preserve

These entries come from the current GitHub firewall guidance and should stay in your upstream proxy or FQDN-aware firewall policy:

```
github.com
api.github.com
copilot-proxy.githubusercontent.com
origin-tracker.githubusercontent.com
copilot-telemetry.githubusercontent.com
collector.github.com
default.exp-tas.com
*.githubcopilot.com
*.individual.githubcopilot.com
*.business.githubcopilot.com
*.enterprise.githubcopilot.com
```

Optional when you use GitHub Enterprise Cloud tenant routing or Copilot reports:

```
*.SUBDOMAIN.ghe.com
SUBDOMAIN.ghe.com
copilot-reports-*.b01.azurefd.net
```

Practical direct-connect note:

- GitHub's public guidance still treats the Copilot domains above as wildcard requirements.
- On a developer-controlled machine without access to a corporate proxy or firewall, the best you can do is collect concrete FQDNs that resolve today and refresh them often.
- The concrete hosts in `allowlist-domains.txt` below are a pragmatic direct-connect set, not a completeness guarantee.

#### `allowlist-domains.txt` (concrete domains resolved into `ipset`)
```
# GitHub UI and API
github.com
api.github.com
uploads.github.com

# GitHub and Copilot concrete endpoints observed in direct-connect setups
copilot-proxy.githubusercontent.com
origin-tracker.githubusercontent.com
copilot-telemetry.githubusercontent.com
collector.github.com
default.exp-tas.com
api.githubcopilot.com
api.individual.githubcopilot.com
api.business.githubcopilot.com
api.enterprise.githubcopilot.com
githubcopilot.com

# GitHub content
raw.githubusercontent.com
objects.githubusercontent.com
codeload.github.com
lfs.github.com
github-cloud.githubusercontent.com
github-cloud.s3.amazonaws.com
api.mcp.github.com
scanning-api.github.com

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

# Runtime and docs
repo.maven.apache.org
docs.example.com
packages.example.com
git.example.com

# MCP targets
# Add the concrete endpoints for every MCP server you configure.
# Example: the concrete environment URLs used by your MCP server.
# your-managed-environment.example.com
```

#### `allowlist-cidrs.txt` (explicit IPv4 and IPv6 addresses or CIDRs)
```
# Loopback
127.0.0.1/32
::1/128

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

#### `allowlist-proxy-domains.txt` (must be enforced by a proxy or FQDN-aware firewall, not plain `iptables`)
```
*.githubcopilot.com
*.individual.githubcopilot.com
*.business.githubcopilot.com
*.enterprise.githubcopilot.com
```

#### `refresh-ipset-allowlist.sh`
```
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

Notes:

- `getent ahostsv4` and `getent ahostsv6` return all current A and AAAA answers instead of only one record.
- The script warns and continues if a concrete hostname does not resolve at refresh time.
- Run this script at container startup and refresh it periodically so GitHub/CDN IP rotation does not break Copilot mid-session.
- `allowlist-proxy-domains.txt` is documentation for the upstream proxy or FQDN firewall. Do not try to feed wildcard entries into plain `iptables`.
- IPv6 is worth handling in 2026 because many networks and CDN edges already return AAAA answers, but adding IPv6 support still does not solve the wildcard-domain problem.
- Dual-stack filtering only helps if your Docker daemon and network are configured to provide IPv6 connectivity to the container.

### Recommended runtime behavior

- Use `iptables` for localhost, DNS, and the `allowed_ipv4` set of currently resolved IPv4 targets.
- Use `ip6tables` for localhost, DNS, and the `allowed_ipv6` set of currently resolved IPv6 targets.
- If you have a corporate proxy, set `HTTP_PROXY` and `HTTPS_PROXY` for the container and allow only the proxy IP in `allowlist-cidrs.txt`.
- If you do not have a proxy, expect the direct-connect setup to remain less stable because wildcard Copilot domains still cannot be represented exactly with `iptables`.
- If you want unrestricted Internet access, do not try to express it through `allowlist-cidrs.txt`. Switch the firewall policy itself to `ACCEPT`.

---

## 7. Entrypoint

### `entrypoint.sh`

```
#!/usr/bin/env bash
set -euo pipefail

mode="${DEV_CONTAINER_MODE:-restricted}"
domains_file="${ALLOWLIST_DOMAINS_FILE:-/tmp/allowlist-domains.txt}"
cidrs_file="${ALLOWLIST_CIDRS_FILE:-/tmp/allowlist-cidrs.txt}"
ipv4_set_name="${ALLOWLIST_IPV4_SET:-allowed_ipv4}"
ipv6_set_name="${ALLOWLIST_IPV6_SET:-allowed_ipv6}"
capture_dir="${DISCOVERY_CAPTURE_DIR:-/workspace/.copilot-discovery}"
capture_enabled="${DISCOVERY_CAPTURE_ENABLED:-1}"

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

  ip6tables -F OUTPUT
  ip6tables -P OUTPUT DROP
  ip6tables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
  ip6tables -A OUTPUT -o lo -j ACCEPT
  ip6tables -A OUTPUT -p udp --dport 53 -j ACCEPT
  ip6tables -A OUTPUT -p tcp --dport 53 -j ACCEPT
  ip6tables -A OUTPUT -m set --match-set "$ipv6_set_name" dst -j ACCEPT

  (
    while sleep 300; do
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

  ip6tables -F OUTPUT
  ip6tables -P OUTPUT ACCEPT

  if [[ "$capture_enabled" == "1" ]]; then
    /usr/local/bin/capture-copilot-destinations.sh start "$capture_dir"
    printf 'Discovery capture started in %s\n' "$capture_dir"
    printf 'Use capture-copilot-destinations.sh stop %s before exiting to extract DNS and TLS hostname lists.\n' "$capture_dir"
  fi
}

case "$mode" in
  restricted)
    apply_restricted_firewall
    ;;
  discovery)
    apply_discovery_firewall
    ;;
  *)
    printf 'Unsupported DEV_CONTAINER_MODE: %s\n' "$mode" >&2
    exit 1
    ;;
esac

exec bash
```

If you use an HTTP proxy for Copilot, export it when you start the container:

```
-e HTTP_PROXY=http://PROXY_HOST:PROXY_PORT \
-e HTTPS_PROXY=http://PROXY_HOST:PROXY_PORT \
-e NO_PROXY=localhost,127.0.0.1
```

If your proxy uses a custom root certificate, mount it and point Node.js to it:

```
-v "$HOME/.certs/corporate-root.pem:/usr/local/share/ca-certificates/corporate-root.pem:ro" \
-e NODE_EXTRA_CA_CERTS=/usr/local/share/ca-certificates/corporate-root.pem
```

---

## 8. Run helper

Keep these reusable files together in one asset folder.

Use `runme.sh` as the main entry point for building the image and starting the container in either mode.

### `runme.sh`

```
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
  restricted  Run the container with the firewall enabled
  discovery   Run the container with unrestricted egress and background capture
EOF
}

command="${1:-restricted}"
script_dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
image_name="${IMAGE_NAME:-bookstore-copilot}"

build_image() {
  local build_image_name="${1:-$image_name}"
  docker build -t "$build_image_name" "$script_dir"
}

run_container() {
  local mode="$1"
  local workspace_dir="${2:-$PWD}"
  local capture_dir_name="${DISCOVERY_CAPTURE_DIR_NAME:-.copilot-discovery}"
  local capture_enabled="0"
  local capabilities=(--cap-add=NET_ADMIN)

  if [[ "$mode" == "discovery" ]]; then
    capabilities+=(--cap-add=NET_RAW)
    capture_enabled="1"
    mkdir -p "$workspace_dir/$capture_dir_name"
  fi

  docker run -it --rm \
    "${capabilities[@]}" \
    --add-host=host.docker.internal:host-gateway \
    --cpus="4.0" \
    --memory="8g" \
    -e DEV_CONTAINER_MODE="$mode" \
    -e DISCOVERY_CAPTURE_ENABLED="$capture_enabled" \
    -e DISCOVERY_CAPTURE_DIR="/workspace/$capture_dir_name" \
    -v "$workspace_dir:/workspace" \
    -v "$HOME/.ssh:/root/.ssh:ro" \
    -v "$HOME/.config/gh:/root/.config/gh" \
    -v "$HOME/.copilot:/root/.copilot" \
    -v "$HOME/.aws:/root/.aws" \
    -v "$HOME/.azure:/root/.azure" \
    -v "$HOME/.kube:/root/.kube" \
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

## 9. [Build the image](https://github.com/ihudak/bookstore/wiki/Use-dev-containers-for-development-with-Copilot/_edit#Build%20the%20image)

The reusable folder contains:

- `Dockerfile`
- `entrypoint.sh`
- `refresh-ipset-allowlist.sh`
- `capture-copilot-destinations.sh`
- `allowlist-domains.txt`
- `allowlist-cidrs.txt`
- `allowlist-proxy-domains.txt`
- `runme.sh`

To build the image, change into that folder and run:

```bash
bash ./runme.sh build
```

This command creates the `bookstore-copilot` image used later in the run step. If you prefer, you can still run `docker build -t bookstore-copilot .` directly from the asset folder.

---

## 10. Mounting Host Credentials & Configs

All secrets and configs live **outside** the container.

### Host → Container mounts

| Host path      | Purpose                             |
| -------------- | ----------------------------------- |
| `~/.ssh`       | Git SSH access                      |
| `~/.config/gh` | GitHub CLI auth                     |
| `~/.copilot`   | Copilot CLI config and MCP settings |
| `~/.aws`       | AWS CLI credentials                 |
| `~/.azure`     | Azure CLI tokens                    |
| `~/.kube`      | `kubectl` config                    |

### Run container
Build the image as specified in [[#Build the image]].

Use `restricted` mode for normal day-to-day work:

```bash
bash ./runme.sh restricted /path/to/repository
```

Use `discovery` mode when you want unrestricted egress plus automatic destination capture:

```bash
bash ./runme.sh discovery /path/to/repository
```

This example limits the container to four CPUs and 8 GB of memory. Adjust these values if your project needs more or less capacity.

`runme.sh` mounts the repository you pass as the second argument into `/workspace`, reuses your host credentials, and selects the right container capabilities for each mode.

If your proxy runs on the host, use `host.docker.internal` as `PROXY_HOST`.

### Verify everything
```
java -version
node -v
npm -v
ng version
kubectl version --client
gh auth status
copilot
```

---

## 11. Capture Copilot traffic for allowlist discovery

Use this workflow when Copilot works with unrestricted egress but fails with your allowlist. The goal is to run one successful discovery session, capture DNS and TLS destinations, and then add the concrete hostnames you actually observed.

The reusable `Dockerfile` already installs `tcpdump` and `tshark`, and `runme.sh discovery` starts `capture-copilot-destinations.sh` in the background for you.

Start discovery mode:

```bash
bash ./runme.sh discovery /path/to/repository
```

Discovery mode stores capture data in `/workspace/.copilot-discovery`, which means it is written back into the mounted repository on the host.

After you reproduce one successful Copilot request, stop capture and extract the hostname lists inside the container:

```bash
capture-copilot-destinations.sh stop /workspace/.copilot-discovery
```

Interpret the results like this:

- DNS queries show what names the container attempted to resolve.
- TLS SNI hostnames show the HTTPS hostnames the client presented during TLS handshakes.
- Add concrete Copilot or GitHub hostnames that appear in both the successful run and your restricted-run failures.
- Keep wildcard Copilot domains in `allowlist-proxy-domains.txt` as the documented ideal, even if your direct-connect allowlist happens to work for your current session.
- The raw capture, DNS list, and SNI list are saved under `.copilot-discovery` in the mounted repository.

---

## 12. Authentication (Once)

Inside the container:

```
gh auth login
copilot
```

If Copilot prompts you to sign in, run:

```
/login
```

and follow the on-screen steps.

Use your **GitHub or GitHub Enterprise account**.

Tokens persist via mounted directories.

---

## 13. Trust the Workspace for Copilot CLI
Launch Copilot in `/workspace`:

```
copilot
```

If Copilot asks whether to trust the directory, select:

```
Trust this directory for future sessions
```

This allows Copilot to read and write files under `/workspace`.

---

## 14. Optional: Copilot Guardrails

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
```
copilot "$(cat .copilot-instructions.md)
Refactor the Java code for clarity"
```


---

## 15. Security Summary

- Container boundary limits blast radius
- Network access is explicitly allow‑listed
- Secrets never baked into images
- All changes are visible via git
- Container can be destroyed at any time

This setup is suitable for **enterprise security review**.

---

## 16. Lifecycle

- Rebuild image when tooling changes
- Rotate credentials on host
- Reuse across projects
- No state loss except what you persist intentionally