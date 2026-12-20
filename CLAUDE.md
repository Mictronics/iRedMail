# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

iRedMail: a Bash installer that deploys a full mail server (Postfix, Dovecot, Amavisd, SpamAssassin, ClamAV, Roundcube, SOGo, iRedAdmin, Fail2ban, Netdata, ...) on RHEL-family, Debian/Ubuntu, FreeBSD and OpenBSD. There is no build, lint, or test suite; changes can only be verified by reading the scripts or by running the installer as root on a throwaway target machine. Never run `iRedMail.sh` on the dev machine.

Run on a target: `bash iRedMail.sh` (needs root and an FQDN hostname; `IREDMAIL_DEBUG=YES` for debug output).

## Architecture

`iRedMail.sh` is the single entry point. It sources everything in a fixed order, then runs steps sequentially:

1. `conf/global` (version `PROG_VERSION`, backend flags) and `conf/core` (shared helpers: `check_env`, `check_status_before_run`, `ECHO_*`, distro detection). Per-component variable files in `conf/<component>` are sourced next, in a specific order that later files depend on.
2. `pkgs/get_all.sh` downloads source tarballs and verifies them against `pkgs/pkgs*.sha256` (one file each for Linux, FreeBSD, OpenBSD).
3. `dialog/*.sh` collect user choices (backend, domain, passwords, optional components).
4. `functions/<component>.sh` define the `*_setup`/`*_config` functions, which are called through `check_status_before_run <fn>`. That wrapper records `status_<fn>='DONE'` in the status file so a re-run skips completed steps. New install steps must go through it.
5. `samples/<component>/` hold the config templates. Functions copy them to the system and substitute `PH_*` tokens with `perl -pi -e 's#PH_X#$ENV{X}#g'`. Nginx vhost snippets in `samples/nginx/templates/` come in path and `-subdomain` pairs (roundcube, sogo, iredadmin, netdata); edit both.

Distro differences are handled by `DISTRO`/`DISTRO_VERSION` branches inside the functions and conf files (`packages.sh` vs `packages_freebsd.sh`). Backends (OpenLDAP, MariaDB, PostgreSQL) are switched in `functions/backend.sh`.

`tools/` holds standalone admin scripts shipped to the installed server. `update/<version>/` holds manual upgrade scripts for existing installs; they are documented online and must not be run blindly.

## Release conventions

- Version bump: `PROG_VERSION` in `conf/global`, plus a new top entry in `ChangeLog`.
- Package upgrades (e.g. Roundcube, netdata): update the version in `conf/<component>`, the matching filenames and checksums in `pkgs/pkgs*.sha256`, and the ChangeLog.
- Security fixes to web server config usually need the same change in every Nginx template (e.g. `roundcube.tmpl` and `roundcube-subdomain.tmpl`) under `samples/nginx/templates/`.

## Open audit items

Found in a Dec 2026 audit and deliberately left unfixed: they can't be tested here or risk breaking installs. The grep-based audit was not exhaustive; Postfix/Dovecot/PHP/systemd templates under `samples/`, the Python tools and `update/` were not reviewed.

- Nginx `Content-Security-Policy` in `samples/nginx/conf-available/headers.conf` allows `'unsafe-inline' 'unsafe-eval'` (probably needed by Roundcube/SOGo; test in a browser before tightening).
- iRedAdmin and Adminer Nginx templates ship with `allow`/`deny` access control commented out.
- `RANDOM_STRING` (`conf/global`) returns base64 (`+/=`) on FreeBSD but alphanumeric elsewhere; the value ends up in SQL, `settings.py` and perl substitutions.
- Passwords are echoed unquoted into `settings.py` (`functions/iredadmin.sh`); a `'` in the value breaks it.
- `eval` of package-manager commands in `conf/core`, `functions/packages.sh`, `functions/cleanup.sh` (inputs are internal).
- OpenBSD has no ClamAV socket override in `conf/clamav`, so it falls back to `/tmp/clamd.socket`.
- iRedAdmin local privilege escalation: uWSGI listens on `127.0.0.1:7791` and the app tree is owned by `iredadmin` while root cron runs scripts from it (`functions/iredadmin.sh`, `conf/iredadmin`). Upstream PR #318 (Unix socket, root-owned tree) was reviewed and deliberately skipped, left to upstream. Open concerns: nothing creates `/var/run/iredadmin`, uid/gid and `chown-socket` need a root-started master, SELinux is not handled. The live server is still exposed.
- Root DB password is briefly visible in `ps` during `mysqladmin password` and the FreeBSD-jail `mysql -e UPDATE` (`functions/mysql.sh`); fixing it means sending the SQL via stdin.

## Live-server note

The maintainer's live server runs an older install whose Roundcube is mounted at `/mxchg/` (not `/mail/`) from `/opt/www/roundcubemail`. Its Nginx templates in `/etc/nginx/templates/` are not updated by repo changes. After the Nginx security fix (static.php served via PHP, `composer\..*` deny rule) the live copy was patched by hand and verified (`composer.json`, `composer.lock`, `static.php/composer.json` return 403). Re-check those two spots if the templates there are ever overwritten.
