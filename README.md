# DomainQ Desktop: downloads

Installers for **DomainQ Desktop** on macOS and Windows. Get them from **[Releases → latest](https://github.com/seagen-lab/DomainQ-Desktop-Releases/releases/latest)**.

DomainQ checks one keyword against every IANA top-level domain. Answers come straight from the registries: RDAP via the IANA bootstrap, with WHOIS as fallback. **No middlemen. No account. No ads.**

| System | File |
|---|---|
| macOS 10.15+ (Apple silicon and Intel) | `DomainQ_<version>_universal.dmg` |
| Windows 10 / 11 (x64), installer | `DomainQ_<version>_x64-setup.exe` |
| Windows 10 / 11 (x64), MSI for managed installs | `DomainQ_<version>_x64_en-US.msi` |

## First launch

The current builds are not signed with a paid developer certificate yet, so the system asks once before the first launch:

- **macOS**: open the `.dmg` and drag DomainQ into Applications, then open it. When macOS says it can't verify the developer, go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**. On macOS 14 and earlier you can also right-click the app and choose Open.
- **Windows**: if SmartScreen shows "Windows protected your PC", click **More info → Run anyway**.

## Features

- Bulk search across about 1,400 TLDs, with quick sets: Common, Popular 100, Countries, All TLDs.
- Smart variants:
  - hyphens: `quietfox2` → `quiet-fox-2`
  - domain hacks: `coolapp` → `cool.app`
  - vowel-free: `greenapple` → `grnp.pl`
  - spaced words: `quiet fox` → `quietfox`, `quiet-fox`
  - short forms: `fox to go` → `fox2go`, `foxgo`
- Detail view with registrar, key dates, name servers and raw RDAP / WHOIS. Register links open the registrar's site.
- Expired domains filter with estimated drop dates and the registry's published deletion timeline when available.
- Domain history with dated registry events and an optional Wayback Machine lookup.
- Favorites, history and CSV export. Light and dark themes. Chinese and English.
- Startup notification when a newer desktop release is available. Check manually from **Settings → About**.

## Privacy

Domain searches use `data.iana.org` and the registries' RDAP and WHOIS servers. An archive lookup sends the domain name to `archive.org` when you request it. DomainQ checks GitHub for desktop releases. Favorites, search history and the lookup cache stay on your computer.

## Android

DomainQ for Android: [github.com/seagen-lab/DomainQuery_Android/releases/latest](https://github.com/seagen-lab/DomainQuery_Android/releases/latest)

This repository holds release files only. The app is proprietary software © seagen-lab.
