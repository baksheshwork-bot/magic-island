# Magic Island — Privacy

Magic Island runs on your PC. It has no accounts, no ads, no analytics and no telemetry: it never sends
anything about you or how you use it to its makers or anyone else.

## What stays on your PC

Settings, notes and tasks, the file shelf, clipboard history (kept in memory only, never written to disk),
screenshots, recordings, conversions and downloads. Data is kept in `%AppData%\Magic Island`; your files go
to the folders shown in each tab (Pictures, Videos, Downloads by default).

## When it goes online

| What | Where | What is sent | When |
|------|-------|--------------|------|
| Updates | github.com | a normal request for the release list and update files | a minute after start, then every 6 hours (installed copy only) |
| Weather (Home tab) | open-meteo.com | the city you typed (once, to find it), then its coordinates | while weather is on (Settings → Home) |
| Lyrics | lrclib.net | the title, artist and length of the song playing | when lyrics are shown |
| Video tab | youtube.com and the sites of links you open | your searches and the links you open | only when you use the tab (hidden by default) |
| Downloads tab | the links you give it | those links | only when you use the tab (hidden by default) |
| Anghami tab | play.anghami.com | what the Anghami web player sends | only when you open the tab (hidden by default) |
| Get FFmpeg / Get yt-dlp | github.com | a normal download request | only when you press those buttons |

Sign-ins inside the Video and Anghami tabs are kept in Magic Island's own browser profile on your PC.

## iPhone link

The iPhone tab runs a small server on your **home network only** (it does not reach the internet). It is off
until you turn it on, and every request needs the secret key inside its QR code; **New code** replaces it.

## Report a problem

**Report a problem…** in the tray menu saves a zip **on your Desktop**; nothing is uploaded. It contains the
recent logs, your PC's Windows version and screen sizes, and your settings with the phone key, your name, city
and folder paths taken out. Look inside before you send it if you like.

## Removing your data

Uninstall from Windows Settings → Apps, then delete `%AppData%\Magic Island` (and `%AppData%\Island` if you
used the old Island).
