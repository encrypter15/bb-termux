# bb-termux – Bug Bounty Hunting on Android with Termux

**Lightweight recon & vuln scanning setup for bug bounty hunters using only an Android phone + Termux**  
Run subdomain enumeration, live probing, parameter collection, and vulnerability scanning (Nuclei) directly from your pocket — no laptop needed for initial recon!

> **Important (2026+)**: Termux from Google Play is outdated/broken. Always install from **F-Droid** or GitHub.

![Termux Banner](https://repository-images.githubusercontent.com/...)  <!-- optional: add your own screenshot/banner -->

## Why bb-termux?

- Do quick daily recon on the go (subdomains → live hosts → params → low/medium Nuclei scans)
- Perfect for learning bug bounty pipelines
- Low resource usage (tuned for phones — avoid killing battery/heat)
- No root required

**Limitations**: Not ideal for massive scans, Burp GUI, or heavy Android app reversing — use a VPS/PC for those.

## Features

- Subdomain enumeration (Subfinder, Assetfinder, Findomain)
- Live host probing (httpx)
- URL/parameter gathering (gau, katana)
- Vulnerability scanning (Nuclei with 9,000+ templates)
- Battery & performance friendly flags

## Installation (10–15 minutes)

### 1. Install Termux correctly

- Uninstall any old Termux from Play Store
- Download from:  
  https://f-droid.org/packages/com.termux/  
  **or** GitHub: https://github.com/termux/termux-app/releases (get latest APK)

Open Termux and run:

```bash
termux-setup-storage
pkg update && pkg upgrade -y
pkg install wget curl git -y
```

### 2. Install essentials

```bash
pkg install python python-pip golang rust perl make clang binutils build-essential -y
pkg install nmap openssh termux-api -y
pip install requests urllib3 beautifulsoup4
```

### 3. Install bug bounty tools (ProjectDiscovery stack + more)

Most modern tools are Go-based and compile perfectly in Termux:

```bash
# Go tools (fast & reliable)
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
go install -v github.com/projectdiscovery/katana/cmd/katana@latest
go install -v github.com/lc/gau/v2/cmd/gau@latest
go install -v github.com/projectdiscovery/dnsx/cmd/dnsx@latest

# Make them available
cp ~/go/bin/* $PREFIX/bin/ 2>/dev/null || true

# Update Nuclei templates (critical!)
nuclei -update-templates
```

Rust-based (optional but fast):

```bash
cargo install findomain
```

### 4. Optional extras

```bash
go install github.com/tomnomnom/waybackurls@latest
go install github.com/ffuf/ffuf@latest
pip install arjun
```

## Quick Example Workflow

Recon one target (e.g. `example.com`):

```bash
# 1. Subdomains
subfinder -d example.com -all -oA subs

# 2. Live hosts only
cat subs.txt | httpx -silent -o live.txt

# 3. Collect historical & crawled URLs / params
cat live.txt | gau --blacklist png,jpg,gif,css,js | anew params.txt
cat live.txt | katana -silent | anew params.txt

# 4. Scan (phone-friendly rate limits)
cat live.txt | nuclei -severity low,medium -c 8 -rl 40 -o nuclei_results.txt
```

**Pro phone tips**:
- `termux-wake-lock` → prevent Android killing Termux
- Charge + Wi-Fi for longer runs
- Use `-c 5-10 -rl 30-60` in httpx/nuclei to avoid overheating

## Realistic Capabilities on Phone

| Task                          | Feasibility     | Recommendation                  |
|-------------------------------|------------------|---------------------------------|
| Subdomain enum + httpx        | Excellent       | Daily / on-the-go               |
| Nuclei on 50–200 live hosts   | Good (slow)     | Small batches, during charge    |
| Full Burp / proxy interception| Poor (no GUI)   | Use PC or HTTP Toolkit app      |
| Mass brute-force / fuzzing    | Bad             | Move to VPS/cloud               |
| Android app static analysis   | Medium          | apktool + jadx-cli in Termux    |

## Learning Path (Phone-Friendly)

1. ProjectDiscovery docs → https://docs.projectdiscovery.io
2. YouTube: "NahamSec mobile recon", "Nuclei bug bounty 2026"
3. Practice on wildcard scopes: `*.yahoo.com`, `*.paypal.com`, etc.
4. Join → HackerOne / Bugcrowd → always read program rules first!

## Contributing

Feel free to open issues / PRs:
- Better rate-limit presets for low-end phones
- One-click install script
- More mobile-tuned tools/workflows

**Found your first bug using this setup?** → Tag **@Encrypter15** on X — happy to celebrate! 🏆

Happy hunting! 🔍📱
```
