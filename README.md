# oai-amber

OAI's A-IoT programs from [nayreed/openairinterface5g](https://github.com/nayreed/openairinterface5g) (branch `aiot-rfsim`) with the Amber A-IoT simulator (`nayreed/Amber`, branch `dev`), in one image, so a Reader and its Tags always run the same OAI and Amber code.

| In `/opt/oai-amber/bin` | Is |
|:--|:--|
| `amber-reader`, `amber-tag` | an A-IoT Reader and an A-IoT device (Tag) over OAI's rfsimulator, Amber's MAC in embedded Python |
| `rfsim_hub` | the rfsimulator hub that joins the gNB or UE, the Reader, the Tags and the CW node |
| `libaiot_phy.so` | OAI's A-IoT PHY (TS 38.291), which Amber's Python also loads |
| `amber-compose` | writes a deployment from an Amber scenario |

Amber is in `/opt/amber` (its commit in `/opt/amber/AMBER_COMMIT`), the 5G cells a scenario can name in `/opt/oai-amber/etc/cells`.

Built and pushed by the fork's A-IoT CI (`.github/workflows/aiot-ci.yml`). `:latest` moves only after every test of a run has passed.

## Tags

| Tag | Is |
|:--|:--|
| `latest` | the newest pair that passed CI |
| `<oai>-<amber>` | an `aiot-rfsim` commit and an Amber commit, 8 characters each, e.g. `2de03a49-e726b9d9` |

```bash
docker pull ghcr.io/nayreed/oai-amber:latest
```

## Run

Amber alone, no 5G:

```bash
docker run --rm ghcr.io/nayreed/oai-amber:latest python3 -m amber.run --help
```

With the 5G network: the fork's `ci-scripts/yaml_files/5g_rfsimulator_aiot*` deployments, with `oai-gnb` and `oai-nr-ue`:

```bash
# in a checkout of the fork
REGISTRY=ghcr.io/nayreed/ TAG=latest AMBER_IMG=ghcr.io/nayreed/oai-amber:latest \
  docker/scripts/aiot_check_deployment.sh ci-scripts/yaml_files/5g_rfsimulator_aiot_t2_sa
```

It runs the deployment and checks it as CI does; each deployment's own `README.md` says what it shows.

## Related images

- [oai-gnb](https://github.com/nayreed/oai-gnb-image): the gNB
- [oai-nr-ue](https://github.com/nayreed/oai-nr-ue-image): the UE
