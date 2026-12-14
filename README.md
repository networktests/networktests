<p align="center">
  <img src="https://networktests.com/img/monitor/monitor-overview-full.png" alt="NetworkTests Monitor dashboard" width="760">
</p>

<p align="center">
  <a href="https://youtu.be/yucuHKbRgSA"><b>&#9654;&#65039; Watch the full tour</b></a> — Monitor 1.1 in 10 minutes: every page, the built-in tools, reports and Pro.
</p>

# NetworkTests

**Free network diagnostics — find out what's actually wrong with your connection, and prove it.**

Two tools, two kinds of problem:

| Something is wrong **right now** | The problem **comes and goes** |
|---|---|
| **[networktests.com](https://networktests.com)** — instant browser tests: packet loss, latency, jitter, download/upload, MTR & reverse path, DNS leak, TLS interception check, and more. Nothing to install. | **NetworkTests Monitor** — a desktop app for macOS, Windows and Linux that watches your connection every second and tells you in plain English where problems start: your Wi-Fi, your router, your ISP, your computer — or the app you're using. |

---

## NetworkTests Monitor — Download v1.1.1

**Free with optional Pro · No account · Your monitoring history stays on your machine**

| Platform | File | SHA-256 |
|---|---|---|
| macOS 12+ (Universal, signed & notarized) | [NetworkTests-Monitor-1.1.1.pkg](https://github.com/networktests/networktests/releases/download/v1.1.1/NetworkTests-Monitor-1.1.1.pkg) | `075325b4ba9a9c2eaac10a48f9ec99cdba245f9db9243a3c6eaebf218346cc7b` |
| Windows 10/11 x64 (signed MSI) | [NetworkTests-Monitor-setup-1.1.1.msi](https://github.com/networktests/networktests/releases/download/v1.1.1/NetworkTests-Monitor-setup-1.1.1.msi) | `563e4893926e9fc6434584f5e05f824217c29d3820545e4b9340bc3c1380b43e` |
| Linux x86_64 | [networktests-monitor-1.1.1-linux-amd64.tar.gz](https://github.com/networktests/networktests/releases/download/v1.1.1/networktests-monitor-1.1.1-linux-amd64.tar.gz) | `42ecb4c7f9765fca1cf144045a8b4a9e53f13f5bd2f017b06799bbd7c148ae45` |
| Linux arm64 | [networktests-monitor-1.1.1-linux-arm64.tar.gz](https://github.com/networktests/networktests/releases/download/v1.1.1/networktests-monitor-1.1.1-linux-arm64.tar.gz) | `87ff72f4032f59a6c341168c463121c89534a6945d6ff6ac44acc8085160ffd9` |

Linux one-liner (installs dependencies, the app, and a menu entry):

```sh
curl -fsSL https://networktests.com/downloads/install.sh | sh
```

### What Monitor does

- **Per-second probes, three tiers** — your router, your ISP's first hop (auto-discovered), and five independent internet anchors (Google, Cloudflare, Quad9 DNS). Internet loss is packet-weighted across all five, so one server rate-limiting pings can't fake an outage.
- **Plain-English verdicts** — the elimination work (Wi-Fi vs router vs upstream vs machine) is done for you: *"Packets are being lost beyond your router — this is your ISP, not your home network."*
- **Application monitors** — one click for Zoom, Teams, Slack, Microsoft 365, Salesforce, Meet, GitHub, or any host (up to 30; HTTPS, TCP, or ping). HTTPS checks dissected into DNS → TCP → TLS → server wait → transfer, against a baseline learned from your own connection.
- **Aggregated alerts** — one slow app is that app's problem; several slowing together is your network. Only the latter notifies.
- **Hop-by-hop paths** — continuous MTR-style tracing to Google and Cloudflare plus up to three of your own destinations (ICMP/UDP), history from 5 minutes to 7 days.
- **Speed tests that catch bufferbloat** — on-demand and twice daily, measuring latency *under load*; ≥2× inflation + 200 ms flags it, with the SQM fix named.
- **PDF evidence report** — charts, app breakdowns, hop tables and the event timeline for any window up to 7 days. Built for ISP support tickets.
- **System correlation** — CPU/memory tracked alongside; a maxed-out machine gets blamed as the machine, not your ISP.

### Privacy

Monitoring history lives in a local database on your computer. No account, no sign-up, no central dashboard. Monitor generates only the network traffic required for its own measurements — verifiable with Little Snitch or Wireshark. Reports leave your machine only when you export and share one.

### Requirements & notes

- **macOS** 12+, Apple Silicon or Intel. Lives in the menu bar.
- **Windows** 10/11 64-bit. Runs in the system tray (check the `^` overflow — Windows hides new tray icons by default).
- **Linux** x86_64/arm64, WebKitGTK 4.1 + GTK 3 (the installer handles these on Ubuntu/Fedora). Needs a desktop session; Wi-Fi detail not read yet; GNOME tray needs the AppIndicator extension.
- Installers are signed by **HostAnywhere LLC** — the company behind networktests.com.

## Issues & feedback

NetworkTests Monitor is distributed as signed binaries (closed source). This repository hosts releases and documentation — bug reports and feature requests for the app **and** the website are very welcome in [Issues](https://github.com/networktests/networktests/issues).

## Learn more

- Product page: https://networktests.com/monitor
- Announcement: https://networktests.com/blog/networktests-monitor
- Bufferbloat testing guide: https://networktests.com/blog/bufferbloat-test-monitor
- Guides: proving packet loss to your ISP, reading MTR, fixing bufferbloat → https://networktests.com/blog
