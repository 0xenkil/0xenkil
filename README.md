# Enuka Nimsara

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=2600&pause=1200&color=3FB950&vCenter=true&width=680&height=36&lines=0xenkil++%2F%2F++Offensive+Security+%26+AI;Founder+%40+Zeylon+Digital;Exploring+how+systems+work+under+the+hood;Building+autonomous+agents+%26+security+tooling;Automating+everything+worth+repeating)](https://github.com/0xenkil)

[![Views](https://komarev.com/ghpvc/?username=0xenkil&style=flat-square&color=238636&labelColor=0d1117&label=views)](https://github.com/0xenkil)
[![Zeylon Digital](https://img.shields.io/badge/founder-zeylon_digital-161b22?style=flat-square&labelColor=0d1117)](https://zeylondigital.dev)
[![GitHub](https://img.shields.io/badge/github-0xenkil-161b22?style=flat-square&labelColor=0d1117&logo=github&logoColor=c9d1d9)](https://github.com/0xenkil)
[![Timezone](https://img.shields.io/badge/tz-UTC%2B5%3A30-161b22?style=flat-square&labelColor=0d1117)](https://github.com/0xenkil)

---

### `// about`

Driven by curiosity and figuring out how systems actually behave under the hood. Most of my time goes into **offensive security automation**, **autonomous AI agents**, **native &amp; serverless systems**, and **building tools** that turn complex manual work into clean, reliable pipelines.

```yaml
handle:     0xenkil
venture:    Zeylon Digital — Founder (zeylondigital.dev)
interests:  [offensive-security, autonomous-agents, native-systems, full-stack, cloud-infra]
languages:  [python, typescript, javascript, c, c++, c#, java, php, sql, bash, powershell]
approach:   break it to understand it, verify the output, automate the rest
```

---

### `// work`

**[Zeylon Digital](https://zeylondigital.dev)** &nbsp;·&nbsp; `Founder`  
Architecting custom web platforms, interactive digital experiences, and automated business systems — built on Next.js, React 19, Three.js, headless CMS workflows, and serverless edge infrastructure.

---

### `// repositories`

| Repository | Architecture &amp; Scope | Core Stack |
| :--- | :--- | :--- |
| **[GhostWire-V2](https://github.com/0xenkil/GhostWire-V2)** | Autonomous AI red-team &amp; penetration testing engine with multi-agent orchestration, self-learning WAF evasion, dynamic CVE mapping, and attack-graph reasoning. | `Python` `Multi-Agent` `Security CLIs` |
| **[overseer](https://github.com/0xenkil/overseer)** | 24/7 autonomous AI sysadmin agent that manages self-hosted Linux servers from Telegram — executes ops tasks, monitors systemd daemons, and alerts on failure. | `Python` `Linux` `Systemd` `Telegram` |
| **[GhostRecon](https://github.com/0xenkil/GhostRecon)** | AI-assisted web &amp; attack-surface reconnaissance sibling of GhostWire with scope/SSRF guards, citation-enforced findings, and drift diffing. | `Python` `OSINT` `Recon` |

---

### `// systems_&_engineering`

<details open>
<summary><b>01 &nbsp;|&nbsp; Offensive Security, Recon &amp; Attack-Surface Engines</b> &nbsp;—&nbsp; <code>Python · Attack Graphs · Recon &amp; Exploit CLIs</code></summary>
<br/>

Designing multi-agent security frameworks that coordinate real offensive tools under strict scope, SSRF, and citation guardrails.

- **Scanning &amp; Surface Recon:** Automated runners and streaming parsers for `nmap`, `masscan`, `subfinder`, `httpx`, `katana`, `ffuf`, `gobuster`, `amass`, `gau`, `waybackurls`, `arjun`, `hakrawler`, `dirsearch`, `nikto`, `wpscan`, `whatweb`, and `wafw00f`
- **Exploitation &amp; Evasion:** Orchestration across `nuclei`, `sqlmap`, `dalfox`, `metasploit (msfconsole)`, `hydra`, `john`, `enum4linux`, and `smbclient`, paired with adaptive WAF evasion, TLS fingerprint spoofing (`curl-impersonate`), and `Tor` / `Proxychains4` routing
- **OSINT &amp; Web Auditing:** `Shodan`, `VirusTotal`, `theHarvester`, `crt.sh` CT logs, JS bundle &amp; `.js.map` source-map secret/bucket inspection, subdomain-takeover detection, CORS/CSP/HSTS directive checks, and TLS auditing (`sslscan`, `sslyze`, `testssl`)
- **Verification &amp; Quality:** Citation-enforced reporting, JSONL trace logging, and static/test hardening (`pytest`, `ruff`, `mypy`, `bandit`, `flake8`)

</details>

<details>
<summary><b>02 &nbsp;|&nbsp; Infrastructure Agents, LLM Gateways &amp; Local ML</b> &nbsp;—&nbsp; <code>Python · Node.js · MCP · ONNX · Multi-LLM</code></summary>
<br/>

Building always-on agents, low-latency routing layers, and local inference pipelines connected to real servers and APIs.

- **LLM Orchestration &amp; Providers:** Multi-provider routing and deterministic fallback chains across **Google Gemini**, **Anthropic Claude**, **OpenAI / Codex**, **Groq (LPU)**, **AWS Bedrock**, and local **Ollama** models, plus **Model Context Protocol (`MCP`)** servers
- **Local ML &amp; Data Workflows:** **ONNX Runtime** local audio/voice alignment inference, plus **Anaconda**, **Jupyter**, and **NumPy** data analysis workflows
- **Autonomous Ops:** 24/7 `systemd` service watchdogs, `Paramiko` SSH remote execution, automated fault triage, and quota-guarded API ingestion pipelines

</details>

<details>
<summary><b>03 &nbsp;|&nbsp; Native Windows Systems, Browser Automation &amp; Media</b> &nbsp;—&nbsp; <code>C/C++ · Win32 · C#/.NET · Playwright · MV3 CDP</code></summary>
<br/>

Engineering native desktop software, browser-protocol relays, headless automation, and programmatic rendering engines.

- **Native Windows &amp; .NET:** **C / C++ Win32** desktop engineering (Direct3D / **HLSL shaders**, WinRT, real-time PCM16 audio processing, hardware motherboard binding, cryptographically signed OTA `.update` packages with auto-rollback) alongside **C# / .NET** Visual Studio desktop applications
- **Browser Automation &amp; Extensions:** **Chrome Extensions (Manifest V3)** attaching via **Chrome DevTools Protocol (`debugger` CDP)** relays, plus headless automation and scraping with **Playwright**, **Puppeteer**, **Cheerio**, and **BeautifulSoup4**
- **Programmatic Video:** Local multi-agent video composition and deterministic MP4 rendering with `React`, `TypeScript`, and `Remotion`

</details>

<details>
<summary><b>04 &nbsp;|&nbsp; Full-Stack Web, Serverless Edge &amp; Databases</b> &nbsp;—&nbsp; <code>Next.js · React 19 · FastAPI · Cloudflare D1 · Postgres</code></summary>
<br/>

Developing server-rendered web platforms, edge APIs, and relational/serverless data architectures.

- **Frontend &amp; Interactive UI:** **Next.js**, **React 19**, **TypeScript**, **Tailwind CSS**, **Vite** (SSR prerendering), **Three.js**, **Framer Motion**, **Lenis**, **Monaco Editor**, **React Flow**, **Recharts**, **Zod**, and **ESBuild / Oxlint / ESLint**
- **Backend &amp; Real-Time:** **Node.js**, **Express**, **FastAPI**, **Flask**, **Socket.IO** / **WebSockets (`ws`)**, **Firebase Cloud Functions &amp; Admin SDK**, and **Cloudflare Pages**
- **Databases &amp; CMS:** **Cloudflare D1** (serverless edge SQL), **PostgreSQL**, **Supabase**, **Prisma ORM**, **MySQL**, **SQLite**, **Microsoft SQL Server**, **Redis**, and **Sanity CMS**

</details>

<details>
<summary><b>05 &nbsp;|&nbsp; Digital Forensics, Cryptography &amp; Network Engineering</b> &nbsp;—&nbsp; <code>Autopsy · Wireshark · OpenSSL · OCI · Nginx</code></summary>
<br/>

Low-level disk/packet forensics, cryptographic tooling, self-hosted cloud infrastructure, and custom proxy stacks.

- **Forensics &amp; Cryptography:** Disk-image investigations with **Autopsy** and raw `.dd` images, packet inspection with **Wireshark** / `Npcap`, and **OpenSSL** RSA/AES/hashing workflows
- **Cloud, Servers &amp; Virtualization:** **AWS** &amp; **Oracle Cloud (OCI)** VPS deployments, **Nginx** &amp; **Caddy** reverse proxies, and multi-VM VirtualBox security labs (`Kali`, `Metasploitable2`, `Ubuntu`, `Windows Server`)
- **Networking &amp; OS Internals:** Custom `sing-box` and `Hysteria2` proxy routing, plus PowerShell Windows kernel/network optimization (FakeDNS, DoH, IPv6 routing, NIC power states)

</details>

---

### `// stack`

<div align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,c,cpp,cs,dotnet,java,php,bash,powershell&theme=dark&perline=11" alt="Languages and Runtimes" />
  <br/>
  <img src="https://skillicons.dev/icons?i=nextjs,react,tailwind,vite,threejs,electron,nodejs,express,fastapi,flask,prisma&theme=dark&perline=11" alt="Frontend, Desktop and Backend Frameworks" />
  <br/>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,sqlite,redis,supabase,firebase,cloudflare,aws,nginx,linux,kali&theme=dark&perline=11" alt="Databases, Cloud, Servers and OS" />
</div>

<br/>

<div align="center">
  <img src="https://img.shields.io/badge/edge-cloudflare_pages_%26_d1-161b22?style=flat-square&labelColor=0d1117" alt="Cloudflare Pages & D1" />
  <img src="https://img.shields.io/badge/cloud-oracle_oci-161b22?style=flat-square&labelColor=0d1117" alt="Oracle OCI" />
  <img src="https://img.shields.io/badge/cms-sanity-161b22?style=flat-square&labelColor=0d1117&logo=sanity&logoColor=f03e2f" alt="Sanity" />
  <img src="https://img.shields.io/badge/native-win32_%C2%B7_hlsl_%C2%B7_onnx-161b22?style=flat-square&labelColor=0d1117" alt="Win32, HLSL & ONNX" />
  <img src="https://img.shields.io/badge/browser-playwright_%C2%B7_puppeteer_%C2%B7_mv3_cdp-161b22?style=flat-square&labelColor=0d1117" alt="Playwright, Puppeteer & MV3 CDP" />
  <img src="https://img.shields.io/badge/media-remotion-161b22?style=flat-square&labelColor=0d1117" alt="Remotion" />
  <br/>
  <img src="https://img.shields.io/badge/llms-gemini_%C2%B7_claude_%C2%B7_groq_%C2%B7_bedrock_%C2%B7_ollama_%C2%B7_mcp-161b22?style=flat-square&labelColor=0d1117" alt="LLM Providers & MCP" />
  <img src="https://img.shields.io/badge/offensive-nmap_%C2%B7_nuclei_%C2%B7_metasploit_%C2%B7_ffuf_%C2%B7_subfinder_%C2%B7_httpx_%C2%B7_sqlmap-161b22?style=flat-square&labelColor=0d1117" alt="Offensive Security Arsenal" />
  <br/>
  <img src="https://img.shields.io/badge/osint_%26_forensics-shodan_%C2%B7_autopsy_%C2%B7_wireshark_%C2%B7_openssl-161b22?style=flat-square&labelColor=0d1117" alt="OSINT, Forensics & Crypto" />
  <img src="https://img.shields.io/badge/network-sing--box_%C2%B7_hysteria2_%C2%B7_tor_%C2%B7_caddy-161b22?style=flat-square&labelColor=0d1117" alt="Networking & Proxies" />
  <img src="https://img.shields.io/badge/quality-pytest_%C2%B7_ruff_%C2%B7_mypy_%C2%B7_bandit-161b22?style=flat-square&labelColor=0d1117" alt="Testing & Static Analysis" />
</div>

---

### `// activity`

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=0xenkil&theme=github_dark" width="100%" alt="0xenkil Profile Summary" />
</div>

<br/>

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=0xenkil&background=0D1117&border=2E343B&stroke=2E343B&ring=3FB950&fire=3FB950&currStreakNum=F0F6FC&sideNums=F0F6FC&currStreakLabel=3FB950&sideLabels=8B949E&dates=6E7681&border_radius=6" height="165" alt="0xenkil Streak" />
  &nbsp;
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=0xenkil&theme=github_dark" height="165" alt="0xenkil Stats" />
</div>
