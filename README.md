# PS2 Discord Rich Presence (via Samba)
What if you could show on your Discord status the game that you're playing on your **actual, physical, PlayStation 2** (no emulator) through the same SMB sharing that PS2 (via OPL/uLaunchELF) uses to access the `.iso` files from your PC?

## 🤔️ How it works?
1. The PC hosting the games via Samba has the `full_audit` module activated, which logs every time PS2 opens an `.iso` file.
2. This script constantly listens to this log in real time.
3. When it detects an `.iso` file was opened, it reads the **game's serial** straight from it (e.g., `SLUS-20657`), not relying on the file's name.
4. The serial is used to search the official game title and its metadata (genre, year published, etc.) using [GameDB-PS2](https://github.com/niemasd/GameDB-PS2)'s database — which then gets cached locally after the first download.
5. The game's cover image is fetched via [xlenore/ps2-covers](https://github.com/xlenore/ps2-covers), using the previously-found serial in the URL.
8. All this becomes a Discord Rich Presence via [`pypresence`](https://github.com/qwertyquerty/pypresence).

Take a look!<br/>
<img width="569" height="572" alt="A screenshot of Discord which shows the Rich Presence of this repository's owner account, displaying their PlayStation 2 game details and time elapsed." src="https://github.com/user-attachments/assets/815dd5a3-362b-441f-b91d-268d914f6683" />

## ⚠️ Important requirements
- **Your PC must be sharing Samba on Linux (or macOS) only**. Since `full_audit` and the log via `rsyslog`/`syslog` are a resource from Unix systems, it does not work the same way under the native Samba/folder sharing found on Windows. Although the Python script runs in any OS, it only works under the **same machine** that is hosting Samba (or that has reading access to this log and the file path).
- PS2 with [**OPL** (Open PS2 Loader)](https://github.com/ps2homebrew/Open-PS2-Loader) or uLaunchELF set up to play games via SMB.
- Discord **desktop** opened (`pypresence`'s Rich Presence does not work in the browser).
- Python 3.10+.

## ⚙️ Installation
```bash
git clone https://github.com/kau19an/ps2drp.git
cd ps2drp
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 1. Setting up `full_audit` on Samba
In your `/etc/samba/smb.conf`, inside your game sharing section, add these lines:

```ini
[YourSharing]
   # ... existing configs ...
   vfs objects = full_audit
   full_audit:success = create_file
   full_audit:failure = none
   full_audit:facility = local5
   full_audit:priority = notice
```

Now, create a routing rule for `rsyslog` in `/etc/rsyslog.d/50-ps2.conf`:
```
local5.* /var/log/ps2smb.log
```

Refresh the services:
```bash
sudo systemctl restart rsyslog smbd
```

### 2. Creating your Discord application
1. Go to [discord.com/developers/applications](https://discord.com/developers/applications).
2. Click on **New Application** and any name you want (in the print above I chose: "PlayStation 2"). Note that this is what will display under your name on Discord.
3. Copy the **Application ID** — that's your `--client-id`.

### 3. Run
```bash
python3 ps2drp.py \
  --client-id YOUR_CLIENT_ID \
  --share-path /path/to/your/shared/folder
```

There are also environment variables to control all the options:
| Argument | Environment variables | Default |
|---|---|---|
| `--client-id` | `PS2RPC_CLIENT_ID` | *(required)* |
| `--share-path` | `PS2RPC_SHARE_PATH` | *(required)* |
| `--log-path` | `PS2RPC_LOG_PATH` | `/var/log/ps2smb.log` |
| `--idle-timeout` | `PS2RPC_IDLE_TIMEOUT` | `300` (seconds) |
| `--no-cover` | — | disables the cover cape if your Discord client rejects it |

## 🔧️ Running as a service (systemd)
Create the file `/etc/systemd/system/ps2drp.service`:

```ini
[Unit]
Description=PS2 Discord Rich Presence
After=network.target smbd.service

[Service]
Type=simple
User=YOUR_OS_USER
Environment=PS2RPC_CLIENT_ID=YOUR_CLIENT_ID
Environment=PS2RPC_SHARE_PATH=/path/to/your/shared/folder
ExecStart=/path/to/the/repo/folder/venv/bin/python3 /path/to/the/repo/folder/ps2drp.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ps2drp.service
```

## 💥️ Troubleshooting
- **Log is empty or with no events?** Check if the event is actually called `create_file` in your log by running `sudo tail -f /var/log/ps2smb.log` while you switch games on your PS2. Different Samba versions might name operations differently.
- **Discord connection error?** Make sure your Discord desktop app is opened and that you're logged in.
- **Cover image not showing?** Use `--no-cover`. Some clients/versions of Discord are stricter with external URLs in the Rich Presence.
- **Game not found?** Rare/obscure games might not be on GameDB-PS2's database — in this case, you'll se your `.iso` file name as fallback.

## ✨️ Credits
- [GameDB-PS2](https://github.com/niemasd/GameDB-PS2) — game titles database
- [xlenore/ps2-covers](https://github.com/xlenore/ps2-covers) — game cover images
- [pypresence](https://github.com/qwertyquerty/pypresence) — integration with Discord

## 🔐️ License
This repository is licensed under MIT. See [LICENSE](LICENSE).
