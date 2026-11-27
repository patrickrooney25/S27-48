## ECE 4805/4806 Major Design Experience (MDE)
**Group:** S27-48  
**Project Name:** Resilient Mesh Network Testbed for Mobile/Ad-Hoc Nodes  
**Sponsor:** Idaho National Labs (INL)  

## Team and Stakeholders

**Senior Design Team Members**  
* Alex Boulay: Project Lead and Testing
* Alex Parlow: Networking, Research, Physical Nodes
* Archer Snell: Physical Nodes and Hardware
* Camden Lippy: Budgeting and Testing
* Patrick Rooney: Scheduling, Frontend, Virtual Nodes
* Quentin Tran: Documentation

**Sponsor and Mentor**
* INL: Nicholas Kaminski, April Augustine
* Faculty Mentor: Dr. Joe Adams

---

## Project Overview

Swarm operations using Unmanned Aerial Vehicles (UAVs) in infrastructure-light or disaster environments rely on resilient mobile ad-hoc networks (MANETs). As nodes move, join, or abruptly drop due to power failure, jamming, or physical loss, the network must automatically detect topology changes and reroute traffic.

This project implements a hybrid physical/virtual ground-based testbed that emulates UAV swarm connectivity challenges without requiring flight. The system combines physical Raspberry Pi mobile nodes with software-emulated virtual nodes running inside Linux network namespaces, evaluating mesh protocol self-healing and measuring reconvergence metrics.

---

## System Architecture

The testbed consists of three primary subsystems:

1. **Physical Mesh Subsystem:** 4 battery-powered mobile ground carriers housing Raspberry Pi 3B+ nodes. Each node runs `batman-adv` with the BATMAN_V routing algorithm (OSI Layer 2) over an 802.11s mesh on 5 GHz, using an external Alfa AWUS036ACM USB adapter (wlan1). The onboard 2.4 GHz Wi-Fi (`wlan0`) joins the control network.

2. **Virtual Mesh Subsystem:** A Linux Emulation Host running up to 6 virtual nodes isolated inside network namespaces (`ip netns`). Virtual nodes execute independent `batman-adv` (BATMAN_V) kernel instances connected via virtual Ethernet (`veth`) pairs, with link degradation managed by a dynamic Python `tc netem` orchestrator.

3. **Out-of-Band Control & Dashboard:** An isolated secondary network channel used by a central Test Controller to inject fault scenarios, collect telemetry timestamps without riding the mesh under test, and render a live remote topology map. The dashboard is served by a FastAPI app (`virtual-mesh/api/mesh_api.py`).

## Connecting the virtual and physical sides


Two Linux bridges on the emulation host link the virtual nodes to the physical mesh:

* **Control bridge (`br-ctrl`, 10.10.0.1/24):** carries API and control traffic. Each vnode has a ctl0 interface on it. In the full setup it is connected to an Ethernet switch and access points so mobile nodes stay reachable.
* **Data bridge (`br-mesh`, layer 2 only, no IP):** carries regular mesh traffic. Two gateway vnodes (vnode1 and vnode4) attach to it, and in the full setup two physical gateway Pis are each cabled to a separate host Ethernet port on it, so virtual nodes reach the physical mesh through more than one physical node. "Gateway" is only a label; these nodes do not route IP.

The two gateway Pis are emulated with `pnode1` and `pnode2` network namespaces. This is meant for unavailability of physical hardware.

## License and Open Data
This project is open-source. All data, code, and project artifacts contain no proprietary or classified information in accordance with Virginia Tech MDE and INL policies.

## Running The Program

### Prerequisites
* Linux machine running Ubuntu (or Debian)
* A kernel with `batman-adv` and **BATMAN_V support**. Check with `grep BATMAN_V /boot/config-$(uname -r)`. Stock Ubuntu kernels may show `# CONFIG_BATMAN_ADV_BATMAN_V is not set`; if so, build the module as described in the virtual mesh setup guide (see Documentation below).
* `batctl`, `iproute2`, and Python 3.10+ installed

If on Windows WSL/VM, ensure proper Linux kernel modules are available before executing scripts.

```bash
# 0. (Optional) Clear leftovers from a previous run
sudo bash virtual-mesh/scripts/teardown_namespaces.sh

# 1. Load the batman-adv kernel module
sudo modprobe batman-adv

# 2. Set up virtual namespaces, veth pairs, and the control and data bridges
sudo bash virtual-mesh/scripts/setup_namespaces.sh

# 3. Bind batman-adv (BATMAN_V) inside namespaces
sudo bash virtual-mesh/scripts/enable_batman.sh

# 4. Create the emulated gateway Pis (pnode1, pnode2) and join them to the mesh
sudo bash virtual-mesh/scripts/setup_pnodes.sh

# 5. Verify the mesh (wait about 30 seconds first). Expect 7 other originators from vnode1.
sudo ip netns exec vnode1 batctl o

# 6. Test Layer 2 ping across the mesh.
# Replace the MAC below with an originator MAC copied from the step 5 output.
sudo ip netns exec vnode1 batctl ping 5a:39:9d:67:4b:74

# 7. (Optional) Launch the dynamic link orchestrator
python3 virtual-mesh/orchestrator/orchestrator.py