# Cisco-Labs-using-Pnet
# PNETLab Networking Practicals

This repository contains **PNETLab (`.unl`)** lab topologies and configurations for practical networking experiments, covering VLANs and routing.

## Labs Included

| File | Description |
| :--- | :--- |
| `Cisco exp 01.unl` | Lab 1 (Connecting different networks using router) |
| `Cisco exp 02.unl` | Lab 2 (Creating vlan in switch) |
| `Cisco exp 03.unl` | Lab 3 (Inter Vlan connection using router on a stick method) |
| `Cisco exp 04.unl` | Lab 4 (Static routing) |
| `Cisco exp 05.unl` | Lab 5 (Dynamic Routing) |

## Prerequisites

Because `.unl` files only store the network topology and saved device configurations (not the OS images), you will need:

- **PNETLab** (running in VMware or a local VM)
- Required node images imported into PNETLab:
  - **Cisco vIOS Router / Switch** (`vios-adventerprisek9-m.SPA.156-1.T`)
  - **VPCS** (built-in)
  - **Linux Server (`linux-ttylinux`)** or Docker (for labs requiring an end-host/server)

## How to Import These Labs into PNETLab

1. **Download or clone this repository:**
   - Click **Code** → **Download ZIP**, or run:
     ```bash
     git clone <https://github.com/yashkashid25-26-eng/Cisco-Labs-using-Pnet/tree/main>
     ```
2. **Open the PNETLab web UI** in your browser (e.g., `http://<your-pnetlab-ip>`).
3. In the **Workspace**, click the **Import** icon (the arrow pointing *down* into a tray).
4. Select the `.unl` files you want to import and click **Upload**.
5. Click on any imported lab to open it, start the nodes, and begin practicing.

## Troubleshooting

- **Nodes won't start / missing image error:** Make sure your PNETLab VM has the matching QEMU images installed in `/opt/unetlab/addons/qemu/` and run:
  ```bash
  /opt/unetlab/wrappers/unl_wrapper -a fixpermissions
