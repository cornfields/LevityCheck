# LevityCheck

LevityCheck is a small Python CLI that inspects the local Antigravity language server process and prints your current plan and model quota information. It works only on Debian and Kali Linux.

## Requirements

- Debian or Kali Linux
- Python 3
- A running Antigravity language server (so the process is visible)
- `pgrep` and either `ss` or `lsof`

## Usage

```bash
python3 levitycheck.py
```

If the script cannot find the process or token, make sure your Antigravity app is running and try again.

## Notes

- The script inspects the running processes to extract the CSRF token and port.
- It then queries the local language server over HTTP/HTTPS to fetch quota details.

## How It Works

1) Reads `/etc/os-release` and exits unless the distro is Debian or Kali.
2) Finds the running `language_server_linux_*` process with `pgrep`.
3) Parses the process command line to get the CSRF token and extension port.
4) Lists listening ports for that PID using `ss` (or `lsof` as a fallback).
5) Probes the ports to find one that responds to `GetUnleashData`.
6) Calls `GetUserStatus` and prints plan and per-model quota data.

## Troubleshooting

- "Unsupported OS" means your `/etc/os-release` is not Debian/Kali.
- "Could not find language_server process" usually means the extension is not running.

## License

MIT
