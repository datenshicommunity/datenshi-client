![Datenshi, our own osu! client](banner.jpg)

# Datenshi client

The client of [Datenshi](https://osu.datenshi.pw), an osu! private server. It shares accounts, leaderboards, pp and multiplayer rooms with osu!stable on Datenshi, and follows stable's rules.

**[Download it from our website](https://osu.datenshi.pw/download)**, which also explains how to install it. It runs on Windows 10 or newer and Linux, 64-bit.

## The files in a release

| File | For |
|---|---|
| `DatenshiClient-win-Setup.exe` | Installing on Windows |
| `DatenshiClient.AppImage` | Linux |
| `*.nupkg`, `releases.*.json` | The updater. You do not need these |

The client updates itself, so you only download it once. What changed is in the notes of every [release](https://github.com/datenshicommunity/datenshi-client/releases).

## Is my file the real one?

Only our website and this repository have the real client. GitHub shows the SHA-256 of every file next to it, and the download page shows it too. Compare it with yours:

```
certutil -hashfile DatenshiClient-win-Setup.exe SHA256
sha256sum DatenshiClient.AppImage
```

The Windows installer is not signed, so Windows warns you the first time. Click **More info**, then **Run anyway**.

## Bugs and questions

Report bugs on [our forum](https://osu.datenshi.pw/community/discussion/4/new) or on [Discord](https://datenshi.pw/discord).

## Licences

The client is based on [ppy/osu](https://github.com/ppy/osu), which is under the [MIT licence](LICENCE-osu.txt). The licences of its fonts and icons are in the `Licences` folder of the client. This is not an official osu! client, and it is not affiliated with ppy Pty Ltd.
