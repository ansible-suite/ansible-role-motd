# motd

1. [Účel](#účel)
1. [Podporované systémy](#podporované-systémy)
     * [Debian](#debian)
     * [RHEL](#rhel)
1. [Použití](#použití)
1. [Default variables](#default-variables)
     * [Needrestart](#needrestart)
     * [Banner](#banner)
     * [End of support (EOL)](#end-of-support-eol)
     * [Pending updates](#pending-updates)
1. [Internal variables](#internal-variables)
     * [RHEL paths and packages](#rhel-paths-and-packages)
1. [Vývoj](#vývoj)
1. [Licence](#licence)

## Účel

Nastaví přihlašovací MOTD na Debianu a RHEL:

- stav restartu: `needrestart` na Debianu, `needs-restarting` na RHEL
  (cachovaný skriptem a cronem, aby nebrzdil SSH login),
- volitelný figlet banner s hostname,
- volitelné informace o konci podpory Debianu EOL/LTS/ELTS (zatím jen Debian),
- počet čekajících aktualizací balíčků včetně bezpečnostních; cache se
  přepočítá cronem, na Debianu navíc apt hookem
  `/etc/apt/apt.conf.d/99motd-updates` po `apt update` a dpkg. Metadata balíčků
  (`apt update`, `dnf makecache`) role sama neobnovuje,
- vyprázdněný statický `/etc/motd` (na Debianu text o licenci).

## Podporované systémy

### Debian

Debian (bookworm, trixie) a odvozené distribuce z rodiny `Debian`. MOTD se
skládá ze skriptů v `/etc/update-motd.d/`:

| Soubor | Obsah |
| --- | --- |
| `05-banner` | figlet banner |
| `10-eol` | konec podpory (`distro-info-data`) |
| `98-updates` | čekající aktualizace (z cache) |
| `99-needrestart` | stav restartu (z cache) |

### RHEL

RHEL 10 (rodina `RedHat`). `pam_motd` na RHEL vypisuje jen statické soubory,
proto cache skripty zapisují výstup přímo do `/etc/motd.d/`:

| Soubor | Obsah |
| --- | --- |
| `05-banner` | figlet banner, vygenerovaný při nasazení (figlet z EPEL, jinak na řídicím stroji) |
| `98-updates` | čekající aktualizace (`dnf check-update`, `dnf updateinfo`) |
| `99-needrestart` | stav restartu (`needs-restarting -r` a `-s`) |

Rozdíly proti Debianu:

- EOL informace zatím nejsou (viz `TODO.md`).
- Bez EPEL se figlet na cílový stroj nenainstaluje. Banner se pak vygeneruje
  figletem na řídicím stroji (pokud ho tam máte) a nahraje se jako text. Když
  figlet chybí i tam, banner se přeskočí s varováním.
- Cache aktualizací se obnovuje jen cronem, hook po transakci dnf zatím chybí.
- Ostatní soubory v `/etc/motd.d/` (např. `cockpit`, `insights-client`) role
  nemění.

Na ostatních systémech se role pro daného hosta přeskočí (`meta: end_host`),
nic se nemění.

## Použití

```yml
- hosts: all
  become: true
  roles:
    - ansible-suite.motd
```

Kontrola bez změn:

```bash
ansible-playbook playbook.yml --limit <hostname> --check --diff
```


## Default variables

### Needrestart

#### motd_needrestart_cache_file
**String**. File with the cached output of needrestart shown in the login MOTD.
Debian only, on RHEL the output is written to `/etc/motd.d/99-needrestart`.

``` yml
motd_needrestart_cache_file: /var/cache/needrestart.motd
```

#### motd_needrestart_cache_script
**String**. Script that refreshes the needrestart cache (`needs-restarting`
on RHEL).

``` yml
motd_needrestart_cache_script: /usr/local/sbin/needrestart-cache
```

#### motd_needrestart_cron_minute
**String**. Cron minute field for the needrestart cache refresh.

``` yml
motd_needrestart_cron_minute: "*/30"
```

### Banner

#### motd_banner_enabled
**Boolean**. Figlet banner with the hostname at the top of the MOTD. On RHEL
figlet comes from EPEL; when it cannot be installed, the banner is rendered
with figlet on the controller, or skipped when it is missing there too.

``` yml
motd_banner_enabled: true
```

#### motd_banner_font
**String**. Figlet font used for the banner (`figlet -f`), e.g. small, standard,
slant, big.

``` yml
motd_banner_font: small
```

### End of support (EOL)

#### motd_eol_enabled
**Boolean**. Show end of support information (EOL/LTS/ELTS) for the installed
Debian release. Not supported on RHEL yet.

``` yml
motd_eol_enabled: true
```

### Pending updates

#### motd_updates_enabled
**Boolean**. Show the number of pending package updates in the MOTD (counted from
the existing apt/dnf cache, the role never refreshes package metadata itself).

``` yml
motd_updates_enabled: true
```

#### motd_updates_cache_file
**String**. File with the cached updates summary shown in the MOTD. Debian
only, on RHEL the summary is written to `/etc/motd.d/98-updates`.

``` yml
motd_updates_cache_file: /var/cache/updates.motd
```

#### motd_updates_cache_script
**String**. Script that refreshes the updates cache.

``` yml
motd_updates_cache_script: /usr/local/sbin/updates-cache
```

#### motd_updates_cron_minute
**String**. Cron minute field for the updates cache refresh.

``` yml
motd_updates_cron_minute: "*/30"
```

#### motd_updates_list_max
**Integer**. How many package names to list below the summary (0 = summary only).

``` yml
motd_updates_list_max: 0
```


## Internal variables

### RHEL paths and packages

#### motd_redhat_dir
**String**. Directory read by `pam_motd` on RHEL. It only prints static files,
so the RHEL cache scripts write their output straight into it.

``` yml
motd_redhat_dir: /etc/motd.d
```

#### motd_redhat_needrestart_package
**String**. Package providing `/usr/bin/needs-restarting` on RHEL.

``` yml
motd_redhat_needrestart_package: yum-utils
```


## Vývoj

README.md se **negeneruje ručně**. Skládá se z `docs/*.md` a z komentářů
v `defaults/main.yml` (a `vars/*.yml`):

```bash
make        # nápověda
make doc    # přegeneruje README.md
make lint   # ansible-lint + yamllint
```

Pro `defaults/main.yml` a `vars/` platí:
- Komentáře v kódu jsou anglicky.
- Použij syntaxi popsanou v hlavičce souboru, nejjednodušší je zkopírovat
  existující blok proměnné.
- Dokumentace se píše do komentáře nad proměnnou. Ručně psané části README jsou
  v `docs/` (`00`–`02`, `70`–`80`).
- Plán podpory RHEL je v [TODO.md](TODO.md).


## Licence

[MIT](LICENSE)
