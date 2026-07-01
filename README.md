# ansible-role-borgmatic

Generates [borgmatic](https://torsion.org/borgmatic/) configuration files for
one or more profiles, using merged default/host variables, and optionally
manages systemd services and timers that can run borgmatic on a schedule.

## What this role does

This role works off two hashes, `borgmatic` which is intended to be in a host
variable, and `borgmatic_defaults` which is intended to be in a group
variable. `borgmatic` defines the profiles that will be rolled out to the
individual host, while `borgmatic_defaults` provides defaults for each
profile.

Settings in `borgmatic_defaults` get overridden by the respective setting in
`borgmatic` which the exception of `patterns`, which is an additive merge. The
resulting borgmatic profile configuration is written to
`/etc/borgmatic/<profile.yaml>`.

The `systemd_timer` value of a profile is not written to the borgmatic
profile, but is instead used to generate systemd service and timer units to
run the respective action on this profile on a schedule.

## Current limitations

For all those limitations, patches are appreciated.

- Installing borgmatic is currently limited to apt-based distribution.
  Testing is done on Debian.
- The role expects the backup repositories (local paths, remote SSH
  targets, cloud backends), to be already created, initialized and reachable.
- Encryption passphrases / `BORG_PASSPHRASE` outside of whatever you
  put directly into the per-profile YAML are not yet supported.
- The `borgmatic.timer` unit that comes with the borgmatic package in
  Debian is unconditionally disabled.
- The mode on the /etc/borgmatic directory is hardcoded to 0700
- The path to /etc/borgmatic is hardcoded.
- The mode of the files written to systemd/system is hardcoded.
- The path to the directory for the systemd units is hardcoded to
  /etc/systemd/system.
- Too many parameters in the borgmatic.service.j2 are hardcoded.

## Role Variables

All variables live in [`defaults/main.yml`](defaults/main.yml).

| Variable | Default | Description |
|---|---|---|
| `borgmatic_defaults` | `{}` | Dict of profile name → default profile config, shared across hosts. **A profile defined here but not in `borgmatic` is ignored entirely**. A pool of defaults. Typically set in group_vars.|
| `borgmatic` | `{}` | Dict of profile name → profile config. **This is the authoritative list of profiles to manage on this host.** Each key here causes a config file and (if it defines `systemd_timer`) timers to be generated. Matching defaults from `borgmatic_defaults` are merged in underneath. Typically set in host_vars. |
| `borgmatic_binary_path` | `/usr/bin/borgmatic` | Path to the borgmatic binary. Override for pipx/venv installs. |
| `borgmatic_config_mode` | `"0600"` | File mode for generated `/etc/borgmatic/<profile>.yaml` files. |
| `borgmatic_config_owner` | `root` | Owner of `/etc/borgmatic` and the generated config files. |
| `borgmatic_config_group` | `root` | Group of `/etc/borgmatic` and the generated config files. |
| `borgmatic_timers_enabled` | `true` | Global Kill Switch for generated timers, `false` overriding the timer-specific `enabled` field. |
| `borgmatic_flock_timeout` | `3600` | Default seconds passed to `flock --timeout` in generated services. |
| `borgmatic_verbosity` | `-2` | Default passed to `borgmatic --verbosity`. |
| `borgmatic_syslog_verbosity` | `1` | Default passed to `borgmatic --syslog-verbosity`. |
| `borgmatic_debug` | `false` | If `true`, prints each profile's fully-merged configuration (including `systemd_timer`) via debug output during the run.  |

### Profile shape

`borgmatic_defaults` and `borgmatic` are both dicts keyed by **profile name**.
Think of `borgmatic_defaults` as a pool of shared defaults that `borgmatic`
opts into per key, not as a second source of profiles in its own right.

The profile structure resembles the actual borgmatic yaml profile format.
Keys that borgmatic does not expect (which are used for other parts of this
role) are removed.

```yaml
borgmatic_defaults:
  home:
    source_directories: ["/home"]
    patterns:
      - "- /home/*/.cache"
      - "- /home/*/Downloads"
    systemd_timer:
      - name: "borgmatic-create"
        action: "create"
        on_calendar: "daily 00:00"
        randomized_delay_sec: "3h"
      - name: "borgmatic-prune-check"
        action:
          - "prune"
          - "check"
        on_calendar: "weekly"
        randomized_delay_sec: "6d"

borgmatic:
  home:
    repositories:
      - path: "ssh://backup-host/./{{ansible_hostname}}/home"
```

This produces `/etc/borgmatic/home.yaml` with `patterns` containing both the
defaults and host entries, and two systemd timers:
`borgmatic-create@home.timer` and `borgmatic-prune-check@home.timer`.

#### `systemd_timer`

`systemd_timer` in each profile is a **list** of timer entries (not a dict).
Each entry:

| Key | Required | Default | Description |
|---|---|---|---|
| `name` | yes | — | Identifies this timer entry, and doubles as the systemd template unit base name (without `@<profile>.service`). One `<name>@.service` is generated per distinct `name`, shared across every profile/timer entry that uses it. |
| `action` | no | `[]` | A single flag string (e.g. `"create"`) or a list of flags (e.g. `["prune", "check"]`) passed to borgmatic in the generated service for this name. |
| `on_calendar` | yes | — | A systemd `OnCalendar=` expression. |
| `randomized_delay_sec` | no | `"0"` | Passed through to `RandomizedDelaySec=`. |
| `enabled` | no | `true` | If `false`, this specific timer is written but left stopped/disabled. |
| `flock_timeout` | no | `borgmatic_flock_timeout` (`3600`) | Seconds passed to `flock --timeout` in the generated service. |
| `verbosity` | no | `borgmatic_verbosity` (`-2`) | Passed to `borgmatic --verbosity` in the generated service. |
| `syslog_verbosity` | no | `borgmatic_syslog_verbosity` (`1`) | Passed to `borgmatic --syslog-verbosity` in the generated service. |

A profile with no `systemd_timer` key gets a config file written but no
timers — useful for profiles you only ever run manually.

`systemd_timer` is role-internal scheduling metadata and is not written
into the generated `/etc/borgmatic/<profile>.yaml`.

## Testing

A Molecule scenario lives in `molecule/default/`, using the `podman` driver
against a systemd-capable Debian 13 container
(`geerlingguy/docker-debian13-ansible`).  It exercises: host-gating (a
`borgmatic_defaults`-only profile is never written), merge/override-by-name
semantics, service deduplication across profiles sharing a timer `name`,
per-entry `enabled`, and default `flock_timeout`/`verbosity` values. A stub
`/usr/local/bin/borgmatic` script is installed in `prepare.yml` so the role's
systemd integration can be tested without a real borgmatic install or backup
target.

```sh
cd borgmatic
molecule test
```

Requires `molecule`, `molecule-plugins[podman]`, and a working Podman
installation with cgroup v2 + systemd support on the host running the tests.

## Copyright/License

Copyright (C) 2026 Marc Haber <mh+ansible-roles@incluesion.de>

I am a Freelance Consultant working mainly on Debian/GNU Linux, Full Stack
Infrastructure and Networking. See https://www.incluesion.de/ for more
information.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

