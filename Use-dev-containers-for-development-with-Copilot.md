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
</html>