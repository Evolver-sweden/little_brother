# Uppsättning av LittleBrother (fork)

Det som står här om klienter och Wayland är läst i koden, inte provat på en riktig dator.

## Bra att veta först

- Konfigfilen heter `/etc/little-brother/little-brother.config` (inte `.conf`).
- Standardinloggningen är `admin` / `test123`. Byt före första start.
- Talade varningar kommer från det separata programmet
  [LittleBrotherTaskbar](https://github.com/marcus67/little_brother_taskbar), som körs i barnets session.
- Regler avgörs på mastern. En klient utan kontakt räknar alltså inte av tid på egen hand.
- Trafiken mellan klient och master är vanlig HTTP med en delad token. Låt den gå över WireGuard.

## 1. Master

Kör på en maskin som alltid är på. Kräver Docker med compose.

```bash
git clone --recurse-submodules https://github.com/Evolver-sweden/little_brother.git
```

```bash
cd little_brother/docker/little-brother-fork-server
```

```bash
cp little-brother.config.example little-brother.config
```

Byt alla `CHANGE_ME`. En slumpsträng får du med `openssl rand -hex 32`.
Filen måste gå att läsa för containerns användare (uid 2001):

```bash
sudo chown 2001 little-brother.config
```

```bash
sudo chmod 600 little-brother.config
```

Starta, med masterns WireGuard-adress:

```bash
LB_BIND=10.0.0.1 docker compose up -d --build
```

Bygger du på en Raspberry Pi byggs imagen för ARM på plats (inte provat).

### HTTPS för mobilen

Exempel på Caddyfile (byt namn och adress):

```
lb.home.arpa {
    bind 10.0.0.1
    tls internal
    reverse_proxy 10.0.0.1:5555
}
```

Mobilen måste lita på Caddys rotcertifikat, annars varnar webbläsaren.
Öppna aldrig port 5555 eller 443 mot internet.

## 2. Klient (börja med en Zorin-dator)

Installera Debian-paketet från
[SourceForge](https://sourceforge.net/projects/little-brother/files/) (upstreams bygge, inte forkens):

```bash
sudo apt install ./little-brother_VERSION.deb
```

`/etc/little-brother/little-brother.config`:

```ini
[MasterConnector]
host_url=http://10.0.0.1:5555
access_token=SAMMA_TOKEN_SOM_MASTERN

[AppControl]
maximum_time_without_send_events=900

[Persistence]
database_driver=sqlite
sqlite_dir=/var/spool/little-brother
sqlite_filename=little-brother.sqlite.db
```

```bash
sudo systemctl restart little-brother
```

### Timeouten

`maximum_time_without_send_events` är 50 s som standard. Därefter avslutar klienten barnets processer.
Sätt värdet på **både** master och klient: klientens gäller före första kontakten, sedan skickar mastern sitt.

Kort värde: ett nätavbrott loggar ut barnet. Långt värde: den som drar ur nätet får motsvarande extra tid.
900 s är en utgångspunkt.

### Testprotokoll (Zorin Wayland, sedan Mint)

| Test | Zorin | Mint |
|---|---|---|
| Sessionen syns på mastern | | |
| Varning hörs (Taskbar) | | |
| Utloggning när kvoten är slut | | |
| Ny inloggning efter slut tid stoppas | | |
| Processer som blir kvar (lista) | | |
| Master avstängd längre än timeouten | | |
| Omstart av klienten medan mastern är avstängd | | |

Det sista testet är viktigt: klienten har inga sparade användare förrän den nått mastern,
så en omstart utan nät kan ge obegränsad tid.

Kontrollera processer som blivit kvar med `ps -u BARNETSNAMN`. Upstream pekar ut `geoclue` som en orsak.

## 3. Härdning

- Skapa ett separat adminkonto, och ta sedan bort barnet ur sudo: `sudo deluser BARNETSNAMN sudo`.
  Kontrollera med `id BARNETSNAMN` att `sudo`, `lpadmin` och `libvirt` är borta.
- Lösenord på BIOS/UEFI, intern disk först i bootordningen, USB-boot avstängd.
- Larm: en systemd-timer på varje klient som anropar en push-övervakare (t.ex. Uptime Kuma)
  bara när `systemctl is-active little-brother` lyckas. En avstängd dator larmar då också,
  så ställ in övervakningstiden efter det.

## Underhåll av forken

- Aktivera Actions (fliken Actions) och Dependabot version updates
  (Settings → Advanced Security). Båda är normalt avstängda i en fork.
- Hämta nytt från upstream med `git fetch upstream` följt av `git merge upstream/master`.
- `flask`, `werkzeug`, `wtforms`, `requests`, `urllib3` med flera är låsta även i undermodulerna under
  `contrib/`. För att uppgradera dem måste de två repona också forkas.
- CI testar inte Angular-gränssnittet (det klassiska webbgränssnittet är standard).
