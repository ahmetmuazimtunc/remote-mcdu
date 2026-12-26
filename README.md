# Remote MCDU

Use your X-Plane 12 aircraft's MCDU/CDU from an iPad or phone on the same Wi-Fi. No plugin and no app to install: it talks to X-Plane's built-in Web API and runs in the browser.

## Windows

1. Download [RemoteMCDU.exe](https://github.com/ahmetmuazimtunc/remote-mcdu/releases/latest/download/RemoteMCDU.exe) on the computer that runs X-Plane. There is nothing to install.
2. Double-click it. Windows may show a SmartScreen warning: choose **More info → Run anyway**. Versions from 0.11.0-beta.17 on are signed: the warning then has to name Certifyport Limited as the publisher.
3. If the firewall asks, allow access on **private networks**.
4. Load a flight in X-Plane and scan the QR code with your iPad or phone.

Keep the window open while you fly. Close it to stop.

The Windows app updates itself: each time it starts, it asks GitHub for a newer release, checks the downloaded file and restarts. It never updates while running. If the update fails, the version you have starts as usual. To turn this off, set the environment variable `REMOTE_MCDU_NO_UPDATE` to `1`.

## Using it

The page has a day and a night look. It follows the sun in X-Plane; the sun and moon button switches it by hand.

For full screen, tap the button in the top right corner of the page. On an iPhone or iPad, open the page in Safari and choose **Share → Add to Home Screen** instead.

## Aircraft

| Aircraft | Status |
|---|---|
| Zibo 737-800X | Supported, captain and first officer, with the real key layout |
| DWSim ATR 72-600 | Supported, both MCDUs, with the real key layout |
| ToLiss A330-900 (A339) | Supported, captain and first officer, with the real key layout. Other ToLiss aircraft may work but are untested |
| X-Crafts ERJ 135 and 145XR | Supported, captain and first officer, with the real key layout. The ERJ 140 may work but is untested |
| FlyJSim Q4XP (Dash 8 Q400) | Supported, captain and first officer, with the real key layout. If the screen is blank, power the aircraft and press `ON/OFF DIM`. The drawing on the holding page is not shown |
| Just Flight BAe 146-100 | Supported when its FMC is set to UFMC, with the real key layout. The UFMC shares one screen, so there is no CPT and F/O choice. The `EXEC` key and its light are not tested yet. The 146-200 and 300 may work but are untested |
| Aircraft using X-Plane's standard FMS (such as the Laminar A330, 737, MD-82 and Citation X) | Supported by a shared adapter |
| Aircraft with their own custom MCDU | Not supported yet. The test versions can add many of them |

Requires X-Plane 12.1.4 or newer. The Windows app is tested automatically against a simulated X-Plane.

## Tips

- Hold `CLR` to clear the whole scratchpad.
- **Blank screen:** the aircraft is probably unpowered. Turn on the battery and external power or the APU.
- **Page does not open:** check that both devices are on the same Wi-Fi, not a guest network, and try the other addresses listed in the terminal.
- **Waiting for X-Plane:** load a flight, and check that X-Plane's Web API has not been disabled.

## Security

The link contains an access key. Anyone on your network who has the link can press keys in your cockpit, so do not share it. To reset the key, delete the `.token` file in `%LOCALAPPDATA%\Remote MCDU` and restart. Traffic is plain HTTP: use it on a network you trust and do not expose it to the internet.

## Test versions

[Releases](https://github.com/ahmetmuazimtunc/remote-mcdu/releases) marked *Pre-release* are for testing. They update to newer test versions and then to the finished release; the normal app never installs them.

## License

All rights reserved, see [LICENSE](LICENSE). Versions up to 0.11.0-beta.17 were released under the [MIT license](LICENSE-MIT). Parts made by others are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
