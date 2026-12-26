# 2027 South Florida Regulated-Sector Email & DNS Security Benchmark (`CC-BY-4.0`)

Primary-sourced passive DNS and email authentication posture study (`N = 60` active South Florida institutional domains across **Miami-Dade, Broward, and Palm Beach counties**) conducted on `2026-12-27` by **[Clayton Cybersecurity LLC](https://claytoncyber.com)**.

- **Full Research Commentary & Remediation Clocks:** [Clayton Cybersecurity Offensive Security Research Hub](https://claytoncyber.com/security-research/#south-florida-benchmark-2027)
- **Test Your Own Domain in 10 Seconds (Zero Gate):** [Free Domain Email, DMARC & DNSSEC Checker](https://claytoncyber.com/tools/email-check/)
- **Open-Source Measurement CLI (`MIT`):** [`@claytoncyber/dmarc-dnssec-audit`](https://github.com/claytoncybersecurity/dmarc-dnssec-audit)
- **Regional Engineering Coverage:** [Miami & South Florida Hub](https://claytoncyber.com/locations/miami-south-florida/) · [Fort Lauderdale & Broward Hub](https://claytoncyber.com/locations/fort-lauderdale-broward/) · [Aventura HQ](https://claytoncyber.com/locations/aventura-fl/)

---

## Executive Findings (`N = 60`, 15 Organizations per Sector)

1. **100% Record Presence Masks a 58.3% `p=reject` Gap:** All `60/60` (`100.0%`) sampled South Florida organizations publish both `v=spf1` and `v=DMARC1` TXT records, yet **`23.33%` (`14/60`) remain in monitor-only `p=none`** (offering zero technical block against exact-domain executive spoofing), and only **`41.67%` (`25/60`) enforce `p=reject`** (`35.0%`, `21/60` enforce `p=quarantine`).
2. **SPF Softfail (`~all`) Predominates:** Only **`38.33%` (`23/60`)** enforce SPF hardfail (`-all`), while `56.67%` (`34/60`) rely on softfail (`~all`) and `5.0%` (`3/60`) publish neutral `?all` or omit a terminal `all` mechanism.
3. **Financial & Wealth Bifurcation:** South Florida Financial, Wealth & Regional Banking leads all sectors in strict `p=reject` (`8/15`, `53.33%`) and SPF `-all` (`8/15`, `53.33%`), yet simultaneously exhibits the **highest monitor-only `p=none` exposure (`5/15`, `33.33%`)** against wire-fraud domain spoofing.
4. **Transport & Cryptographic DNS Controls Remain Below 7%:** Across all 60 institutions, **MTA-STS (`v=STSv1`) stands at `5.0%` (`3/60` — and `0/30` across Healthcare and Law Firms)**, **DNSSEC (`DS`) at `6.67%` (`4/60`)**, **BIMI at `5.0%` (`3/60`)**, and **CAA certificate restrictions at `3.33%` (`2/60`)**.

## Sector Breakdown (`N = 60`)

| Sector (`n = 15` each) | SPF `-all` | DMARC `p=reject` | DMARC `p=quarantine` | DMARC `p=none` | DMARC `rua=` | MTA-STS | DNSSEC | CAA |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Healthcare & Hospital Systems** | `6` (`40.0%`) | `5` (`33.3%`) | `6` (`40.0%`) | `4` (`26.7%`) | `12` (`80.0%`) | `0` (`0.0%`) | `1` (`6.7%`) | `0` (`0.0%`) |
| **Law Firms** | `5` (`33.3%`) | `6` (`40.0%`) | `7` (`46.7%`) | `2` (`13.3%`) | `13` (`86.7%`) | `0` (`0.0%`) | `1` (`6.7%`) | `0` (`0.0%`) |
| **Financial, Wealth & Regional Banking** | `8` (`53.3%`) | `8` (`53.3%`) | `2` (`13.3%`) | `5` (`33.3%`) | `14` (`93.3%`) | `2` (`13.3%`) | `0` (`0.0%`) | `0` (`0.0%`) |
| **Municipal & Higher Education** | `4` (`26.7%`) | `6` (`40.0%`) | `6` (`40.0%`) | `3` (`20.0%`) | `14` (`93.3%`) | `1` (`6.7%`) | `2` (`13.3%`) | `2` (`13.3%`) |
| **Total (`N = 60`)** | **`23` (`38.33%`)** | **`25` (`41.67%`)** | **`21` (`35.00%`)** | **`14` (`23.33%`)** | **`53` (`88.33%`)** | **`3` (`5.00%`)** | **`4` (`6.67%`)** | **`2` (`3.33%`)** |

## Methodology & Responsible Research Ethics

- Queries were executed exclusively against public DNS records (`TXT`, `DS`, `CAA`, `MX`) via Cloudflare `1.1.1.1` DNS-over-HTTPS (`https://cloudflare-dns.com/dns-query`). Zero active port scans, SMTP handshakes, or test emails were sent.
- By policy, individual organization domain names are excluded from the public dataset (`data/benchmark-2027.json` and `data/benchmark-2027.csv`) so the research informs regional risk governance without identifying unhardened domains.

## Citation & License (`CC-BY-4.0`)

Licensed under **Creative Commons Attribution 4.0 International (`CC-BY-4.0`)**. When citing these figures in journalism, regulatory filings, or security research, attribute **[Clayton Cybersecurity LLC — 2027 South Florida Regulated-Sector Email & DNS Security Benchmark](https://claytoncyber.com/security-research/#south-florida-benchmark-2027)**.
