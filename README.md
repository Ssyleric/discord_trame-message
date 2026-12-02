# 🧰 Ultimate Updater with Discord sending

This script automatically updates your system and sends a complete report to Discord, including as an attachment, while respecting the limit of 2000 characters for the message.

---

## 📦 Installation

### 1️⃣ Clone or download the script

```bash
mkdir -p /home/scripts
cd /home/scripts
wget https://raw.githubusercontent.com/Ssyleric/ultimate-updater/main/update.sh
chmod +x update.sh
```

### 2️⃣ Install the dependencies

```bash
apt update -y && apt install -y jq curl
```

---

## 🔧 Discord sending configuration

In your `update.sh` script, add or modify the following section **at the end** to use the standard method **jq + attachment**:

```bash
# Sending of the complete log to Discord (standard method jq + attachment)
WEBHOOK="https://discord.com/api/webhooks/TON_WEBHOOK_ICI"
LOG_PATH="/var/log/ultimate-updater.log"

HEADER="🧰 Rapport update.sh – $(hostname) — $(date '+%Y-%m-%d %H:%M')"
MAXLEN=2000

# Markdown code block (real new lines)
PREFIX="$HEADER

\`\`\`"
SUFFIX="\`\`\`"

# We read a reasonable extract of the log (avoids huge files)
RAW_LOG="$(tail -n 500 "$LOG_PATH" 2>/dev/null || true)"

ENCODED=""
FINAL_ENCODED=""
while IFS= read -r line || [[ -n "${line:-}" ]]; do
  ENCODED="${FINAL_ENCODED}${line}"$'\n'
  CHAR_COUNT=$(printf "%s\n%s\n%s\n" "$PREFIX" "$ENCODED" "$SUFFIX" | wc -m)
  [[ $CHAR_COUNT -gt $MAXLEN ]] && break
  FINAL_ENCODED="$ENCODED"
done <<< "$RAW_LOG"

FINAL_MESSAGE=$(printf "%s\n%s\n%s\n" "$PREFIX" "$FINAL_ENCODED" "$SUFFIX")
PAYLOAD_JSON="$(printf "%s" "$FINAL_MESSAGE" | jq -Rs '{content: .}')"

# Sending: content + attached file
curl -s -X POST "$WEBHOOK"   --form-string "payload_json=${PAYLOAD_JSON}"   -F "file=@${LOG_PATH};type=text/plain" >/dev/null
```

---

## 🚀 Usage

### Run manually

```bash
bash /home/scripts/update.sh
```

### Automate with `cron`

```bash
crontab -e
```

Add the following line to run every day at 4:00 in the morning:

```bash
0 4 * * * /home/scripts/update.sh
```

---

## 📜 Important notes

- ✅ **100% Discord-compatible** method (respects the limit of **2000 characters** per message)
- 📎 Sends **an attached file** with the complete report
- 📝 Uses `jq -Rs` to keep the line breaks
- 📌 Dependencies: `jq` and `curl`
- 📂 Complete log saved in `/var/log/ultimate-updater.log`

---

## 📖 Example of Discord output

```
🧰 Rapport update.sh – pve-server — 2025-08-15 11:45

[Info] Mise à jour lancée...
[Info] Mise à jour terminée avec succès.
```

Attachment: **ultimate-updater.log** (complete log)
