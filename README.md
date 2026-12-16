# Office building: a backup path for the second floor

Three floors share one service. A redundant inter-floor trunk must carry traffic after a broken distribution uplink without creating a layer-2 loop. Rapid PVST uses base priority 4096 on SW1 and 8192 on SW2.

**Observed outcome.** SW1 was root on all four VLANs. Disabling SW1 F0/22 changed SW3 G0/2 from alternate/blocked to root/forwarding; PC2 reached the service via SW2. Restoring the trunk brought back the original roles. All floors loaded the page after recovery and reopening.

[Cisco’s campus design guide](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/cisco-campus-lan-wlan-design-guide.html) describes access and distribution layers. This lab focuses on one redundant wiring-closet link.

## Reading the topology

![SW1 is the distribution root above SW2, SW3 and SW4. Their PCs use VLANs 10, 20 and 30. The server uses VLAN 40. The amber end of the SW2–SW3 backup link is intentional.](evidence/topology.png)

SW1 is the distribution root above SW2, SW3 and SW4. Their PCs use VLANs 10, 20 and 30. The server uses VLAN 40. The amber end of the SW2–SW3 backup link is intentional.

G = GigabitEthernet; F = FastEthernet. Hosts use F0. The address table describes the checked-in intent.

| Device | IPv4 interfaces (CIDR) | Gateway |
|---|---|---|
| R1 | G0/0.10 10.5.10.1/24; G0/0.20 10.5.20.1/24; G0/0.30 10.5.30.1/24; G0/0.40 10.5.40.1/24 | — |
| PC1 | F0 10.5.10.11/24 | 10.5.10.1 |
| PC2 | F0 10.5.20.11/24 | 10.5.20.1 |
| PC3 | F0 10.5.30.11/24 | 10.5.30.1 |
| SRV1 | F0 10.5.40.10/24 | 10.5.40.1 |

| Endpoint | Peer | Cable |
|---|---|---|
| R1 G0/0 | SW1 G0/1 | straight |
| SW2 F0/1 | PC1 F0 | straight |
| SW1 F0/21 | SW2 G0/1 | cross |
| SW3 F0/1 | PC2 F0 | straight |
| SW1 F0/22 | SW3 G0/1 | cross |
| SW4 F0/1 | PC3 F0 | straight |
| SW1 F0/23 | SW4 G0/1 | cross |
| SW2 G0/2 | SW3 G0/2 | cross |
| SW1 F0/1 | SRV1 F0 | straight |

## Rebuild offline

Use Python 3.11+, Git and [uv](https://docs.astral.sh/uv/guides/tools/). Run from this repository. The first build downloads the isolated Python 3.13 / Ansible Core 2.19.5 tool environment if needed. Python derives the address plan with strict IPv4 network arithmetic. Ansible writes a native PTBuilder plan on localhost. It never connects to simulated devices.

```sh
set -e
python3 lab.py build
before=$(sha256sum build/plan.json)
python3 lab.py build  # localhost recap: changed=0
test "$before" = "$(sha256sum build/plan.json)"
python3 lab.py check build/plan.json
python3 -m unittest -q test_lab
sha256sum build/plan.json lab.pkt
```

Compare both hashes with [the captured results](evidence/results.json). A failed build is not deployable. Editing `intent.json` changes the rendered design, not the included Packet Tracer snapshot; regenerate addresses in the probes if you renumber it.

## Replay in Packet Tracer

Use Packet Tracer 9.0.1.0858 with the [PTBuilder MCP](https://github.com/mats2208/mcp-packet-tracer). The blocks below show tool names and JSON arguments, not shell commands. To inspect the saved network, open `lab.pkt` in a dedicated session, run `pt_fast_forward {}` in Realtime and skip directly to the baseline probes. Do **not** reconfigure the saved network first.

1. Before building from scratch, check `pt_bridge_status`, `pt_query_topology`, `pt_project_metadata`, `pt_canvas_info` and the visible canvas. Use a dedicated blank project; preserve it with `pt_save_project` in a new directory, overwrite disabled. Never replace someone else's work. Deploy one lab at a time.
2. Set `plan_json` to the complete UTF-8 **string** read from `build/plan.json`. Pass that same argument to `pt_validate_plan`, then `pt_generate_configs` and finally `pt_live_deploy`. Stop on errors, rejected commands or mismatched counts (9 devices, 9 links). Advance time with `pt_fast_forward {}`. On failure correct the input and rebuild from the clean baseline, not a partial deployment.
3. Set up the services below only after a new deployment.

```text
pt_server_http {"device":"SRV1","enable":true,"pages":{"index.html":"<html><body>netlab-05-SRV1</body></html>"}}
```

4. Compare `pt_export_topology {}` with the port table, `pt_diff` with that same `plan_json`, and `pt_health_check {}` with the recorded checks. Ignore only the implicit power object and unnumbered layer-2 ports (including the physical router trunk; its tagged subinterfaces own the addresses). Expect no duplicate IPs or failed physical links.

### Baseline probes

```text
pt_read_vlans {"switch":"SW1"}
pt_cli {"device":"SW1","commands":["enable","show interfaces trunk"]}
pt_read_vlans {"switch":"SW2"}
pt_cli {"device":"SW2","commands":["enable","show interfaces trunk"]}
pt_read_vlans {"switch":"SW3"}
pt_cli {"device":"SW3","commands":["enable","show interfaces trunk"]}
pt_read_vlans {"switch":"SW4"}
pt_cli {"device":"SW4","commands":["enable","show interfaces trunk"]}
pt_read_stp {"switch":"SW1","vlans":[10,20,30,40]}
pt_cli {"device":"SW3","commands":["enable","show spanning-tree vlan 20"]}
pt_inspect_ports {"device":"SW1","only_linked":true}
pt_read_stp {"switch":"SW3","vlans":[10,20,30,40]}
pt_read_stp {"switch":"SW2","vlans":[10,20,30,40]}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.5.40.10"}
pt_web_browser {"device":"PC1","url":"http://10.5.40.10"}
pt_verify_connectivity {"from_device":"PC2","to_ip":"10.5.40.10"}
pt_web_browser {"device":"PC2","url":"http://10.5.40.10"}
pt_verify_connectivity {"from_device":"PC3","to_ip":"10.5.40.10"}
pt_web_browser {"device":"PC3","url":"http://10.5.40.10"}
```

Compare VLAN 20 root ports with `show spanning-tree vlan 20`, since the structured root reader does not report alternate roles. Expect SW3 path cost 19 normally and 23 via SW2. Pair each HTTP marker with a fresh ping and the port state: requesting an alternate URL for identical content can produce an inconclusive stale-page warning.

### Fail and recover

Run the fault commands below, advancing simulated time with `pt_fast_forward {}` after shutdown until the indicated state is visible. Use the recovery block even if a probe fails. Do not save during the outage.

```text
pt_cli {"device":"SW1","commands":["enable","configure terminal","interface FastEthernet0/22","shutdown","exit","end"]}
pt_cli {"device":"SW1","commands":["enable","show ip interface brief"]}
pt_read_stp {"switch":"SW1","vlans":[10,20,30,40]}
pt_read_stp {"switch":"SW2","vlans":[10,20,30,40]}
pt_read_stp {"switch":"SW3","vlans":[10,20,30,40]}
pt_cli {"device":"SW3","commands":["enable","show spanning-tree vlan 20"]}
pt_verify_connectivity {"from_device":"PC2","to_ip":"10.5.40.10"}
pt_web_browser {"device":"PC2","url":"http://10.5.40.10","timeout":4}
```

Restore in a finally block, advance time again and repeat the normal checks:

```text
pt_cli {"device":"SW1","commands":["enable","configure terminal","interface FastEthernet0/22","no shutdown","exit","end"]}
pt_cli {"device":"SW1","commands":["enable","show ip interface brief"]}
pt_read_vlans {"switch":"SW1"}
pt_cli {"device":"SW1","commands":["enable","show interfaces trunk"]}
pt_read_vlans {"switch":"SW2"}
pt_cli {"device":"SW2","commands":["enable","show interfaces trunk"]}
pt_read_vlans {"switch":"SW3"}
pt_cli {"device":"SW3","commands":["enable","show interfaces trunk"]}
pt_read_vlans {"switch":"SW4"}
pt_cli {"device":"SW4","commands":["enable","show interfaces trunk"]}
pt_read_stp {"switch":"SW1","vlans":[10,20,30,40]}
pt_read_stp {"switch":"SW2","vlans":[10,20,30,40]}
pt_read_stp {"switch":"SW3","vlans":[10,20,30,40]}
pt_cli {"device":"SW3","commands":["enable","show spanning-tree vlan 20"]}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.5.40.10"}
pt_web_browser {"device":"PC1","url":"http://10.5.40.10","timeout":4}
pt_verify_connectivity {"from_device":"PC2","to_ip":"10.5.40.10"}
pt_web_browser {"device":"PC2","url":"http://10.5.40.10","timeout":4}
pt_verify_connectivity {"from_device":"PC3","to_ip":"10.5.40.10"}
pt_web_browser {"device":"PC3","url":"http://10.5.40.10","timeout":4}
```

### Rebuild the editable diagram

The saved project already labels the three floors, root switch, planned interruption and alternate path. On a **fresh deployment only**, load [presentation.json](presentation.json). Pass its `description` to `pt_project_metadata`, then pass each object in `notes` directly to `pt_add_note` in order. Keep the HTML intact. These are editable explanations, not live indicators. Revise the labels if you change the plan.

Layout inspiration: [hierarchical campus design](https://github.com/dretcanu/enterprise-campus-network-design/blob/HEAD/diagrams/enterprise-topology.png).

### Persistence and scope

After all normal checks pass, call `pt_cli` with `commands=["enable","write memory"]` on R1, SW1, SW2, SW3, SW4. Require IOS confirmation. Save with `pt_save_project(filename="lab.pkt", directory=<new absolute directory>, overwrite=false)`, check its nonzero size, then `pt_open_project(path=<absolute saved file>)`. Advance time, repeat the inventory and normal probes without setup, and capture `pt_screenshot(filename="netlab-05-building-stp")`. Verify project identity before restoring the clean baseline.

[Evidence by phase](evidence/results.json) includes the observed HTTP bodies, control-plane readings and artifact hashes. A tool success flag alone is not an application test. This tests one trunk failure after convergence. It does not measure recovery time or protect against loss of SW1 or R1.
