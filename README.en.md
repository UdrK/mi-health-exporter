# Mi Health Exporter

> 🌐 [Home](README.md) · [中文](README.zh-CN.md) · **English**

> **Fork & International Edition** of [`LilZeeCN/mi-health-exporter`](https://github.com/LilZeeCN/mi-health-exporter) (MIT).  
> Zero-dependency (Python standard library only) Xiaomi Health / Mi Fitness cloud incremental sync to local **SQLite** and **CSV**.

## What This Fork Adds

- **QR Code Login (`--qr`):** Authenticates via `account.xiaomi.com` QR long-polling (`sid=miothealth`), bypassing password 2FA/security verification blocks (`--no-browser` supported for headless setups).
- **Regional Cloud Endpoints (`--region`):** Supports `cn`, `de` (Europe/GDPR), `eu`, `i2`, `sg`, `ru`, `us`, or a custom `https://...` base URL. During `--qr` login, `dc=eu` is auto-detected as `de` (`https://de.hlth.io.mi.com`) and saved to `xiaomi_token.json`.
- **Bilingual CLI Output (`--lang`):** English (`en`, default) and Chinese (`zh` / `cn`) as a tribute to the original project.
- **Timezone-Aware Exports (`--tz`):** Defaults to `local` system timezone on CLI; supports `utc`, `beijing`, or explicit offsets such as `+01:00` / `+8`.
- **Installable Python Package (`pyproject.toml`):** Can be installed via `pip` into downstream self-hosted applications.

## Features

- Pure Python 3.9+ standard library (`urllib`, `sqlite3`, `hashlib`, `csv`, `json`) — no external `pip` dependencies required.
- Idempotent SQLite upserts into `data/fitness_data.db` and `data/fitness_summary.db` (repeated syncs never duplicate rows).
- Exports 8 CSV files: `steps_daily`, `sleep_daily`, `hr_raw`, `spo2_raw`, `stress_raw`, `weight`, `sport_records`, and `hearing_health`.

## Quick Start

```bash
git clone https://github.com/UdrK/mi-health-exporter.git
cd mi-health-exporter

# 1. Authenticate via QR code (recommended, especially for EU accounts / 2FA)
python sync_cloud.py --qr

# 2. Or specify region, language, timezone, and lookback days explicitly
python sync_cloud.py --qr --region de --days 7 --lang en --tz local

# 3. Incremental re-sync using saved xiaomi_token.json
python sync_cloud.py --days 7

# 4. Chinese CLI output
python sync_cloud.py --days 7 --lang zh
```

### Environment Variables (optional)

- `MI_HEALTH_REGION`: default region (`cn`, `de`, `eu`, `i2`, `sg`, `ru`, `us`)
- `MI_HEALTH_LANG`: default language (`en` or `zh`)
- `MI_HEALTH_TZ`: default timezone (`local`, `utc`, `beijing`, `+01:00`, etc.)

### Installing as a Python Package

```bash
pip install git+https://github.com/UdrK/mi-health-exporter.git
```

## Output Files

```text
data/fitness_data.db
data/fitness_summary.db
analysis/steps_daily.csv
analysis/sleep_daily.csv
analysis/hr_raw.csv
analysis/spo2_raw.csv
analysis/stress_raw.csv
analysis/weight.csv
analysis/sport_records.csv
analysis/hearing_health.csv
```

> `data/`, `analysis/`, and `xiaomi_token.json` are git-ignored. Never commit your session tokens or personal health databases.

## Tests

Run offline unit tests (uses synthetic records, no network or credentials):

```bash
python -m unittest discover -s tests -v
```

---

## Credits & License

Original project by [LilZeeCN/mi-health-exporter](https://github.com/LilZeeCN/mi-health-exporter).  
Released under the [MIT License](LICENSE).
