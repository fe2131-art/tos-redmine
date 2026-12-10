# Redmine for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Redmine](https://github.com/redmine/redmine)
— project management with issues, Gantt charts,
wiki and time tracking — for TerraMaster NAS
devices running TOS 7.0+.

Single container with embedded SQLite in the app
data folder; no external database is needed. No
fixed credential is packaged: a random admin
password is generated on first start and saved as
`db/initial-admin-password.txt` in the data
folder; log in as `admin` and change it when
asked. Default data loads in English. Packaged
from the official Docker Hub image,
`redmine:7.0.4-alpine` (amd64 + arm64).

## License

Redmine is released under the
**GPL-2.0-or-later** license; see
`upstream-LICENSE.txt`.

## First run

WARNING: the web interface is plain HTTP, so use
it only on a trusted LAN and never expose it to
the internet. The first download is about 234 MB.

## Package contents

The submitted package
(`redmine-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `redmine-fe2131art.lang`
and `redmine-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
