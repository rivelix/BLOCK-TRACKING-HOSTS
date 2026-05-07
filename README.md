Script-ul este un blocker de telemetrie/trackere pentru Windows. Functioneaza astfel:

Ce face:

Adauga intrari in fisierul hosts (C:\Windows\System32\drivers\etc\hosts) pentru a bloca domeniile de telemetrie
Blocheaza ambele versiuni IP (IPv4 si IPv6) - foloseste 0.0.0.0 si ::1
Verifica daca intrarea deja exista inainte sa adauge (evita duplicari)
Ruleaza doar cu drepturi de administrator
Categorii de domenii blocate:

Dropbox - telemetry.dropbox.com, telemetry.v.dropbox.com
Spotify - spclient.wg.spotify.com
Windows Crash/Error Reports - watson.telemetry.microsoft.com, oca.telemetry.microsoft.com, etc.
Windows Telemetry - events.data.microsoft.com, vortex-win.data.microsoft.com
MSN/Browser - browser.events.data.msn.com
Utilizare: Ruleaza scriptul ca administrator si acesta va bloca toate aceste domenii in fisierul hosts, impiedicand aplicatiile sa trimita date de telemetrie.
