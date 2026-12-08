# TODO

## RHEL (rodina `RedHat`)

Základní podpora je hotová (`tasks/RedHat.yml`): stav restartu, čekající
aktualizace a banner se zapisují do `/etc/motd.d/`. Zbývá:

### EOL informace

Na RHEL neexistuje ekvivalent `distro-info-data`. Návrh: proměnná
`motd_eol_dates` (mapa verze → datum konce podpory v `defaults`), ze které se
při nasazení vygeneruje `/etc/motd.d/10-eol`. Do té doby se EOL na RHEL
nezobrazuje a `motd_eol_enabled` se tam ignoruje.

### Obnovení cache po transakci dnf

Na Debianu obnovuje cache aktualizací apt hook hned po `apt update` a dpkg. Na
RHEL se cache obnovuje jen cronem (`motd_updates_cron_minute`), takže po
`dnf upgrade` může MOTD až 30 minut ukazovat staré číslo. Možnosti:

- `python3-dnf-plugin-post-transaction-actions` s akcí, která spustí
  `updates-cache` a `needrestart-cache` (ověřit, že se příkaz nespustí jednou
  za každý balíček),
- systemd path unit nad `/var/lib/dnf/history.sqlite`.

### Testy

- Ověřit výstup `98-updates` a `99-needrestart` na RHEL ve stavu, kdy čekají
  aktualizace a je potřeba restart (zatím testováno jen na čistém stroji).
- RHEL 9 (`yum-utils`, `needs-restarting` a formát výstupu dnf by měly být
  stejné).
