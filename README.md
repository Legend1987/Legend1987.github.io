# PS4 Exploit Host

A self-hosted PS4 browser exploit / homebrew loader page, served as a static
site over GitHub Pages. It auto-detects the console's firmware version from
the PS4 browser's user agent and loads the matching exploit chain, with a
GoldHEN multi-firmware loader included.

**Supported firmwares:** `5.05` `6.72` `7.XX` `8.XX` `9.XX` `10.XX` `11.XX` `12.XX` `13.XX` `14.00` `14.02`

## Live site

👉 https://legend1987.github.io/

## How to use

1. On the PS4, open **Settings → System → Network → Browser** (the console web browser).
2. Go to the link above.
3. Press **RUN** — the page detects your firmware automatically and loads
   the matching exploit chain (no manual selection needed). Manual
   per-firmware tools are still available behind the **Advanced tools**
   link if you need them.
4. Wait for the progress bar to finish — the page caches everything it
   needs offline during this step.
5. Once it says it's done, **exit the browser and turn off Wi-Fi/Internet**
   on the console (this avoids updates/telemetry while the exploit chain runs).
6. Reopen the browser and go to the same page again — it now loads from the
   offline cache and runs the exploit automatically.

## What's on the menu

- **GoldHEN Multi FW** — automatic firmware detection and GoldHEN loading
  for 5.05 and 7.00–14.02.
- **Per-firmware hosts** (5.05, 6.72, 9.00) — manual menus with extra tools:
  GoldHEN, game/update/kernel dumpers, DB backup/restore, FTP, App2USB,
  parental controls reset, fan threshold control, RIF renamer, game mod
  loaders, and more.
- **Restore Host** — recovers a console that's stuck mid-exploit, without
  needing to change DNS.

## Repository layout

| Path | Purpose |
|---|---|
| `index.html`, `style.css` | Main landing page and shared styling |
| `g2all/` | GoldHEN automatic multi-firmware loader |
| `505/`, `672/`, `672goldhen/`, `900goldhen/`, `900v3/` | Per-firmware exploit hosts and payloads |
| `restore/` | Recovery host for interrupted exploit runs |

## Credits

Built on top of the public PS4 jailbreak/exploit scene's work. Special
thanks to the researchers and developers behind the underlying exploits and
GoldHEN.
