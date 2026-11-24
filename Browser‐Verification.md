# Browser Verification

Some servers protect their pages with Cloudflare or Anubis challenges. GoExport detects these challenges while preparing `record` and `export`, waits for them in its own browser session, and only asks you for help when the challenge needs a person. GoExport never solves, bypasses or spoofs verification.

The session's cookies, profile and WebDriver are kept, and no second browser starts. Once verification finishes, the export continues automatically.

## Cloudflare

GoExport recognizes a Cloudflare challenge by the `cf-mitigated: challenge` header, the "Just a moment..." page, or Cloudflare's challenge-page elements. It pauses before Flash setup, page injection and recording, and lets you complete the check yourself:

- **Windows, and Linux with `--capture-backend obs`:** the existing Chromium window is brought to the front, then its minimized state and position are restored.
- **Linux with GoExport's private Xvfb display:** GoExport opens the bundled TigerVNC viewer on your desktop. It connects through the bundled `x11vnc` to that display on localhost with a single-use password. Both close when verification ends.

## Anubis

Sites such as FlashThemes are protected by [Anubis](https://github.com/TecharoHQ/anubis), whose "Making sure you're not a bot!" page runs a proof-of-work calculation in the browser. GoExport recognizes it by Anubis' challenge data and its `/.within.website/x/cmd/anubis/` scripts, never by a page title or a mention of Anubis alone. It lets Chromium finish the calculation unattended and waits for the real page. Nothing is shown, and the Anubis cookie is kept for the rest of the export.

The browser is only shown, as for Cloudflare, when the check makes no progress for 20 seconds or has not finished after `--automatic-verification-timeout` seconds (default 60).

GoExport stops immediately, showing the page's own message, when Anubis reports that the browser cannot run its check, shows an error, or denies access. It also stops after three successive challenges whose results Anubis did not accept, rather than retrying forever.

## Options

| Option | `config.toml` (`[verification]`) | Default | Effect |
| --- | --- | --- | --- |
| `--verification-timeout SECONDS` | `timeout` | `300` | How long to wait for verification; `0` waits indefinitely. |
| `--automatic-verification-timeout SECONDS` | `automatic_timeout` | `60` | How long an automatic Anubis check may run before the browser is shown; `0` keeps waiting until the verification timeout. |
| `--no-interactive-verification` | `interactive = false` | interactive | Fail instead of showing the browser when a person must help. |

In JSON mode, verification is reported with `verification_required`, `verification_complete` and `verification_failed` events. A controlling process can cancel a pending verification by writing `{"command":"cancel"}` and a newline to stdin. See [Automation and JSON Output](Automation‐and‐JSON‐Output#browser-verification-events).

## Limitations

- FlashThemes' Anubis check (the `fast` SHA-256 proof-of-work, difficulty 4) completes in about a second in Chromium 87. Sites that configure Anubis' WebAssembly algorithms (`argon2id`, `hashx`, `sha256`) were not tested. If Anubis cannot run in Chromium 87, GoExport reports the page's error as a Chromium 87 limitation. High difficulties can take minutes and run until the verification timeout.
- Cloudflare can refuse or endlessly repeat challenges for GoExport's Selenium-controlled Chromium 87, which cannot be updated without losing Flash. GoExport reports this as unsupported or as a timeout instead of working around it.
- Only the server page itself is checked. A challenge on a separate SWF or asset host appears as a Flash loading failure.
- A challenge that replaces the player after recording or rendering has started stops the export with an error instead of recording the challenge.
- Linux verification needs a graphical X11 or XWayland desktop to show the viewer; on a headless server it fails with an explanation. The bundled VNC tools come from Ubuntu 22.04 and need glibc 2.35 or newer, like the rest of the Linux release.

`GoExport doctor` checks the Linux verification viewer and reports missing libraries.
