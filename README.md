<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nayreed/oai-amber-image/main/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/nayreed/oai-amber-image/main/assets/banner-light.svg" alt="oai-amber: battery-free Ambient IoT devices on real waveforms" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://www.3gpp.org/dynareport/38291.htm"><img src="https://img.shields.io/badge/3GPP-Rel--19%20Ambient%20IoT-b7791f?style=flat-square" alt="3GPP Rel-19 Ambient IoT"></a>
  <a href="https://www.3gpp.org/dynareport/38291.htm"><img src="https://img.shields.io/badge/TS%2038.291-V19.3.0-b7791f?style=flat-square" alt="TS 38.291 V19.3.0"></a>
  <a href="https://www.3gpp.org/dynareport/38391.htm"><img src="https://img.shields.io/badge/TS%2038.391-V19.4.0-b7791f?style=flat-square" alt="TS 38.391 V19.4.0"></a>
  <a href="https://github.com/mrnmir/Amber"><img src="https://img.shields.io/badge/simulator-Amber-b7791f?style=flat-square" alt="Amber"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/ghcr.io-nayreed%2Foai--amber-24292f?style=flat-square&logo=docker&logoColor=white" alt="ghcr.io/nayreed/oai-amber">
  <img src="https://img.shields.io/badge/platform-linux%2Famd64%20(AVX2)-24292f?style=flat-square" alt="linux/amd64 with AVX2">
  <img src="https://img.shields.io/badge/python-3.12-24292f?style=flat-square&logo=python&logoColor=white" alt="Python 3.12">
  <img src="https://img.shields.io/badge/license-CSSL%20v1.0%20%2B%20BSD--3--Clause-24292f?style=flat-square" alt="Licenses: CSSL v1.0 and BSD-3-Clause">
</p>

**oai-amber** is the device side of a 3GPP Rel-19 Ambient IoT (A-IoT) network in one image. It runs battery-free
A-IoT devices (Tags) that harvest energy, decode a Reader's commands and answer by backscatter, and everything around
them: a carrier-wave node, a standalone Reader, the shared air and a sink for the Tag data. Point it at
[`oai-gnb`](https://github.com/nayreed/oai-gnb-image) or [`oai-nr-ue`](https://github.com/nayreed/oai-nr-ue-image)
and their Reader reads these Tags inside a live 5G cell. Or run it on its own, with no 5G at all.

It combines [Amber](https://github.com/mrnmir/Amber), a discrete-event simulator of A-IoT networks developed at Uppsala
University, with OpenAirInterface's A-IoT physical layer and MAC. Every Tag and Reader exchanges **real IQ samples**:
TS 38.291 waveforms at 5.76 Msps, decoded by real receivers. There is no mode in which a formula decides what is
received.

> [!NOTE]
> This is not an official OpenAirInterface image. It is built from `nayreed/openairinterface5g` (branch `aiot-rfsim`),
> a fork of [Duranta OpenAirInterface](https://github.com/duranta-project/openairinterface5g), with Amber's
> `nayreed/Amber` fork (branch `dev`).

## Why oai-amber

- **Real waveforms, real collisions.** Tags reflect the carrier; their D2R frames are added up with the Reader's own
  carrier leak and phase noise, and the Reader searches the sum. Two Tags on the same occasion really collide, and
  SIC really recovers some of them.
- **Battery-free means energy-limited.** Each Tag harvests into a capacitor and only listens and answers while it has
  the energy, so a Tag far from the carrier stays silent, just as it would in the field.
- **One scenario, every way to run it.** `python3 -m amber.run` simulates a scenario on one machine. `amber-compose`
  turns the same scenario into a docker compose deployment, every Tag a container, alone or in the air of a 5G cell.
  A seeded scenario's Reader and Tags over rfsim write the same result files as `amber.run`, byte for byte.
- **Five Reader protocols** on the TS 38.391 MAC, from simple broadcast to EPC Gen2's Q algorithm.
- **Rel-19 devices, and what comes next.** Device 1 by default, the device Rel-19 specifies; Device 2a, the
  amplifying device of the TR 38.769 study, as an option.
- **Tested before it is tagged.** `:latest` moves only after a full CI run: Amber's and `amber-compose`'s unit tests,
  lint, import layering and at least 90% coverage, Amber over `rfsim_hub`, and two end-to-end 5G deployments.

## Quick start

Run a demo with nothing but Docker. Three Tags, read with the `broadcast` protocol, for 20 simulated seconds:

```bash
docker run --rm -v "$PWD/out:/out" ghcr.io/nayreed/oai-amber:latest \
  python3 -m amber.run /opt/amber/demo_experiments/broadcast/broadcast.toml /out
```

```text
/opt/amber/demo_experiments/broadcast/broadcast.toml: protocol broadcast, 3 Tags, 20.001 s, seed 581287459
  sent=153 decoded=141 collided=26 msg1=163 DER=7.84% throughput=7.05 pkt/s
```

It takes about a minute. A scenario without a seed draws a new one each run, so your numbers differ. `out/` now holds
what happened: `reader_tx.csv` (every R2D the Reader sent), `reader_rx.csv` (every D2R it decoded, with its RSSI, and
every collision) and `tag<id>_tx.csv` and `tag<id>_rx.csv` for each Tag.

Every protocol has a demo in `/opt/amber/demo_experiments`:

| Protocol | Demo | What it is |
|:--|:--|:--|
| `broadcast` | `broadcast/broadcast.toml`, `broadcast_sic.toml` | page everyone, answer everyone heard; the second with SIC |
| `unicast` | `unicast/unicast.toml` | round-robin polling, one Tag at a time, no contention |
| `registration` | `registration/registration.toml` | Tags join once, then the Reader polls each by its AS ID |
| `adaptive_aloha` | `adaptive_aloha/adaptive_aloha.toml` | framed ALOHA whose number of access occasions follows the load |
| `gen2_q` | `gen2_q/gen2_q.toml` | EPC Gen2's Q algorithm, adapting after every access occasion |

## With 5G

A scenario's `[network]` table says where the A-IoT link runs: the 5G cell sharing the air (`cell = "n8-25prb"` or
`"n28-25prb"`), who sends the R2D, who receives the D2R, who sends the carrier, and whether a UE forwards what it reads.
`amber-compose` writes the whole deployment from it: the compose file, the hub's configuration and the cell's gNB and
UE configurations:

```bash
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD:/deployment" ghcr.io/nayreed/oai-amber:latest \
  amber-compose --image ghcr.io/nayreed/oai-amber:latest /deployment/scenario.toml /deployment
REGISTRY=ghcr.io/nayreed/ TAG=latest docker compose up -d
```

The hub waits for every node, then starts the mix; the Reader and the Tags stop after the scenario's simulated time.
Then summarize what they wrote:

```bash
docker run --rm -v "$(basename "$PWD")_amber.out:/out" ghcr.io/nayreed/oai-amber:latest \
  python3 -m amber.results summary <simulated ms> /out
```

On 2026-11-27, with the reference scenario of the fork's `5g_rfsimulator_aiot` (four Tags beside an n8 cell), the
Reader decoded 164 of the 188 D2R the Tags sent while the UE pinged through the cell with no loss.

It checks what it writes: it refuses PRBs outside the gNB's blacklists and placements that would overload a receiver.
A scenario that spreads its nodes over several machines gets one compose file per machine.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nayreed/oai-amber-image/main/assets/overview-dark.svg">
    <img src="https://raw.githubusercontent.com/nayreed/oai-amber-image/main/assets/overview-light.svg" alt="An A-IoT deployment: rfsim_hub, Tags, a CW node, amber-reader and amber.sink from oai-amber, the gNB from oai-gnb, the UE from oai-nr-ue, and OAI's 5G core" width="100%">
  </picture>
</p>

## What is inside

| In `/opt/oai-amber/bin` | What it does |
|:--|:--|
| `amber-tag` | one A-IoT device of the scenario: its energy harvesting, its TS 38.391 MAC and its PHY |
| `amber-reader` | a Reader of its own, with no 5G cell; or, with `--amber.role carrier`, the CW node |
| `rfsim_hub` | the shared air: every node connects to it, and it adds their IQ samples up as each would hear the others |
| `amber-compose` | writes a deployment from a scenario |
| `libaiot_phy.so` | OAI's A-IoT PHY (TS 38.291) and MAC (TS 38.391), which Amber and the programs load |

`python3 -m amber.sink` receives the Tag data a Reader forwards and writes `tag_data.csv`. Amber itself is in
`/opt/amber`, its commit in `/opt/amber/AMBER_COMMIT`, and the 5G cells a scenario can name in
`/opt/oai-amber/etc/cells`.

## Status

| Deployment | Status |
|:--|:--|
| Topology 1: the gNB reads the Tags, a CW node in time-division with its R2D | ![Rel-19 reference](https://img.shields.io/badge/Rel--19-reference-2da44e?style=flat-square) D1T1-B |
| Topology 2: a UE reads the Tags and forwards their data | ![Rel-20 experimental](https://img.shields.io/badge/Rel--20-experimental-bf8700?style=flat-square) D2T2-B |
| Device 2a, with the large frequency shift | ![study case](https://img.shields.io/badge/TR%2038.769-study%20case-8250df?style=flat-square) |
| Topology 3: the Reader split between the gNB and a UE | ![not specified](https://img.shields.io/badge/3GPP-not%20specified-6e7781?style=flat-square) TR 38.848 §4.2.1.3 only |
| Topology 4: a Reader with no base station (`amber.run`, `amber-reader`) | ![simulator only](https://img.shields.io/badge/simulator-only-6e7781?style=flat-square) TR 38.848 §4.2.1.4 only |

## Tags

| Tag | Is |
|:--|:--|
| `latest` | the newest pair that passed CI |
| `<oai>-<amber>` | one `aiot-rfsim` commit and one Amber commit, 8 characters each, e.g. `2de03a49-e726b9d9`: pin this for reproducible runs |

With `oai-gnb` and `oai-nr-ue`, use the tag whose first half is theirs.

## Image details

| | |
|:--|:--|
| Platform | `linux/amd64`, any x86-64 CPU with AVX2 (built for `-march=haswell`, GFNI off) |
| Base | Ubuntu 24.04, Python 3.12 with SimPy, NumPy and pandas |
| Size | about 110 MB compressed |
| Environment | `PYTHONPATH=/opt/amber:/opt/oai-amber/python`, `AMBER_AIOT_LIB=/opt/oai-amber/bin/libaiot_phy.so` |
| Labels | `org.opencontainers.image.revision` is the OAI commit, `amber.revision` the Amber commit |

## Related images

| Image | What it adds |
|:--|:--|
| [`ghcr.io/nayreed/oai-gnb`](https://github.com/nayreed/oai-gnb-image) | the gNB as the Reader (topology 1) |
| [`ghcr.io/nayreed/oai-nr-ue`](https://github.com/nayreed/oai-nr-ue-image) | the UE as the Reader (topology 2) |
| [`oaisoftwarealliance/oai-amf`, `oai-smf`, `oai-upf`](https://hub.docker.com/u/oaisoftwarealliance) | OAI's 5G core, for a UE Reader whose Tag data goes over its PDU session |

## Documentation

Amber's own guide is `/opt/amber/README.md`, and its upstream is [mrnmir/Amber](https://github.com/mrnmir/Amber). In
the OAI fork (`nayreed/openairinterface5g`, branch `aiot-rfsim`, access on request): `openair2/AMBER/README.md` (the
programs), `radio/rfsimulator/hub/README.md` (the hub) and `ci-scripts/yaml_files/5g_rfsimulator_aiot*/README.md`
(every deployment, with its scenario, status and limits).

## License

OpenAirInterface's programs and library are distributed under the
[Collaborative Standards Software License v1.0](https://github.com/duranta-project/openairinterface5g/blob/develop/LICENSE)
(CSSL); see its [NOTICE](https://github.com/duranta-project/openairinterface5g/blob/develop/NOTICE). Amber is distributed
under the BSD 3-Clause License, in `/opt/amber/LICENSE`. The image also contains Ubuntu packages, Python packages and
other third-party software under their own licenses. You are responsible for complying with all of them when you use,
change or redistribute the image.

OpenAirInterface and Duranta are the names of their owners. This image is not affiliated with or endorsed by the
OpenAirInterface Software Alliance or LF Networking.
