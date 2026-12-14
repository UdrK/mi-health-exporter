# Mi Health Exporter

> 🌐 [Home](README.md) · **中文** · [English](README.en.md)

![AI 说我凌晨心率 198，结果是 +16h 的时间戳 Bug](assets/x-article-cover.png)

把小米运动健康同步到本地 SQLite 和 CSV，再交给你选择的分析工具。

**纯 Python 标准库 · 无需 Root · 云端同步无需 USB · MIT**

> 我在分析自己的手环数据时，发现旧导出流程把一条上午 09:05 的 198 bpm 记录移到了次日凌晨 01:05。这个项目把同步和时间戳处理整理成一个可以检查、可以重复运行的脚本。

## 本 Fork 新增特性

- **QR 扫码登录 (`--qr`)**：通过 `account.xiaomi.com` 二维码长轮询登录（`sid=miothealth`），绕过账号密码登录触发的二次安全验证（2FA），并支持无浏览器环境的 `--no-browser`。
- **多区域云端节点 (`--region`)**：支持 `cn`、`de`（欧洲 GDPR）、`eu`、`i2`、`sg`、`ru`、`us` 或自定义 `https://...` 地址；使用 `--qr` 时会根据 `dc=eu` 等参数自动识别区域并保存至 `xiaomi_token.json`。
- **中英双语 CLI 输出 (`--lang`)**：支持 `en`（默认）与 `zh` / `cn`，保留完整的中文提示与数据速览。
- **可配置时区 (`--tz`)**：命令行默认使用本机系统时区 (`local`)，也支持 `utc`、`beijing` 或偏移量（如 `+01:00`、`+8`）。
- **Python 包支持 (`pyproject.toml`)**：支持通过 `pip` 直接作为依赖安装到其他自托管项目中。

## 能做什么

- 从小米运动健康云端请求指定时间范围内的数据，合并到本地 SQLite；重复同步覆盖同一主键，不简单追加重复行。
- 导出 8 类 CSV：心率、睡眠、步数、血氧、压力、体重、耳机记录、运动记录。
- 高频明细使用真实 Unix 时间戳 `time`，CSV 与速览支持通过 `--tz` 校准时区。
- 使用 Python 标准库实现认证、RC4-Drop1024、请求签名、SQLite 写入及 CSV 导出，无需 `pip install`。

## 快速开始

需要 **Python 3.9+**。

```bash
git clone https://github.com/UdrK/mi-health-exporter.git
cd mi-health-exporter

# 1. 推荐：使用 QR 扫码登录（自动识别海外/欧洲区域并绕过 2FA）
python3 sync_cloud.py --qr --lang zh

# 2. 或使用账号密码登录（若触发 2FA 请改用 --qr）
python3 sync_cloud.py --login --region cn --lang zh

# 3. 增量同步最近 7 / 30 天（使用已保存的 xiaomi_token.json）
python3 sync_cloud.py --days 7 --lang zh
python3 sync_cloud.py --days 30 --tz beijing --lang zh

# 4. 运行离线单元测试（不登录、不联网、不读取你的健康数据）
python3 -m unittest discover -s tests -v
```

### 环境变量（可选）

- `MI_HEALTH_REGION`：默认区域（`cn`、`de`、`eu`、`i2`、`sg`、`ru`、`us`）
- `MI_HEALTH_LANG`：默认输出语言（`en` 或 `zh`）
- `MI_HEALTH_TZ`：默认导出时区（`local`、`utc`、`beijing`、`+08:00` 等）

输出目录：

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

`data/`、`analysis/`、凭证及备份文件已加入 `.gitignore`。仓库不含个人健康数据库、手机备份或真实会话凭证。

## 时间戳为什么容易算错

明细表中，`time` 是 UTC Unix 秒数，`timeIn0Tz = time + zoneOffsetInSec`。北京时间偏移为 28800 秒。

```python
from datetime import datetime, timedelta, timezone

beijing = timezone(timedelta(hours=8))
print(datetime.fromtimestamp(1893459900, beijing))
# 2030-01-01 09:05:00+08:00
```

导出时直接使用 `time` 并指定时区。将 `timeIn0Tz` 当成 UTC 会多偏移 8 小时；在它上面再手动加 8 小时、再按北京时间格式化，才会比正确结果多偏移 16 小时。

---

## 致谢与协议

原项目作者：[LilZeeCN/mi-health-exporter](https://github.com/LilZeeCN/mi-health-exporter)。  
基于 [MIT License](LICENSE) 开源。
