# PingGuard

Know your lag before the game does.

PingGuard sits in your system tray and monitors ping to 20 popular game servers in real time — using TCP instead of ICMP so it actually works even when servers block standard pings.

## Features

- 20 pre-loaded games (Valorant, CS2, League, Fortnite, Apex and more)
- TCP-based ping — bypasses ICMP blocks on game servers
- Sparkline history graph per game
- Colour-coded status: excellent / good / fair / poor / critical
- System tray only — no taskbar clutter
- Auto-check every 2 minutes, or on demand
- Detects when a monitored game is running and checks automatically
- Desktop notifications + sound alert on high ping
- Session CSV logs
- Discord webhook reporting
- Add your own custom game endpoints

## Downloads

| Platform | Status |
|----------|--------|
| Windows | ✅ Stable |
| macOS | 🧪 Beta (Apple Silicon only) |

[→ Latest release](../../releases/latest)

## Running from source

```bash
pip install -r requirements.txt
cp constants_example.py constants.py
python main.py
```

Requires Python 3.10+.

## Building

Builds are automated via GitHub Actions on every three-part version tag, such as `v1.2.3`:

```bash
git tag v1.2.3
git push origin v1.2.3
```

This triggers a build for Windows and macOS. Binaries appear under [Releases](../../releases).

## Platform notes

**macOS:** First launch requires right-click → Open due to Gatekeeper. System tray lives in the menu bar.

## License

JackalNode Licence. Free for personal use and small businesses. Resale is not allowed, and larger organisations need permission first. See [LICENSE.txt](LICENSE.txt) for the full terms.
