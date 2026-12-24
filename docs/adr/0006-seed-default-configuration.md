# Seed default configuration files on a fresh instance

ADR 0002 seeded only `custom_components` and left `configuration.yaml` to Home
Assistant. The Woowtech counterpart (`WOOWTECH/woowtech_ha_multi_ha_core`) has
always seeded four default files from `_seed/config_defaults/`. Before the first
apporo shipping backup (machine 11, WOOW addon pipeline unattended-pipeline/388,
decision Q573) the two repositories are brought to parity, so an apporo instance
starts from the same files a Woowtech instance does.

From 2.4.5, `apporo_seed.sh` copies `configuration.yaml`, `automations.yaml`,
`scenes.yaml` and `scripts.yaml` from `/opt/apporo_seed/config_defaults/` into
`/config`, after the custom components, but only when `/config/configuration.yaml`
does not exist yet. Even then a file that already exists is not overwritten.

The seeded `configuration.yaml` is the Woowtech one with the brand name changed:
`default_config:` plus the three `!include` lines. It has no `woow_zha_quirks:`
key (ADR 0002, ADR 0005) and no `homeassistant:` block, so name, language, time
zone and units come from onboarding.

## Consequences

- Instances that already have a `configuration.yaml` see no change: the files are
  written once, on the first boot of an empty config folder.
- Compared with the file Home Assistant writes itself, the seeded one has no
  `frontend: themes:` include; the add-on ships no themes, so nothing is lost.
  Home Assistant also no longer writes its sample `secrets.yaml` on such an
  instance, the same as on the Woowtech add-on.
- `_seed/config_defaults/` is part of the canonical seed: `scripts/sync-seed.sh`
  copies it into each add-on's `rootfs/opt/apporo_seed/`.
