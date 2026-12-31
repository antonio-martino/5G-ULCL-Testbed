# 5G-ULCL-Testbed

A 5G Standalone (SA) Core testbed implementing an **Uplink Classifier (ULCL)** architecture based on [OpenAirInterface (OAI)](https://openairinterface.org/) and VPP-based UPFs.

This project is adapted from the official OAI tutorial [`DEPLOY_SA5G_ULCL.md`](https://github.com/openairinterface/oai-cn5g-fed/blob/develop/docs/DEPLOY_SA5G_ULCL.md).

## Custom UPF-VPP Image

The User Plane Functions use a patched build of `oai-upf-vpp`:

- **Docker image:** [`antoniomartino22/upf-vpp-fix:qfi1-src`](https://hub.docker.com/r/antoniomartino22/upf-vpp-fix)
- **Source & fix details:** [`antonio-martino/upf-vpp-fix`](https://github.com/antonio-martino/upf-vpp-fix) (fixes a whitespace mismatch preventing `gtp_ext_hdr.patch` from applying during build, and sets `GTPU_QFI 1`).

## Repository Structure

```text
.
├── conf/                      # Configuration files for 5G Core NFs and UPFs
├── database/                  # Subscriber database initialization files
├── healthscripts/             # Container healthcheck scripts
├── policies/                  # PCC / ULCL policies
├── docker-compose-ulcl.yaml   # 5G Core ULCL deployment
└── docker-compose-ue.yaml     # UERANSIM (gNB + UE) emulation example
```

## Quick Start (Core + UERANSIM)

1. Start the 5G Core (ULCL):
   ```bash
   docker compose -f docker-compose-ulcl.yaml up -d
   ```

2. Start the UERANSIM emulation example (gNB + UE):
   ```bash
   docker compose -f docker-compose-ue.yaml up -d
   ```

## How It Works & Testing (ULCL Routing)

The Uplink Classifier (`upf-ulcl`) inspects uplink traffic from the UE and routes it selectively between two Data Networks (DNs) based on the destination IP:

- **Local (Edge) DN:** Traffic directed to **`172.31.6.161`** is steered to the local/edge Data Network (`oai-ext-dn-edge` / `mec-app`).
- **Central (Internet) DN:** All other destination IPs are forwarded to the central Data Network (`oai-ext-dn-internet`).

To verify the routing from the emulated UE, run a ping over the `uesimtun0` interface:

```bash
docker exec -it ueransim ping -I uesimtun0 <ip>
```

For example, test the local edge path with:

```bash
docker exec -it ueransim ping -I uesimtun0 172.31.6.161
```

## Connecting Different RANs

This 5G Core is RAN-agnostic and can be paired with any 3GPP-compliant SA gNB (software-emulated or hardware-based):

- **Emulation example:** Use the provided `docker-compose-ue.yaml` to run a portable **UERANSIM** setup.
- **Real hardware (e.g., OAIBox):** Update `GNB_IPV4_ADDRESS_FOR_NGU` in the configuration to match your gNB's N3/NGU interface IP address and start the Core with `docker-compose-ulcl.yaml`.

## Credits & License

- Original reference: [`OpenAirInterface\oai-cn5g-fed\DEPLOY_SA5G_ULCL.md`](https://github.com/openairinterface/oai-cn5g-fed/blob/develop/docs/DEPLOY_SA5G_ULCL.md)
- Intended for **study, testing, and research purposes only**.
- See [NOTICE.md](NOTICE.md), [MODIFICATIONS.md](MODIFICATIONS.md) and [licenses/](licenses/).
