<div align="center">

<img width="160" alt="Arx" src="assets/logo.png">

### Arx — the evolution of Arc

A DSM 7.x loader for x86-64, set up from your browser.<br>
Arc's logic, a small modern system underneath, and nothing to type.

<a href="https://github.com/AuxXxilium/arx/releases/latest"><img alt="Download" src="https://img.shields.io/badge/download-red?style=for-the-badge&label=latest&color=%23FF0000"></a>
<a href="https://xpenology.tech/documentation"><img alt="Documentation" src="https://img.shields.io/badge/read_first-blue?style=for-the-badge&label=documentation&color=%230066CC"></a>
<a href="https://ndesk.xpenology.tech"><img alt="nDesk" src="https://img.shields.io/badge/ndesk-0D9488?style=for-the-badge&label=chat&color=%230D9488"></a>

</div>

---

> [!IMPORTANT]
> * Arx and DSM are **independent** from each other — Arx is a boot helper for DSM.
> * **Commercial use is not permitted and strictly forbidden.**
> * DSM and all parts of it are under copyright / ownership by Synology Inc. Arx ships none of it.
> * The loader is free and will stay free forever. If you paid a suspicious person for it, I can't help you — I'm not connected to them.

---

## ✨ What Arx does

Arx turns an x86-64 PC, mini-PC or VM into a DSM 7.4 machine. You write it to a small disk, boot from it, and do the rest in a browser.

* **Setup in the browser** — a wizard with Back and Next, in plain words; the screen on the machine tells you which address to open
* **Arc at its core** — the same proven setup and build logic as the Arc Loader
* **Picks the right add-ons for you** — recognises whether it runs in a virtual machine or on real hardware, and what disks it has, and chooses to match
* **Ready-made identity** — serial number and network addresses are generated for your model, nothing to type in; your own are possible too
* **Model picker that knows your hardware** — recommends the models that fit your computer best and says why; a hardware check compares every device with DSM's drivers
* **Hardware fixes** — optional fixes for CPU, memory, power saving, network and graphics, each a simple on/off switch
* **Network at a glance** — every connection with the address it has now; a static address for any of them in advanced mode, used by Arx and DSM alike
* **Format Disks** — wipe disks that held another system before installing DSM; the loader disk is never offered *(advanced mode)*
* **Starts DSM by itself** — once set up, switching the computer on goes straight into DSM
* **Updates itself** — with one click, or from a downloaded file when there is no internet, and goes back to the previous version in one step
* **Works offline** — everything it needs is on the loader disk; the one file it downloads can also be fetched on another computer and uploaded

---

## 🧭 How it works

1. **Write Arx to a small disk** and start the computer from it.
2. **Open the address** the screen shows in a browser on any other device.
3. **Choose a model** and the DSM version, check the extras and the network, and press **Build Loader**. Arx prepares everything DSM needs to start on this computer.
4. **Press Start DSM.** DSM's own installer opens, where you install DSM as on any Synology.

From then on, switching the computer on starts DSM directly. To change a setting or update Arx, choose **Arx config** in the boot menu.

---

## 🔑 Signing in

The screen on the machine shows the address to open, `http://<address>:7080`. Sign in as **root** with the password **arx**.

Change the password in the account menu at the top right, under **Change password**. It is the same password for the screen attached to the computer.

---

## 🥾 Boot menu

| Entry | What it does |
| :-- | :-- |
| `Arx DSM` | The normal start once the loader is built: starts DSM. If DSM updated itself since the last build, Arx patches the update's own boot files first. If it can't start DSM, Arx stays up and says why. |
| `Arx DSM reinstall` | Starts DSM's installer, so the same DSM can be installed again over a broken one. Arc Control's restart into reinstall mode lands here. |
| `Arx DSM recovery` | Starts DSM's installer with a recovery system: DSM's system partition mounted, a root terminal and a file server, to repair a DSM that no longer starts. Arc Control's restart into recovery lands here. |
| `Arx config` | Opens Arx itself, to change settings, update or build again. |
| `Arx rebuild` | Builds the loader again, then starts DSM. Appears when Arc Control's *Restart to Rebuild Mode* asks for it, and after an update. |
| `Arx update` | Installs the newest Arx release, builds the loader and starts DSM, without opening the loader page. Appears only when asked for: a reboot into update from DSM, or the Docker image with `AUTO_UPDATE=1`. |
| `Back to the previous version` | Undoes the last update of Arx or its dependencies. Appears once an update has kept a previous version. |
| `Arx config (verbose)` | `Arx config` with all kernel messages, for a start that never reaches the browser page. |
| `RAM test (Memtest86+)` | Checks the computer's memory. |
| `UEFI Firmware Settings` | Opens the computer's setup screen, on computers that start in UEFI mode. |
| `Reboot` / `Power off` | |

---

## 🌐 Network

* **Network** lists every connection with the address, gateway and DNS server it has right now.
* Every connection gets its address by DHCP. In advanced mode each one can have a **static address** instead:
  * **Save** keeps it for the next start of Arx and DSM
  * **Apply now** also switches Arx to it straight away — open the new address if the page stops answering
* A static address belongs to the network card, not to a name like eth0, so it follows the card.
* Each connection keeps the number it had at the first setup, in Arx and in DSM: eth0 in Arx is eth0 in DSM. Change the order under **Extras → Order**.
* **No address at all?** The screen on the machine has a small menu: retry the network, set a static address (the same setting as in the browser), show the boot log, or reboot.

---

## 🛠️ Advanced mode

Switch on **Advanced mode** in the account menu, or click the mode in the header. It adds:

* **Network** — static addresses, see above
* **Extras** — the command line, and under Hardware fixes the CPU frequency scaling, when the `cpufreqscaling` add-on is selected
* **DSM Tools** — for an installed DSM: reset a user's password, add a user, put DSM's network back to DHCP, allow installing an older DSM, or back up the hardware key of encrypted shared folders. **Format Disks** wipes disks before installing DSM
* **System** — the access token with the optional online backup, notifications in nDesk or by webhook when Arx or DSM starts, and cloning the loader to another disk
* **Update** — *Upgrade* writes the newest Arx image over the whole loader disk (settings start over)

The expert options add a file manager, a terminal and *Update → Dependencies*, which fetches newer add-ons, modules, kernel and configs between Arx releases. Type `expert` anywhere on the page, or tap the logo seven times.

---

## ⏻ Power and fans

* The power button, or a shutdown from your VM host, powers Arx off cleanly. In DSM, the `acpid` add-on does the same; it is selected by default.
* On real hardware with a fan Arx can control, DSM's fan control is switched on. **Fan Control** under Extras → Hardware fixes switches it off.

---

## 🖥️ Supported

| Platform | |
| :-- | :-- |
| `epyc7002` | SA6400, **default** — the right choice for almost every computer, Intel or AMD |
| `geminilakenk` | DS225+, DS425+ and others |
| `r1000nk` | DS725+ and others |
| `v1000nk` | DS925+, DS1525+, DS1825+ and others |
| `epyc7003` | *beta*, no Synology online services |
| `icelaked` | *beta*, no Synology online services |

**DSM 7.4**, with the Arc Custom Kernel for broader hardware support.

Graphics, from arc-custom's kernel:

* **Intel** — 6th generation to Core Ultra 300, Arc A and B series
* **AMD** — RX 400 to RX 9000, Ryzen AI 300 *(transcoding only, no display output)*
* **NVIDIA** — through the separate DSM NVIDIA driver package

---

## 📋 What you need

* An x86-64 machine or VM you own
* A small disk for the loader, 2 GB or more — a USB stick, or a SATA disk in a VM
* At least one disk for DSM
* A wired network
* Internet while building, to fetch DSM's boot files

---

## 🐳 Docker

Arx also runs in Docker. The image [`auxxxilium/arx`](https://hub.docker.com/r/auxxxilium/arx) runs the loader and DSM in a QEMU/KVM virtual machine, on a Linux host with KVM. On its first start it downloads the latest Arx release and checks its hash. From then on the loader, its settings and DSM live in your volume, so you can recreate the container without losing anything. With `AUTO_UPDATE=1` it also installs new Arx releases by itself.

```sh
docker run -d --name arx --device /dev/kvm --stop-timeout 130 \
  -v /srv/arx:/storage \
  -p 5000:5000 -p 5001:5001 -p 7080:7080 \
  -e RAM_SIZE=6G -e CPU_CORES=4 -e DISK_SIZE=64G \
  auxxxilium/arx
```

Open the loader at `http://<host>:7080` and build it, then install DSM at `http://<host>:5000`. Settings, updates, network modes and Docker Compose: [docker.md](docker.md).

---

## ⬆️ Updates

Arx updates itself. Under **Update**, a running loader finds the latest release, checks it against its hash and replaces its own files, as Arc's updater does. Your settings and the password stay. Once the update is installed, **Restart now** restarts the computer, builds the loader with the new version and starts DSM. Nothing to build by hand.

An update keeps what it replaces. If something does not work with the new version, go back under **Update → Previous version** or in the boot menu. **Go back by itself** on the same page does it for you when DSM does not come up after an update; it is off until you switch it on.

Without anyone at the page, the **Arx update** boot entry does the same: a reboot into update from DSM, or the Docker image with `AUTO_UPDATE=1`, installs the newest release, builds the loader and starts DSM by itself.

Arx installs DSM 7.4. If DSM updates itself, Arx notices on the next start, patches the update's own boot files and starts DSM. No rebuild and no network needed.

Without internet, download the update zip from the [releases](https://github.com/AuxXxilium/arx/releases/latest) and give it to Arx under **Update → From a file**. Arx checks that it is a zip, that it holds the Arx loader, and that nothing in it lands outside the loader's partitions, before it removes anything. Every release also carries `SHA256SUMS`, to check its downloads against.

---

## 📚 Documentation

* [Documentation](https://xpenology.tech/documentation) — **read this first**

---

## 🧰 More from the Arc Project

| Project | Description |
| :-- | :-- |
| [Arc Loader](https://github.com/AuxXxilium/arc) | The loader Arx grew from — guided setup for many platforms and models |
| [Arc Control](https://github.com/AuxXxilium/arc-control) | DSM app for loader settings, monitoring and hardware tuning |
| [Arc Utilities](https://github.com/AuxXxilium/arc-utils) | Tools to install, patch and activate DSM apps on Xpenology |
| [AuxXxilium](https://github.com/AuxXxilium) | Everything else from the Arc Project |

---

### Developer

- <a href="https://github.com/AuxXxilium">AuxXxilium</a>
- <a href="https://github.com/FulcrumCode">Fulcrum</a>

### Thanks

* **TTG** and everyone who continued the original redpill-load project, which the `redpill` module is based on
* **pocopico, jumkey, fbelavenuto, wjz304, PeterSuh-Q3, 007revad** and others, whose code and work are part of Arx, Arc and their addons

Arx builds on [Arc](https://github.com/AuxXxilium/arc) and everyone who made it what it is.

<div align="center">

[![Stars](https://img.shields.io/github/stars/AuxXxilium/arx?style=for-the-badge&logo=github)](https://github.com/AuxXxilium/arx)
[![nDesk](https://img.shields.io/badge/help_%26_community-nDesk-0D9488?style=for-the-badge)](https://ndesk.xpenology.tech)

</div>
