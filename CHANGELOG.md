# Release notes

What each Arx release brings, the newest first. Arx is released together with Arc; where the notes are shared, they are the same as Arc's for that day.

## Next

**Network**
- A network card added or removed no longer changes the MAC addresses the other cards have. A new card gets the next address of your identity (Arc Patch or random), as Arc does; a removed one gives up the last. Before, a random identity got all new addresses.
- Update & Rebuild and Rebuild Loader in Arc Control now also work when DSM sees a different number of network cards than the loader configuration has. Before, they stopped with "Arx would generate new MAC addresses" and asked for a rebuild in the loader. Needs Arc Control 5.0.53.
- DSM is told as many network ports as the computer has at each start, as Arc does: a USB network adapter plugged in or taken out since the last build no longer leaves DSM expecting a different number of ports until you build again. A new port gets its own MAC address.

**Boot menu**
- Arx config is now the second entry in the boot menu, right below Arx DSM. Before, it came after reinstall, recovery and rebuild.

**Custom kernels**
- Custom kernel `26.12.06`:
  - All platforms: Intel 82599 LS network cards (ixgbe) now get a network port. Before, the card was found but stayed without one.
  - All platforms: the kernel's count of processes and user namespaces per user is now fixed completely, with its follow-up fixes. Process limits for users and containers stay correct, and counts are no longer left behind when namespaces go away.
  - r1000nk and v1000nk now match epyc7002: they get Synology's SSD cache module (flashcache), the security fixes for the screen console, user namespaces, file change notifications (fanotify), multicast routing and transparent huge pages. Their AMD graphics drivers stay as before.
  - All platforms: the power button now works on Intel laptops, mini PCs and tablets that report it through the chipset (Modern Standby), through Intel's button devices or through a tablet's button array, and shuts DSM down. On Intel 12th generation and newer only the button devices work: this kernel has no driver for their chipset's GPIO.
  - All platforms: Marvell AQC113 network cards (atlantic) use Marvell's driver 2.5.12, so they can wake the computer by magic packet (Wake-on-LAN).

**Addons**
- USB network adapters behind a slow hub or dock (eudev): an adapter that shows up only after the loader has loaded its drivers now gets its driver too. Before, a Realtek adapter on a Legion Go's dock was left without one and DSM had no network.
- Realtek USB network adapters (eudev): DSM no longer resets them while it starts. Before, every start switched the adapter's mode again; with two adapters their names swapped and one lost its address about a minute after boot.
- Debug logs (dbgutils): a computer that stays in DSM's installer mode (junior) now leaves logs on the loader disk after one, two and four minutes, and after five minutes without a network it restarts into Arx config, where Logs can download them.

**Modules**
- The power button now also works on Intel laptops, mini PCs and tablets with Synology's own kernels: Intel's button devices on the platforms with kernel 5.10, and the chipset's GPIO on every platform whose kernel has GPIO support (all except the broadwell family).
- exFAT: DSM's own exFAT driver is used again on every platform. Since 26.11.28 the modules replaced it with one without Synology's additions, and on the platforms with kernel 4.4 exFAT disks could not be mounted at all.
- VMware (vmxnet3), kernel 5.10: the driver's fixes up to Linux 5.10.275. On every platform the receive ring for large packets is bigger (1024): on ESXi with LRO on, "Receive dropped" counted real losses under heavy incoming traffic; in tests it is now 0.
- Kernel 5.10, from the custom kernels: more USB network adapters (Realtek adapters from D-Link, Trendnet and Dell; more CDC Ethernet, RNDIS, SR9700 and LAN78xx adapters), the Intel 82599 LS network card, the ATTO ExpressSAS H12xx GT, Google's Coral (gasket/apex) instead of the old staging driver, newer PCI IDs for sky2, mvsas, arcmsr and mlx5, and the SMBus, LPSS and power controllers of newer Intel chipsets (Alder Lake to Panther Lake).
- Kernel 5.10, sensors: the fans of UGREEN and Minisforum boxes with the ITE IT5571 controller, NCT6686D/NCT6687D chips (MSI, ASRock and AMD boards), the Fintek F71858AD, F81966 and F81968, and the TI TMP461.

**Arc Control 5.0.53** (Package Center)
- Driver Check says when a device has no driver because its module is blacklisted, on the loader's kernel command line (modprobe.blacklist) or in DSM's modprobe.d, instead of "did not load: look in the System Log".
- Signing in to Arc Control is checked more strictly: a directory (domain/LDAP) account is never taken for a local account of the same name, and the sign-in data no longer passes through the command line of the helper that runs tasks as root.
- A loader update or rebuild no longer leaves lines in DSM's bash_err.log after it finished.
- No thin edge around boxes in the light design either: the sidebar's current page, dialogs, tab bars, icons and chart tooltips are set apart by their shadow alone, as in the dark one.

## 1.1.21

*2026-12-05*

**Update**
- An update started from the loader page now asks before it restarts: once it is installed, Restart now restarts the computer, builds the loader with the new version and starts DSM. Before, the loader came back after the restart and waited for a build and Start DSM by hand. Takes effect from the update after this one, since the running loader carries out the update.
- An automatic update (Update entry in the boot menu, or the Docker image's automatic update) still restarts by itself, builds the loader with the new version and starts DSM.
- Fixed: the loader page went blank after its restart message and after Start DSM.

## 1.1.20

*2026-12-05*

**SMART**
- With the smartctl addon, an empty smartctl backup left by an older loader no longer stands in for DSM's smartctl. smartctl now says it is missing instead of silently returning nothing, and DSM's next update backs up DSM's own smartctl again, so SMART readings work once more (addons `26.12.04`).

**Custom kernels**
- Fixed a crash in the sound core: a program that mapped a sound buffer while it was being changed could crash the system. Custom kernel `26.12.04`, on all platforms.

**Arc Control 5.0.50** (Package Center)
- Disks passed whole to a DSM VM (Proxmox scsi-block) no longer show as asleep: Arc Control shows their temperature and health and checks them for SMART alerts.
- Upgrading Arc Control, and its Overview and Network pages on 4.4 models with a virtio network card, no longer write errors to DSM's bash_err.log.

## 1.1.19

*2026-12-04*

**Update**
- Updating the loader no longer fails at GRUB when the loader's first partition is nearly full: GRUB is then replaced in place. The debug logs there stay, so they can still be read in the loader; only booting DSM clears them.

**Debug logs**
- With dbgutils, the debug logs on the loader disk hold only the last DSM boot, however DSM was started, and each log is at most 2 MB, so they no longer take the room an update needs.
- dbgutils no longer risks emptying the loader's first partition when it cannot unmount it.

## 1.1.18

*2026-12-03*

**Disk hibernation**
- On UGREEN boxes, LED control keeps its program and its LED tool in memory, so its hourly LED and disk checks no longer wake sleeping disks.
- With Reduce logs, the two LED messages DSM writes while the disks sleep on models without an LED description (for example SA6400) are no longer logged, so they no longer wake the disks.

**Update**
- A new boot entry, Arx update, installs the newest Arx release, rebuilds the loader and starts DSM without anyone opening the loader page. It runs only when asked for: by a loader reboot into update from DSM, or by the Docker image with AUTO_UPDATE=1.

**Downloads**
- Every release also carries SHA256SUMS, the checksums of its downloads, to check them against.

## 1.1.17

*2026-12-02*

**Sound and beep**
- The HD-audio modules now carry beep support, on the stock and the custom kernel, for boards whose speaker hangs off the onboard sound chip (for example Fujitsu CELSIUS) instead of a buzzer of its own.

**NVIDIA**
- With only an NVIDIA card in the box, the DRM core stays in DSM, so an NVIDIA driver package no longer logs "Unknown symbol drm_gem_object_free" at boot.
- Modules a package puts into DSM (an NVIDIA package's nvidia*.ko) survive every boot and their updates, and are gone for good once the package removes them.

**CPU governor**
- The governor chosen in the loader (or on Arc Control's Tuning page) stays set: DSM could switch it to performance after boot until the next reboot.

**Boot drive**
- The loader disk is mounted read-only whenever something only reads it, and read-write only to write (updates, addon changes, settings, backups). Arc Control keeps what its pages read in memory, and the loader disk stays mounted for five idle minutes instead of being mounted for every request: an hour with Arc Control open went from about thirty mounts to one. Its log and state live in memory, so mounting it no longer writes to DSM's system partition and wakes the disks.

**Notifications**
- DSM notifications from Arc check that their template is registered and repair it.

**Included**
- addons 26.12.02, modules 26.12.02, custom 26.12.02, lkm 26.12.02, configs 26.11.30

## 1.1.16

*2026-12-02*, released with Arc 4.2.16.

**Thunderbolt / USB4**
- New Thunderbolt/USB4 driver (Linux 6.18) on all 5.10 platforms, stock and custom kernel: Alder Lake to Panther Lake, Maple Ridge, Barlow Ridge (TB5), AMD USB4
- PCI hotplug on r1000nk/v1000nk custom kernels: Thunderbolt disks plugged in later show up

**Modules**
- All modules of the loader now go to DSM on the official kernel too, the same way as on the custom kernel, over a clean backup of DSM's own modules on every boot
- After a DSM update a new backup is taken, so DSM's updated modules are never replaced by old ones
- The modulelist is gone
- Intel X710/E810 (i40e, ice, iavf) load again in the installer on the official 5.10 kernel

**Custom kernels**
- 53 more security follow-up fixes on all platforms

**Notifications**
- DSM notifications from Arc check their template and repair it, so they no longer show raw text when it went missing

**Included**
- addons 26.12.02, modules 26.12.02, custom 26.12.02, lkm 26.12.02, configs 26.11.30

## 1.1.15

*2026-12-01*, released with Arc 4.2.15.

**Fixes**
- **Scheduled power-on works again with the custom kernel**
  Since Arc 4.2.13 / Arx 1.1.13, DSM's Power Schedule could no longer set the wake alarm, so the box stayed off at the scheduled time. Fixed in custom kernel `26.12.02`.
- **Thunderbolt / USB4 disks**
  Enclosures and docks connected after boot are now accepted automatically. Before, only devices the BIOS had already connected showed up.
- **Beep**
  Switching between the plain beep and the melody now takes effect.

**Changes**
- **Modules (Arc)**
  Arc now includes every driver of the module package, like Arx. The only choice left is the **GPU Modules** switch in the main menu. This also fixes missing dependencies, such as the one that silenced the beep.
  *Unload Modules at Boot* moved to the **Cmdline** menu.
- **PAS7700 (Arc)**
  SSD cache is not supported, and Arc now says so.

**Included**
- Custom kernel `26.12.02`
- Addons `26.12.01`
- Modules `26.12.01`

## 1.1.14

*2026-12-01*, released with Arc 4.2.15.

**Fixes**
- **Scheduled power-on works again with the custom kernel**
  Since Arc 4.2.13 / Arx 1.1.13, DSM's Power Schedule could no longer set the wake alarm, so the box stayed off at the scheduled time. Fixed in custom kernel `26.12.02`.
- **Thunderbolt / USB4 disks**
  Enclosures and docks connected after boot are now accepted automatically. Before, only devices the BIOS had already connected showed up.
- **Beep**
  Switching between the plain beep and the melody now takes effect.

**Changes**
- **Modules (Arc)**
  Arc now includes every driver of the module package, like Arx. The only choice left is the **GPU Modules** switch in the main menu. This also fixes missing dependencies, such as the one that silenced the beep.
  *Unload Modules at Boot* moved to the **Cmdline** menu.
- **PAS7700 (Arc)**
  SSD cache is not supported, and Arc now says so.

**Included**
- Custom kernel `26.12.02`
- Addons `26.12.01`
- Modules `26.12.01`

## 1.1.13

*2026-11-30*, released with Arc 4.2.13.

**PAS7700 (beta)**
- PAS7700 now boots and creates storage. Choose its **storage mode** before you install DSM:
  - **Classic** (default): SATA, SAS/HBA, plain NVMe or mixed drives, normal storage pools (RAID/SHR).
  - **NVMe only**: DSM's dual pool, needs NVMe drives with namespace management.
- Arc asks for the mode right after the DSM version and shows it in System Info (menu and web UI). Arx has it on the Model step.
- The custom kernel runs on the PAS7700 too. Choose the kernel before installing DSM: switching kernels on an installed PAS7700 is not supported, and Arc warns you if you try.
- Single controller only. Tested in VMs, not yet on real hardware.

**Drivers**
- Intel I226 (igc) works again on the 5.10 platforms.
- Drivers load in a fixed order, in the loader and in DSM: the vendor Realtek drivers come before r8169, r8152 before cdc_ether, so the right driver takes the NIC.

**DSM**
- File Station / CIFS mounts work again with the custom kernel ("Bad MID state").
- DVA models (DVA1622, DVA3219, DVA3221, DVA7400) finish the setup wizard again; DS/DVA get DSM's own SHR setting back.

**Arc**
- Boot no longer hangs on a NIC that has a link but no address, and your Boot IP wait time stays as you set it.
- Loader update and Build Mode start the automated build again.
- A loader built on an older GRUB disk is rebuilt, which fixes a crash right after "Booting ..." on some UEFI firmware.

**Arx**
- **Hardware check** next to the Model step's Next button: every device of your computer against DSM's drivers for the selected platform.
- New look, matching Ignis and the Arc apps, light and dark.
- The header shows your IP and the DSM version beside the model. Restart and Shut down are in the user menu.
- On/off settings are switches.

**Components**
- Modules 26.11.30 · Custom kernel 26.11.30 · Addons 26.11.29 · Configs 26.11.29 · LKM 26.11.28

## 1.1.12

*2026-11-28*, released with Arc 4.2.12.

**Root password**
- Set DSM's root password for setrootpw: in Arc's addon menu, in Arx under Extras → Addon settings. Only its hash is stored, and DSM gets it on the next boot after it changes. Turning the addon on no longer signs you out with a forgotten password.
- The i915, UPS and beep addons take their settings from your config too.

**Network**
- A static IP set in the loader now also reaches DSM when you use Open vSwitch or a bond.
- Arc: a DSM VM no longer waits for more addresses once it has its first one.

**Boot**
- Long command lines work: the redpill module reads up to 2,047 characters (was 1,023). Before, several NICs with static IPs could end in a kernel panic.
- Arc: Directboot passes DSM's full line and tells you when it is too long.
- Arx: the limit (2,016 characters) is checked when you build and again at boot. The rebuild entry shows which boot disk it uses before it builds.

**Security (Arc)**
- Every download checks the server's certificate.
- Loader updates, addons, modules, kernels and configs are checked against their published checksums, and zip files are checked before they're unpacked.
- DSM boot files (zImage, rd.gz) are checked against the checksums in the configs.

**Also**
- PAS7700: serial numbers in Arc, in the model list of Arx.
- Arc: "USB Disks internal" on every platform, VT-d/AMD-Vi check fixed, Format Disks no longer shows "partx: range does not make sense".

**Components**
- Modules 26.11.28: built from new source.
- Custom kernel 26.11.28: 608 security fixes for the kernels.
- Addons, LKM and Configs 26.11.28.

## 1.1.11

*2026-11-22*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.1.10

*2026-11-22*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.1.9

*2026-11-18*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.1.8

*2026-11-17*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.1.7

*2026-11-16*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.1.6

*2026-11-15*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.1.5

*2026-11-15*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.1.4

*2026-11-11*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.1.3

*2026-11-01*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.1.2

*2026-10-28*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.1.1

*2026-10-27*, released with Arc 4.2.1.

*Four weeks of making things just work: a static IP for every network card, disks that finally go to sleep, a "Format Disks" that really starts fresh, notifications rebuilt from the ground up, a custom kernel choice that sticks, and an end to the "Welcome back" loop. Arc Control becomes a health monitor for your NAS, Arx gets its first numbered releases, and there is a new tool to flash and update your loader stick.*

**Arc: Network**
- **A static IP for every network card — for the loader and for DSM.** Each card can stay on DHCP or get a fixed address. Arc checks address, netmask and gateway before saving, and you can apply it right away or with the next reboot
- **A static address in the loader now really sticks.** Before, the loader's DHCP client quietly put its own address back
- **Network card order is always on.** Every port keeps the same name (eth0, eth1 …) in the loader and in DSM. Cards are sorted by where they sit in the machine, USB adapters last. The NIC Order menu shows up whenever there is more than one card, and configuring no longer asks about it
- **Netfix is gone** — it is not needed anymore, since all of the above is now the default. Existing configs are cleaned up automatically
- Cards in higher slots (0a, 0b …) are no longer sorted in front of slot 09
- **Faster start with several network cards.** The loader now waits for all cards at the same time instead of one after the other, 60 seconds at most. A connected card that gets no address no longer holds up the start. If your network is slow to hand out addresses, the wait can be set to 90 or 120 seconds in the menu
- **Every card in DSM gets its own MAC address.** Two cards could end up with each other's MAC in DSM. Machines with more than four network cards now get all their MAC addresses in DSM, not just the first four

**Arc: Updates**
- **Update Loader now also updates the boot manager (GRUB)**, not just its menu
- **Updates run unattended from start to finish.** Two places could still stop and wait for someone at the screen — asking for MAC addresses, or after a failed download. If a download or check fails, Arc now says why and simply starts DSM with the build it already has. Failed downloads are retried
- **After a loader update, all modules of the new release are selected.** Before, the next build asked for modules that no longer existed and missed new ones
- **Offline Mode no longer switches itself on.** It was decided by a GitHub check that only allows 60 requests per hour, so a loader with internet could come up "offline" — and switching it off in the menu turned it right back on. Arc now checks once per boot, and your choice sticks
- Timezones with two slashes (like America/Argentina/Buenos_Aires) are set correctly

**Arc: Install & Disks**
- **"Format Disks" now really wipes the disks.** Old partition tables and RAID information were left behind, so the DSM installer found the old system, kept its settings and skipped installing the built-in packages — Storage Manager included. Disks are now wiped completely, the same way Arx does it
- DSM's extended partition (the one that holds your data partition) is no longer offered for formatting on its own — wiping it would have destroyed the data inside
- **No more "Welcome back" loop.** If DSM was installed from its own online download (no .pat uploaded), it failed a version check on every boot and showed "Welcome back" with Restore — and Restore did not help. Fixed (found on Arx, fixed in both)
- DSM config backups are read from their new location; backups made by older versions can still be downloaded
- **Clone Loader works like Arx now.** It copies the whole loader disk as it is, only offers disks that can take it, and tells you when a copy fails instead of reporting success
- **Rebuilding from Arc Control no longer ends in "Disk not installed".** A rebuild started from inside DSM could leave every addon unable to start. Fixed in Arc and Arc Control

**Arc: Custom Kernel & Models**
- **Your custom kernel choice is kept when you change the DSM version.** Before, it quietly went back to Synology's kernel. It now only does that if the new version has no custom kernel
- The menu always shows the kernel that will really be used
- epyc7003 and icelaked can choose the custom kernel on DSM 7.4, and epyc7002 now on DSM 7.2 as well
- **There is one custom kernel now: legacy.** "full" and "upstreamed" are gone; configs that used them switch to legacy automatically
- **Random serial numbers and MAC addresses look like real ones.** For models without Arc Patch, they now follow Synology's own pattern for that model
- RAID and SCSI controllers are shown as experimental on all Linux 5.x models, and HBAs no longer show a warning there

**Arc: Boot**
- **Machines no longer get stuck at the boot menu.** On boards with a serial port and nothing connected to it, electrical noise could stop the countdown. The menu is still shown on serial, but only the keyboard can interrupt it
- **New "DSM (Arc <version>) is booting" message** right before DSM starts. Webhook and Discord messages give up after 15 seconds, so an unreachable server can never hold up the boot
- Fixed a build step that could fail while preparing the kernel (thanks to **Sven Dreier**)

**Arc: Notifications**
- **Webhooks from DSM work again.** The setting was read from the wrong place, so DSM never sent one. Discord webhooks are fixed as well
- **Notifications are now built in** and replace the old notify and updatenotify addons. They are always installed; old configs are cleaned up automatically
- **The loader's webhook/Discord settings are only for the loader's own messages** (before DSM is running) and no longer need a rebuild. Where DSM sends its notifications is now set in Arc Control

**Arc: Web UI**
- **A new look**, shared with Arx and Arc Control: a cleaner sidebar with line icons, rounder cards and dialogs, and a new sign-in page
- The file manager matches the new look and follows the light/dark switch
- Dark mode no longer flashes white while the page loads

**Arc: Cleanup**
- An addon that is not available for your platform is now really removed from the config, instead of being looked for again on every build
- diskcompat is no longer a default addon — it is part of hdddb now
- The .vhd download is gone. For Hyper-V use the .vhdx, or one of the other images

**Arx**

*Arx — the evolution of Arc, set up entirely in the browser — got its first numbered release and is at 1.1.0 now.*

- **Arx 1.0.0.** Arx moved from date versions (26.10.xx) to numbered releases. DSM systems built with a date-versioned Arx are told about the new releases too
- **Your own serial number and MAC addresses.** In advanced mode you choose: Arc Patch, a random serial and MACs, or your own. Your own MACs are set per connection on the Network page
- **More models:** epyc7003 and icelaked (marked beta), and the remaining geminilakenk, r1000nk and v1000nk models — all without Arc Patch
- Arx only offers DSM versions it can really start: 7.4.0 and newer, on epyc7003 and icelaked 7.4.1 and newer
- **Back up and restore the hardware key** (DSM Options, advanced mode). A new loader stick needs it to unlock DSM's encrypted shared folders
- **DSM Recovery Mode**, as in Arc — in the boot menu and in the power menu. Reinstall and Recovery are only offered when there is a current build
- **Older CPUs start again**, like the Intel Atom D2550 or the AMD CPU in the HP N54L
- **The power button works again**
- Some network cards had no link in Arx on UEFI machines (for example Intel 10GbE on a Dell R340). Fixed
- Arx waits up to 60 seconds for an address instead of 20, and a connected card without an address no longer holds up the start. More than four network cards all get their MAC addresses in DSM
- Downloads check the connection first and name the server if it cannot be reached, stop when they stall, and show their speed
- If the rebuild after a DSM update fails, the page now says why
- Paste into the web terminal from the menu or with Shift+Insert
- A new glass look, shared with Arc Control
- **DSM updates are handled on the next start.** If DSM updates itself, Arx notices, patches the update's boot files and starts DSM — no rebuild and no network needed
- **Network at a glance.** Every connection with the address, gateway and DNS it has right now. In advanced mode each card can get a static address, used by Arx and DSM alike. The address belongs to the card, not to a name like eth0, and eth0 in Arx is eth0 in DSM
- **Tested on more hardware.** Arx has now been run on a small set of real machines and VMs, not only VMware
- Everything in the Addons section below applies to Arx as well — sleeping disks, M.2 cards, drive compatibility and more
- Notifications now say which loader booted DSM, e.g. "DSM (Arx 1.0.1) is running @ …"
- LED control and notifications find Arx's settings, so UGREEN LEDs and Arc Control's alerts work on Arx too
- The documentation now covers signing in, the boot menu, network, advanced mode, power and fans

**Addons (Arc & Arx)**

**Disks Can Sleep Again**
- **SATA disks spin down again.** A disk temperature sensor asked the disks for their temperature every few seconds (for the fan curve), which kept them awake around the clock. DSM reads disk temperatures itself, so the sensor is no longer used
- A disk check that was meant to leave sleeping disks alone woke them up first. Fixed
- powersched wrote a log line every minute, which kept every data disk awake. It is now filtered out (reducelogs)

**Disks & Storage Manager**
- **Generic M.2 adapter cards work properly** (QNAP QM2 and other ASM2824-based cards). DSM mistook them for a Synology FX2422N, so the drives got no M.2 slot or showed as "unverified". They now show up as normal M.2 drives. addincards is only needed for Synology's own cards now
- **Onboard SATA comes first.** On machines with onboard SATA plus an HBA, the onboard disks could end up as Drive 7–10 behind the HBA. Now it is onboard first, then HBAs
- Disks behind an HBA are ordered by their bay and keep matching their slot
- **Faster boot.** Several services waited 30 seconds each — about a minute in total — for disks that were already there. Most noticeable on VMs (VMware, VirtIO) and on the first boot after an install or model change
- **Fixed a startup conflict that could leave your storage pool unassembled and all packages stopped.** It was caused by the apppatch addon, which has been removed
- Storage Manager's disk panel and the compatibility checks now wait until all disks are mapped, so a slow disk is no longer skipped until the next boot
- Drives no longer show as unsupported on DSM 7.4
- Disks that take long to spin up are no longer missed at boot

**Drive Compatibility (hdddb)**
- **Drives no longer flip back to "Not verified" after the first boot.** DSM installs an online update pack during the first boot that overwrote hdddb's changes. hdddb now runs after it
- **diskcompat is now part of hdddb** — one addon instead of two. Configs that still list diskcompat keep building
- The check no longer fails because of drives that are not even in your NAS
- On a first boot the check could fail because DSM's storage service was not ready yet. It now waits and retries
- No more "dhm_tool is not installed" / IronWolf errors in the log
- Every run is written to /var/log/hdddb.log, so problems during a first boot can still be looked at afterwards

**Notifications**
- **All settings are in Arc Control now** — alerts, limits and DSM's own notifications. Only the update and boot alerts are on by default
- One daily update check replaces updatenotify's reminder every two hours

**Network (DSM)**
- **Static IPs in DSM fixed:** they now work with Open vSwitch (the address used to land on eth0) and bonds, each card goes back to DHCP when its static address is removed, and DNS and gateway are no longer lost
- sortnetif is always installed now and no longer listed in the addon selection; netfix was removed
- **Hyper-V: DSM could start without eth0.** Fixed
- "Reboot to loader" now also works from the DSM installer and from recovery mode

**After DSM Updates**
- **Addons no longer put back files from an older DSM version.** After a DSM update or a model change, several addons restored a backup taken on the old release. Backups are now tied to the DSM version they came from
- **No more 502 errors on the login page at boot** (cpuinfo), and an old web server config no longer comes back after a DSM update
- DSM config backups (dsmconfigbackup) are now stored on the loader's third partition, old ones are cleaned up properly, and a failed unmount can no longer wipe the loader partition

**Hardware**
- UGREEN iDX6011 Pro: the new fan driver is loaded automatically (see Custom Kernel)

**Custom Kernel (epyc7002 / epyc7003 / geminilakenk / icelaked / r1000nk / v1000nk)**

**Two New Platforms**
- **epyc7003 and icelaked** now get the custom kernel too (DSM 7.4 only). Both keep what makes them different in Synology's own kernel — epyc7003 its SAS HBA and multipath support, icelaked its Intel sensors and IOMMU — and get the same extras as epyc7002 on top: GPU drivers, Realtek network cards and more
- **epyc7002 can use the custom kernel on DSM 7.2** as well

**Based on DSM 7.4-90080, with 5,000 Linux Fixes**
- **The custom kernel now uses Synology's DSM 7.4-90080 kernel source.** The old 7.4 build tools were pulled by Synology and can no longer be downloaded
- **About 5,000 fixes from the Linux long-term branch** are now included — security and stability fixes for filesystems (btrfs, ext4), networking, USB, storage and more, collected from 2021 to today. A handful were left out on purpose, because they would break DSM's own prebuilt drivers
- **Fixed crashes that came with these fixes in 26.10.24.** A few of them did not fit DSM's own prebuilt parts — snapshots and LUNs could crash, and so could parts of networking. They are taken out again
- **Realtek (r8125, r8126, r8127, r8168) and QLogic network cards work in the DSM installer.** They could fail to load while installing DSM

**Virtual Machines**
- **Proxmox's default LSI SCSI controller** (LSI 53C895A/53C810) and QEMU's AM53C974 are now supported
- **Windows VMs in Virtual Machine Manager are more stable.** Two fixes for Windows guests that could crash with a blue screen (0x0A) or hang
- When a VM touches a CPU feature the hypervisor does not know, it is now logged, so blue screens like 0x3D on newer hosts can finally be traced

**Thunderbolt / USB4**
- **Thunderbolt now starts on Intel Tiger Lake and newer** (Alder Lake, Raptor Lake, Meteor Lake, Arrow Lake). The controller was found but never came up
- **AMD USB4 hosts (Ryzen AI / Strix) work.** They were detected, then stopped responding after the first packet
- On AMD, devices plugged in after boot are detected now, and no longer fall back to a slower mode

**Fans**
- **Fan control for the UGREEN iDX6011 and iDX6011 Pro** — DSM could not drive their fans at all. The Pro's fans were also hidden in DSM, because the model name is replaced at boot; the driver now reads the real one
- **Fan control for the Minisforum N5, N5 Pro and N5 Air** *(untested on the hardware)*

**Network & USB**
- **Aquantia/Marvell AQC 10GbE cards** no longer log "Driver has suspect GRO implementation" and TCP behaves as it should. Same speed as before; the hardware feature behind it is just off by default now
- **Mellanox cards:** a leftover DSM driver could mix with ours and crash once a Mellanox card was fitted. Fixed
- **Many more USB serial adapters** (USB-to-RS232/RS485 dongles) and **LTE/GSM modems** for SMS gateways. Zigbee, Thread and Z-Wave sticks were already supported
- eMMC tools (like mmc-utils) work again instead of failing on every multi-command request

**Graphics**
- **Graphics driver backport (Apex) updated** to `2026.02.3`
- **AMD Ryzen AI 300 (Strix Point) and Ryzen AI 9 465–475 (Gorgon Point):** the missing driver support and firmware have been added *(untested on the hardware)*. Strix Halo, Krackan Point and RDNA 4 are not supported yet
- **Intel Arrow Lake** graphics runs on the i915 driver *(untested)*. Lunar Lake and Panther Lake still are not supported

**Closer to Synology's Own Kernel**
- Drivers that Synology builds into its kernel — CPU temperature, SMBus, the USB controller on r1000nk/v1000nk — are now built in again instead of being separate modules
- Loop devices are available right from the start

**Good to Know**
- PS/2 keyboard support is no longer included, to match Synology's kernel — this mainly affects VM consoles that emulate a PS/2 keyboard
- There is no longer a framebuffer console inside DSM (also on Hyper-V and Xen). Hardware transcoding through the GPU is not affected
- **IDE disks are not supported** — DSM itself has no IDE support, so the loaders no longer show IDE disks either. In Proxmox/QEMU, attach your disks as SATA, SCSI or VirtIO; on Hyper-V, use a Generation 2 VM; on bare metal, set the SATA controller to AHCI

**Tools**

**Arc/Arx Flash — new**
- **Flash** writes Arc or Arx to a USB stick. **Update** puts a newer release on an existing loader stick and keeps its settings, the DSM partition and your files
- One file, nothing to install — Windows, macOS (Apple silicon and Intel) and Linux
- Checks for its own updates

**Arc Control 5.0**
- **System Health on the Overview.** One card shows whether anything needs attention — temperatures, disks, storage and RAID. A warning can be cleared and only comes back if it gets worse
- **Storage checks.** "Check all data" reads every file on a volume, shows its progress and can be stopped. Damaged files are listed by name, old errors are shown in amber and only new ones in red, and errors that need nothing done can be cleared
- **System History:** charts from 1 hour to 30 days, collected in the background
- **Your own dashboard:** cards can be moved and resized on the Overview, Monitoring and Health & History pages
- **The widget** lets you choose its rows, shows System Health, fan, disk and NVMe temperatures and the network, and updates itself
- **Alerts with your own limits.** DSM's notification settings now live here: alerts, their limits, webhook and Discord. Only the update and boot alerts are on by default
- **Backups:** snapshots of the loader configuration, the encryption key, DSM's config backup and a full image of the loader stick
- **Driver Check** on the Debug tab shows which hardware has a driver
- Fewer false alarms: a disk is only reported as failing when it fails its own self-check, and messages from DSM's start no longer count as disk errors
- Disks stay asleep while Arc Control is open, and Standby is shown correctly
- The GPU card shows the real clock speed, and Standby while an Intel GPU sleeps
- Sign in with SSO and with directory (domain/LDAP) administrators
- A read-only monitoring API, with an example for ioBroker
- Loader updates show their release notes properly, the progress bar only moves forward, and Arx's Update & Rebuild no longer says "Finish" before the rebuild is done
- Click a disk's name to see its UUID. The M.2 preview in Storage Manager is no longer blocked by ad blockers
- A new glass look, plain language everywhere and more help

**Arc Utils**
- App Installer 1.6.10: fix for Surveillance Station 9.3.0, MailPlus Server 4.0.1 added, Active Backup for Business 3.2.2
- The benchmark script recognises Arx

**Included**
- Arc 4.2.1, Arx 1.1.1, Addons 26.10.27, Modules 26.10.19, LKMs 26.10.18, Custom 26.10.27, Arc Control 5.0.24, Arc/Arx Flash 1.0.4 (new)

## 1.1.0

*2026-10-27*, released with Arc 4.2.1.

*Four weeks of making things just work: a static IP for every network card, disks that finally go to sleep, a "Format Disks" that really starts fresh, notifications rebuilt from the ground up, a custom kernel choice that sticks, and an end to the "Welcome back" loop. Arc Control becomes a health monitor for your NAS, Arx gets its first numbered releases, and there is a new tool to flash and update your loader stick.*

**Arc: Network**
- **A static IP for every network card — for the loader and for DSM.** Each card can stay on DHCP or get a fixed address. Arc checks address, netmask and gateway before saving, and you can apply it right away or with the next reboot
- **A static address in the loader now really sticks.** Before, the loader's DHCP client quietly put its own address back
- **Network card order is always on.** Every port keeps the same name (eth0, eth1 …) in the loader and in DSM. Cards are sorted by where they sit in the machine, USB adapters last. The NIC Order menu shows up whenever there is more than one card, and configuring no longer asks about it
- **Netfix is gone** — it is not needed anymore, since all of the above is now the default. Existing configs are cleaned up automatically
- Cards in higher slots (0a, 0b …) are no longer sorted in front of slot 09
- **Faster start with several network cards.** The loader now waits for all cards at the same time instead of one after the other, 60 seconds at most. A connected card that gets no address no longer holds up the start. If your network is slow to hand out addresses, the wait can be set to 90 or 120 seconds in the menu
- **Every card in DSM gets its own MAC address.** Two cards could end up with each other's MAC in DSM. Machines with more than four network cards now get all their MAC addresses in DSM, not just the first four

**Arc: Updates**
- **Update Loader now also updates the boot manager (GRUB)**, not just its menu
- **Updates run unattended from start to finish.** Two places could still stop and wait for someone at the screen — asking for MAC addresses, or after a failed download. If a download or check fails, Arc now says why and simply starts DSM with the build it already has. Failed downloads are retried
- **After a loader update, all modules of the new release are selected.** Before, the next build asked for modules that no longer existed and missed new ones
- **Offline Mode no longer switches itself on.** It was decided by a GitHub check that only allows 60 requests per hour, so a loader with internet could come up "offline" — and switching it off in the menu turned it right back on. Arc now checks once per boot, and your choice sticks
- Timezones with two slashes (like America/Argentina/Buenos_Aires) are set correctly

**Arc: Install & Disks**
- **"Format Disks" now really wipes the disks.** Old partition tables and RAID information were left behind, so the DSM installer found the old system, kept its settings and skipped installing the built-in packages — Storage Manager included. Disks are now wiped completely, the same way Arx does it
- DSM's extended partition (the one that holds your data partition) is no longer offered for formatting on its own — wiping it would have destroyed the data inside
- **No more "Welcome back" loop.** If DSM was installed from its own online download (no .pat uploaded), it failed a version check on every boot and showed "Welcome back" with Restore — and Restore did not help. Fixed (found on Arx, fixed in both)
- DSM config backups are read from their new location; backups made by older versions can still be downloaded
- **Clone Loader works like Arx now.** It copies the whole loader disk as it is, only offers disks that can take it, and tells you when a copy fails instead of reporting success
- **Rebuilding from Arc Control no longer ends in "Disk not installed".** A rebuild started from inside DSM could leave every addon unable to start. Fixed in Arc and Arc Control

**Arc: Custom Kernel & Models**
- **Your custom kernel choice is kept when you change the DSM version.** Before, it quietly went back to Synology's kernel. It now only does that if the new version has no custom kernel
- The menu always shows the kernel that will really be used
- epyc7003 and icelaked can choose the custom kernel on DSM 7.4, and epyc7002 now on DSM 7.2 as well
- **There is one custom kernel now: legacy.** "full" and "upstreamed" are gone; configs that used them switch to legacy automatically
- **Random serial numbers and MAC addresses look like real ones.** For models without Arc Patch, they now follow Synology's own pattern for that model
- RAID and SCSI controllers are shown as experimental on all Linux 5.x models, and HBAs no longer show a warning there

**Arc: Boot**
- **Machines no longer get stuck at the boot menu.** On boards with a serial port and nothing connected to it, electrical noise could stop the countdown. The menu is still shown on serial, but only the keyboard can interrupt it
- **New "DSM (Arc <version>) is booting" message** right before DSM starts. Webhook and Discord messages give up after 15 seconds, so an unreachable server can never hold up the boot
- Fixed a build step that could fail while preparing the kernel (thanks to **Sven Dreier**)

**Arc: Notifications**
- **Webhooks from DSM work again.** The setting was read from the wrong place, so DSM never sent one. Discord webhooks are fixed as well
- **Notifications are now built in** and replace the old notify and updatenotify addons. They are always installed; old configs are cleaned up automatically
- **The loader's webhook/Discord settings are only for the loader's own messages** (before DSM is running) and no longer need a rebuild. Where DSM sends its notifications is now set in Arc Control

**Arc: Web UI**
- **A new look**, shared with Arx and Arc Control: a cleaner sidebar with line icons, rounder cards and dialogs, and a new sign-in page
- The file manager matches the new look and follows the light/dark switch
- Dark mode no longer flashes white while the page loads

**Arc: Cleanup**
- An addon that is not available for your platform is now really removed from the config, instead of being looked for again on every build
- diskcompat is no longer a default addon — it is part of hdddb now
- The .vhd download is gone. For Hyper-V use the .vhdx, or one of the other images

**Arx**

*Arx — the evolution of Arc, set up entirely in the browser — got its first numbered release and is at 1.1.0 now.*

- **Arx 1.0.0.** Arx moved from date versions (26.10.xx) to numbered releases. DSM systems built with a date-versioned Arx are told about the new releases too
- **Your own serial number and MAC addresses.** In advanced mode you choose: Arc Patch, a random serial and MACs, or your own. Your own MACs are set per connection on the Network page
- **More models:** epyc7003 and icelaked (marked beta), and the remaining geminilakenk, r1000nk and v1000nk models — all without Arc Patch
- Arx only offers DSM versions it can really start: 7.4.0 and newer, on epyc7003 and icelaked 7.4.1 and newer
- **Back up and restore the hardware key** (DSM Options, advanced mode). A new loader stick needs it to unlock DSM's encrypted shared folders
- **DSM Recovery Mode**, as in Arc — in the boot menu and in the power menu. Reinstall and Recovery are only offered when there is a current build
- **Older CPUs start again**, like the Intel Atom D2550 or the AMD CPU in the HP N54L
- **The power button works again**
- Some network cards had no link in Arx on UEFI machines (for example Intel 10GbE on a Dell R340). Fixed
- Arx waits up to 60 seconds for an address instead of 20, and a connected card without an address no longer holds up the start. More than four network cards all get their MAC addresses in DSM
- Downloads check the connection first and name the server if it cannot be reached, stop when they stall, and show their speed
- If the rebuild after a DSM update fails, the page now says why
- Paste into the web terminal from the menu or with Shift+Insert
- A new glass look, shared with Arc Control
- **DSM updates are handled on the next start.** If DSM updates itself, Arx notices, patches the update's boot files and starts DSM — no rebuild and no network needed
- **Network at a glance.** Every connection with the address, gateway and DNS it has right now. In advanced mode each card can get a static address, used by Arx and DSM alike. The address belongs to the card, not to a name like eth0, and eth0 in Arx is eth0 in DSM
- **Tested on more hardware.** Arx has now been run on a small set of real machines and VMs, not only VMware
- Everything in the Addons section below applies to Arx as well — sleeping disks, M.2 cards, drive compatibility and more
- Notifications now say which loader booted DSM, e.g. "DSM (Arx 1.0.1) is running @ …"
- LED control and notifications find Arx's settings, so UGREEN LEDs and Arc Control's alerts work on Arx too
- The documentation now covers signing in, the boot menu, network, advanced mode, power and fans

**Addons (Arc & Arx)**

**Disks Can Sleep Again**
- **SATA disks spin down again.** A disk temperature sensor asked the disks for their temperature every few seconds (for the fan curve), which kept them awake around the clock. DSM reads disk temperatures itself, so the sensor is no longer used
- A disk check that was meant to leave sleeping disks alone woke them up first. Fixed
- powersched wrote a log line every minute, which kept every data disk awake. It is now filtered out (reducelogs)

**Disks & Storage Manager**
- **Generic M.2 adapter cards work properly** (QNAP QM2 and other ASM2824-based cards). DSM mistook them for a Synology FX2422N, so the drives got no M.2 slot or showed as "unverified". They now show up as normal M.2 drives. addincards is only needed for Synology's own cards now
- **Onboard SATA comes first.** On machines with onboard SATA plus an HBA, the onboard disks could end up as Drive 7–10 behind the HBA. Now it is onboard first, then HBAs
- Disks behind an HBA are ordered by their bay and keep matching their slot
- **Faster boot.** Several services waited 30 seconds each — about a minute in total — for disks that were already there. Most noticeable on VMs (VMware, VirtIO) and on the first boot after an install or model change
- **Fixed a startup conflict that could leave your storage pool unassembled and all packages stopped.** It was caused by the apppatch addon, which has been removed
- Storage Manager's disk panel and the compatibility checks now wait until all disks are mapped, so a slow disk is no longer skipped until the next boot
- Drives no longer show as unsupported on DSM 7.4
- Disks that take long to spin up are no longer missed at boot

**Drive Compatibility (hdddb)**
- **Drives no longer flip back to "Not verified" after the first boot.** DSM installs an online update pack during the first boot that overwrote hdddb's changes. hdddb now runs after it
- **diskcompat is now part of hdddb** — one addon instead of two. Configs that still list diskcompat keep building
- The check no longer fails because of drives that are not even in your NAS
- On a first boot the check could fail because DSM's storage service was not ready yet. It now waits and retries
- No more "dhm_tool is not installed" / IronWolf errors in the log
- Every run is written to /var/log/hdddb.log, so problems during a first boot can still be looked at afterwards

**Notifications**
- **All settings are in Arc Control now** — alerts, limits and DSM's own notifications. Only the update and boot alerts are on by default
- One daily update check replaces updatenotify's reminder every two hours

**Network (DSM)**
- **Static IPs in DSM fixed:** they now work with Open vSwitch (the address used to land on eth0) and bonds, each card goes back to DHCP when its static address is removed, and DNS and gateway are no longer lost
- sortnetif is always installed now and no longer listed in the addon selection; netfix was removed
- **Hyper-V: DSM could start without eth0.** Fixed
- "Reboot to loader" now also works from the DSM installer and from recovery mode

**After DSM Updates**
- **Addons no longer put back files from an older DSM version.** After a DSM update or a model change, several addons restored a backup taken on the old release. Backups are now tied to the DSM version they came from
- **No more 502 errors on the login page at boot** (cpuinfo), and an old web server config no longer comes back after a DSM update
- DSM config backups (dsmconfigbackup) are now stored on the loader's third partition, old ones are cleaned up properly, and a failed unmount can no longer wipe the loader partition

**Hardware**
- UGREEN iDX6011 Pro: the new fan driver is loaded automatically (see Custom Kernel)

**Custom Kernel (epyc7002 / epyc7003 / geminilakenk / icelaked / r1000nk / v1000nk)**

**Two New Platforms**
- **epyc7003 and icelaked** now get the custom kernel too (DSM 7.4 only). Both keep what makes them different in Synology's own kernel — epyc7003 its SAS HBA and multipath support, icelaked its Intel sensors and IOMMU — and get the same extras as epyc7002 on top: GPU drivers, Realtek network cards and more
- **epyc7002 can use the custom kernel on DSM 7.2** as well

**Based on DSM 7.4-90080, with 5,000 Linux Fixes**
- **The custom kernel now uses Synology's DSM 7.4-90080 kernel source.** The old 7.4 build tools were pulled by Synology and can no longer be downloaded
- **About 5,000 fixes from the Linux long-term branch** are now included — security and stability fixes for filesystems (btrfs, ext4), networking, USB, storage and more, collected from 2021 to today. A handful were left out on purpose, because they would break DSM's own prebuilt drivers
- **Fixed crashes that came with these fixes in 26.10.24.** A few of them did not fit DSM's own prebuilt parts — snapshots and LUNs could crash, and so could parts of networking. They are taken out again
- **Realtek (r8125, r8126, r8127, r8168) and QLogic network cards work in the DSM installer.** They could fail to load while installing DSM

**Virtual Machines**
- **Proxmox's default LSI SCSI controller** (LSI 53C895A/53C810) and QEMU's AM53C974 are now supported
- **Windows VMs in Virtual Machine Manager are more stable.** Two fixes for Windows guests that could crash with a blue screen (0x0A) or hang
- When a VM touches a CPU feature the hypervisor does not know, it is now logged, so blue screens like 0x3D on newer hosts can finally be traced

**Thunderbolt / USB4**
- **Thunderbolt now starts on Intel Tiger Lake and newer** (Alder Lake, Raptor Lake, Meteor Lake, Arrow Lake). The controller was found but never came up
- **AMD USB4 hosts (Ryzen AI / Strix) work.** They were detected, then stopped responding after the first packet
- On AMD, devices plugged in after boot are detected now, and no longer fall back to a slower mode

**Fans**
- **Fan control for the UGREEN iDX6011 and iDX6011 Pro** — DSM could not drive their fans at all. The Pro's fans were also hidden in DSM, because the model name is replaced at boot; the driver now reads the real one
- **Fan control for the Minisforum N5, N5 Pro and N5 Air** *(untested on the hardware)*

**Network & USB**
- **Aquantia/Marvell AQC 10GbE cards** no longer log "Driver has suspect GRO implementation" and TCP behaves as it should. Same speed as before; the hardware feature behind it is just off by default now
- **Mellanox cards:** a leftover DSM driver could mix with ours and crash once a Mellanox card was fitted. Fixed
- **Many more USB serial adapters** (USB-to-RS232/RS485 dongles) and **LTE/GSM modems** for SMS gateways. Zigbee, Thread and Z-Wave sticks were already supported
- eMMC tools (like mmc-utils) work again instead of failing on every multi-command request

**Graphics**
- **Graphics driver backport (Apex) updated** to `2026.02.3`
- **AMD Ryzen AI 300 (Strix Point) and Ryzen AI 9 465–475 (Gorgon Point):** the missing driver support and firmware have been added *(untested on the hardware)*. Strix Halo, Krackan Point and RDNA 4 are not supported yet
- **Intel Arrow Lake** graphics runs on the i915 driver *(untested)*. Lunar Lake and Panther Lake still are not supported

**Closer to Synology's Own Kernel**
- Drivers that Synology builds into its kernel — CPU temperature, SMBus, the USB controller on r1000nk/v1000nk — are now built in again instead of being separate modules
- Loop devices are available right from the start

**Good to Know**
- PS/2 keyboard support is no longer included, to match Synology's kernel — this mainly affects VM consoles that emulate a PS/2 keyboard
- There is no longer a framebuffer console inside DSM (also on Hyper-V and Xen). Hardware transcoding through the GPU is not affected
- **IDE disks are not supported** — DSM itself has no IDE support, so the loaders no longer show IDE disks either. In Proxmox/QEMU, attach your disks as SATA, SCSI or VirtIO; on Hyper-V, use a Generation 2 VM; on bare metal, set the SATA controller to AHCI

**Tools**

**Arc/Arx Flash — new**
- **Flash** writes Arc or Arx to a USB stick. **Update** puts a newer release on an existing loader stick and keeps its settings, the DSM partition and your files
- One file, nothing to install — Windows, macOS (Apple silicon and Intel) and Linux
- Checks for its own updates

**Arc Control 5.0**
- **System Health on the Overview.** One card shows whether anything needs attention — temperatures, disks, storage and RAID. A warning can be cleared and only comes back if it gets worse
- **Storage checks.** "Check all data" reads every file on a volume, shows its progress and can be stopped. Damaged files are listed by name, old errors are shown in amber and only new ones in red, and errors that need nothing done can be cleared
- **System History:** charts from 1 hour to 30 days, collected in the background
- **Your own dashboard:** cards can be moved and resized on the Overview, Monitoring and Health & History pages
- **The widget** lets you choose its rows, shows System Health, fan, disk and NVMe temperatures and the network, and updates itself
- **Alerts with your own limits.** DSM's notification settings now live here: alerts, their limits, webhook and Discord. Only the update and boot alerts are on by default
- **Backups:** snapshots of the loader configuration, the encryption key, DSM's config backup and a full image of the loader stick
- **Driver Check** on the Debug tab shows which hardware has a driver
- Fewer false alarms: a disk is only reported as failing when it fails its own self-check, and messages from DSM's start no longer count as disk errors
- Disks stay asleep while Arc Control is open, and Standby is shown correctly
- The GPU card shows the real clock speed, and Standby while an Intel GPU sleeps
- Sign in with SSO and with directory (domain/LDAP) administrators
- A read-only monitoring API, with an example for ioBroker
- Loader updates show their release notes properly, the progress bar only moves forward, and Arx's Update & Rebuild no longer says "Finish" before the rebuild is done
- Click a disk's name to see its UUID. The M.2 preview in Storage Manager is no longer blocked by ad blockers
- A new glass look, plain language everywhere and more help

**Arc Utils**
- App Installer 1.6.10: fix for Surveillance Station 9.3.0, MailPlus Server 4.0.1 added, Active Backup for Business 3.2.2
- The benchmark script recognises Arx

**Included**
- Arc 4.2.1, Arx 1.1.1, Addons 26.10.27, Modules 26.10.19, LKMs 26.10.18, Custom 26.10.27, Arc Control 5.0.24, Arc/Arx Flash 1.0.4 (new)

## 1.0.9

*2026-10-27*, released with Arc 4.2.1.

*Four weeks of making things just work: a static IP for every network card, disks that finally go to sleep, a "Format Disks" that really starts fresh, notifications rebuilt from the ground up, a custom kernel choice that sticks, and an end to the "Welcome back" loop. Arc Control becomes a health monitor for your NAS, Arx gets its first numbered releases, and there is a new tool to flash and update your loader stick.*

**Arc: Network**
- **A static IP for every network card — for the loader and for DSM.** Each card can stay on DHCP or get a fixed address. Arc checks address, netmask and gateway before saving, and you can apply it right away or with the next reboot
- **A static address in the loader now really sticks.** Before, the loader's DHCP client quietly put its own address back
- **Network card order is always on.** Every port keeps the same name (eth0, eth1 …) in the loader and in DSM. Cards are sorted by where they sit in the machine, USB adapters last. The NIC Order menu shows up whenever there is more than one card, and configuring no longer asks about it
- **Netfix is gone** — it is not needed anymore, since all of the above is now the default. Existing configs are cleaned up automatically
- Cards in higher slots (0a, 0b …) are no longer sorted in front of slot 09
- **Faster start with several network cards.** The loader now waits for all cards at the same time instead of one after the other, 60 seconds at most. A connected card that gets no address no longer holds up the start. If your network is slow to hand out addresses, the wait can be set to 90 or 120 seconds in the menu
- **Every card in DSM gets its own MAC address.** Two cards could end up with each other's MAC in DSM. Machines with more than four network cards now get all their MAC addresses in DSM, not just the first four

**Arc: Updates**
- **Update Loader now also updates the boot manager (GRUB)**, not just its menu
- **Updates run unattended from start to finish.** Two places could still stop and wait for someone at the screen — asking for MAC addresses, or after a failed download. If a download or check fails, Arc now says why and simply starts DSM with the build it already has. Failed downloads are retried
- **After a loader update, all modules of the new release are selected.** Before, the next build asked for modules that no longer existed and missed new ones
- **Offline Mode no longer switches itself on.** It was decided by a GitHub check that only allows 60 requests per hour, so a loader with internet could come up "offline" — and switching it off in the menu turned it right back on. Arc now checks once per boot, and your choice sticks
- Timezones with two slashes (like America/Argentina/Buenos_Aires) are set correctly

**Arc: Install & Disks**
- **"Format Disks" now really wipes the disks.** Old partition tables and RAID information were left behind, so the DSM installer found the old system, kept its settings and skipped installing the built-in packages — Storage Manager included. Disks are now wiped completely, the same way Arx does it
- DSM's extended partition (the one that holds your data partition) is no longer offered for formatting on its own — wiping it would have destroyed the data inside
- **No more "Welcome back" loop.** If DSM was installed from its own online download (no .pat uploaded), it failed a version check on every boot and showed "Welcome back" with Restore — and Restore did not help. Fixed (found on Arx, fixed in both)
- DSM config backups are read from their new location; backups made by older versions can still be downloaded
- **Clone Loader works like Arx now.** It copies the whole loader disk as it is, only offers disks that can take it, and tells you when a copy fails instead of reporting success
- **Rebuilding from Arc Control no longer ends in "Disk not installed".** A rebuild started from inside DSM could leave every addon unable to start. Fixed in Arc and Arc Control

**Arc: Custom Kernel & Models**
- **Your custom kernel choice is kept when you change the DSM version.** Before, it quietly went back to Synology's kernel. It now only does that if the new version has no custom kernel
- The menu always shows the kernel that will really be used
- epyc7003 and icelaked can choose the custom kernel on DSM 7.4, and epyc7002 now on DSM 7.2 as well
- **There is one custom kernel now: legacy.** "full" and "upstreamed" are gone; configs that used them switch to legacy automatically
- **Random serial numbers and MAC addresses look like real ones.** For models without Arc Patch, they now follow Synology's own pattern for that model
- RAID and SCSI controllers are shown as experimental on all Linux 5.x models, and HBAs no longer show a warning there

**Arc: Boot**
- **Machines no longer get stuck at the boot menu.** On boards with a serial port and nothing connected to it, electrical noise could stop the countdown. The menu is still shown on serial, but only the keyboard can interrupt it
- **New "DSM (Arc <version>) is booting" message** right before DSM starts. Webhook and Discord messages give up after 15 seconds, so an unreachable server can never hold up the boot
- Fixed a build step that could fail while preparing the kernel (thanks to **Sven Dreier**)

**Arc: Notifications**
- **Webhooks from DSM work again.** The setting was read from the wrong place, so DSM never sent one. Discord webhooks are fixed as well
- **Notifications are now built in** and replace the old notify and updatenotify addons. They are always installed; old configs are cleaned up automatically
- **The loader's webhook/Discord settings are only for the loader's own messages** (before DSM is running) and no longer need a rebuild. Where DSM sends its notifications is now set in Arc Control

**Arc: Web UI**
- **A new look**, shared with Arx and Arc Control: a cleaner sidebar with line icons, rounder cards and dialogs, and a new sign-in page
- The file manager matches the new look and follows the light/dark switch
- Dark mode no longer flashes white while the page loads

**Arc: Cleanup**
- An addon that is not available for your platform is now really removed from the config, instead of being looked for again on every build
- diskcompat is no longer a default addon — it is part of hdddb now
- The .vhd download is gone. For Hyper-V use the .vhdx, or one of the other images

**Arx**

*Arx — the evolution of Arc, set up entirely in the browser — got its first numbered release and is at 1.1.0 now.*

- **Arx 1.0.0.** Arx moved from date versions (26.10.xx) to numbered releases. DSM systems built with a date-versioned Arx are told about the new releases too
- **Your own serial number and MAC addresses.** In advanced mode you choose: Arc Patch, a random serial and MACs, or your own. Your own MACs are set per connection on the Network page
- **More models:** epyc7003 and icelaked (marked beta), and the remaining geminilakenk, r1000nk and v1000nk models — all without Arc Patch
- Arx only offers DSM versions it can really start: 7.4.0 and newer, on epyc7003 and icelaked 7.4.1 and newer
- **Back up and restore the hardware key** (DSM Options, advanced mode). A new loader stick needs it to unlock DSM's encrypted shared folders
- **DSM Recovery Mode**, as in Arc — in the boot menu and in the power menu. Reinstall and Recovery are only offered when there is a current build
- **Older CPUs start again**, like the Intel Atom D2550 or the AMD CPU in the HP N54L
- **The power button works again**
- Some network cards had no link in Arx on UEFI machines (for example Intel 10GbE on a Dell R340). Fixed
- Arx waits up to 60 seconds for an address instead of 20, and a connected card without an address no longer holds up the start. More than four network cards all get their MAC addresses in DSM
- Downloads check the connection first and name the server if it cannot be reached, stop when they stall, and show their speed
- If the rebuild after a DSM update fails, the page now says why
- Paste into the web terminal from the menu or with Shift+Insert
- A new glass look, shared with Arc Control
- **DSM updates are handled on the next start.** If DSM updates itself, Arx notices, patches the update's boot files and starts DSM — no rebuild and no network needed
- **Network at a glance.** Every connection with the address, gateway and DNS it has right now. In advanced mode each card can get a static address, used by Arx and DSM alike. The address belongs to the card, not to a name like eth0, and eth0 in Arx is eth0 in DSM
- **Tested on more hardware.** Arx has now been run on a small set of real machines and VMs, not only VMware
- Everything in the Addons section below applies to Arx as well — sleeping disks, M.2 cards, drive compatibility and more
- Notifications now say which loader booted DSM, e.g. "DSM (Arx 1.0.1) is running @ …"
- LED control and notifications find Arx's settings, so UGREEN LEDs and Arc Control's alerts work on Arx too
- The documentation now covers signing in, the boot menu, network, advanced mode, power and fans

**Addons (Arc & Arx)**

**Disks Can Sleep Again**
- **SATA disks spin down again.** A disk temperature sensor asked the disks for their temperature every few seconds (for the fan curve), which kept them awake around the clock. DSM reads disk temperatures itself, so the sensor is no longer used
- A disk check that was meant to leave sleeping disks alone woke them up first. Fixed
- powersched wrote a log line every minute, which kept every data disk awake. It is now filtered out (reducelogs)

**Disks & Storage Manager**
- **Generic M.2 adapter cards work properly** (QNAP QM2 and other ASM2824-based cards). DSM mistook them for a Synology FX2422N, so the drives got no M.2 slot or showed as "unverified". They now show up as normal M.2 drives. addincards is only needed for Synology's own cards now
- **Onboard SATA comes first.** On machines with onboard SATA plus an HBA, the onboard disks could end up as Drive 7–10 behind the HBA. Now it is onboard first, then HBAs
- Disks behind an HBA are ordered by their bay and keep matching their slot
- **Faster boot.** Several services waited 30 seconds each — about a minute in total — for disks that were already there. Most noticeable on VMs (VMware, VirtIO) and on the first boot after an install or model change
- **Fixed a startup conflict that could leave your storage pool unassembled and all packages stopped.** It was caused by the apppatch addon, which has been removed
- Storage Manager's disk panel and the compatibility checks now wait until all disks are mapped, so a slow disk is no longer skipped until the next boot
- Drives no longer show as unsupported on DSM 7.4
- Disks that take long to spin up are no longer missed at boot

**Drive Compatibility (hdddb)**
- **Drives no longer flip back to "Not verified" after the first boot.** DSM installs an online update pack during the first boot that overwrote hdddb's changes. hdddb now runs after it
- **diskcompat is now part of hdddb** — one addon instead of two. Configs that still list diskcompat keep building
- The check no longer fails because of drives that are not even in your NAS
- On a first boot the check could fail because DSM's storage service was not ready yet. It now waits and retries
- No more "dhm_tool is not installed" / IronWolf errors in the log
- Every run is written to /var/log/hdddb.log, so problems during a first boot can still be looked at afterwards

**Notifications**
- **All settings are in Arc Control now** — alerts, limits and DSM's own notifications. Only the update and boot alerts are on by default
- One daily update check replaces updatenotify's reminder every two hours

**Network (DSM)**
- **Static IPs in DSM fixed:** they now work with Open vSwitch (the address used to land on eth0) and bonds, each card goes back to DHCP when its static address is removed, and DNS and gateway are no longer lost
- sortnetif is always installed now and no longer listed in the addon selection; netfix was removed
- **Hyper-V: DSM could start without eth0.** Fixed
- "Reboot to loader" now also works from the DSM installer and from recovery mode

**After DSM Updates**
- **Addons no longer put back files from an older DSM version.** After a DSM update or a model change, several addons restored a backup taken on the old release. Backups are now tied to the DSM version they came from
- **No more 502 errors on the login page at boot** (cpuinfo), and an old web server config no longer comes back after a DSM update
- DSM config backups (dsmconfigbackup) are now stored on the loader's third partition, old ones are cleaned up properly, and a failed unmount can no longer wipe the loader partition

**Hardware**
- UGREEN iDX6011 Pro: the new fan driver is loaded automatically (see Custom Kernel)

**Custom Kernel (epyc7002 / epyc7003 / geminilakenk / icelaked / r1000nk / v1000nk)**

**Two New Platforms**
- **epyc7003 and icelaked** now get the custom kernel too (DSM 7.4 only). Both keep what makes them different in Synology's own kernel — epyc7003 its SAS HBA and multipath support, icelaked its Intel sensors and IOMMU — and get the same extras as epyc7002 on top: GPU drivers, Realtek network cards and more
- **epyc7002 can use the custom kernel on DSM 7.2** as well

**Based on DSM 7.4-90080, with 5,000 Linux Fixes**
- **The custom kernel now uses Synology's DSM 7.4-90080 kernel source.** The old 7.4 build tools were pulled by Synology and can no longer be downloaded
- **About 5,000 fixes from the Linux long-term branch** are now included — security and stability fixes for filesystems (btrfs, ext4), networking, USB, storage and more, collected from 2021 to today. A handful were left out on purpose, because they would break DSM's own prebuilt drivers
- **Fixed crashes that came with these fixes in 26.10.24.** A few of them did not fit DSM's own prebuilt parts — snapshots and LUNs could crash, and so could parts of networking. They are taken out again
- **Realtek (r8125, r8126, r8127, r8168) and QLogic network cards work in the DSM installer.** They could fail to load while installing DSM

**Virtual Machines**
- **Proxmox's default LSI SCSI controller** (LSI 53C895A/53C810) and QEMU's AM53C974 are now supported
- **Windows VMs in Virtual Machine Manager are more stable.** Two fixes for Windows guests that could crash with a blue screen (0x0A) or hang
- When a VM touches a CPU feature the hypervisor does not know, it is now logged, so blue screens like 0x3D on newer hosts can finally be traced

**Thunderbolt / USB4**
- **Thunderbolt now starts on Intel Tiger Lake and newer** (Alder Lake, Raptor Lake, Meteor Lake, Arrow Lake). The controller was found but never came up
- **AMD USB4 hosts (Ryzen AI / Strix) work.** They were detected, then stopped responding after the first packet
- On AMD, devices plugged in after boot are detected now, and no longer fall back to a slower mode

**Fans**
- **Fan control for the UGREEN iDX6011 and iDX6011 Pro** — DSM could not drive their fans at all. The Pro's fans were also hidden in DSM, because the model name is replaced at boot; the driver now reads the real one
- **Fan control for the Minisforum N5, N5 Pro and N5 Air** *(untested on the hardware)*

**Network & USB**
- **Aquantia/Marvell AQC 10GbE cards** no longer log "Driver has suspect GRO implementation" and TCP behaves as it should. Same speed as before; the hardware feature behind it is just off by default now
- **Mellanox cards:** a leftover DSM driver could mix with ours and crash once a Mellanox card was fitted. Fixed
- **Many more USB serial adapters** (USB-to-RS232/RS485 dongles) and **LTE/GSM modems** for SMS gateways. Zigbee, Thread and Z-Wave sticks were already supported
- eMMC tools (like mmc-utils) work again instead of failing on every multi-command request

**Graphics**
- **Graphics driver backport (Apex) updated** to `2026.02.3`
- **AMD Ryzen AI 300 (Strix Point) and Ryzen AI 9 465–475 (Gorgon Point):** the missing driver support and firmware have been added *(untested on the hardware)*. Strix Halo, Krackan Point and RDNA 4 are not supported yet
- **Intel Arrow Lake** graphics runs on the i915 driver *(untested)*. Lunar Lake and Panther Lake still are not supported

**Closer to Synology's Own Kernel**
- Drivers that Synology builds into its kernel — CPU temperature, SMBus, the USB controller on r1000nk/v1000nk — are now built in again instead of being separate modules
- Loop devices are available right from the start

**Good to Know**
- PS/2 keyboard support is no longer included, to match Synology's kernel — this mainly affects VM consoles that emulate a PS/2 keyboard
- There is no longer a framebuffer console inside DSM (also on Hyper-V and Xen). Hardware transcoding through the GPU is not affected
- **IDE disks are not supported** — DSM itself has no IDE support, so the loaders no longer show IDE disks either. In Proxmox/QEMU, attach your disks as SATA, SCSI or VirtIO; on Hyper-V, use a Generation 2 VM; on bare metal, set the SATA controller to AHCI

**Tools**

**Arc/Arx Flash — new**
- **Flash** writes Arc or Arx to a USB stick. **Update** puts a newer release on an existing loader stick and keeps its settings, the DSM partition and your files
- One file, nothing to install — Windows, macOS (Apple silicon and Intel) and Linux
- Checks for its own updates

**Arc Control 5.0**
- **System Health on the Overview.** One card shows whether anything needs attention — temperatures, disks, storage and RAID. A warning can be cleared and only comes back if it gets worse
- **Storage checks.** "Check all data" reads every file on a volume, shows its progress and can be stopped. Damaged files are listed by name, old errors are shown in amber and only new ones in red, and errors that need nothing done can be cleared
- **System History:** charts from 1 hour to 30 days, collected in the background
- **Your own dashboard:** cards can be moved and resized on the Overview, Monitoring and Health & History pages
- **The widget** lets you choose its rows, shows System Health, fan, disk and NVMe temperatures and the network, and updates itself
- **Alerts with your own limits.** DSM's notification settings now live here: alerts, their limits, webhook and Discord. Only the update and boot alerts are on by default
- **Backups:** snapshots of the loader configuration, the encryption key, DSM's config backup and a full image of the loader stick
- **Driver Check** on the Debug tab shows which hardware has a driver
- Fewer false alarms: a disk is only reported as failing when it fails its own self-check, and messages from DSM's start no longer count as disk errors
- Disks stay asleep while Arc Control is open, and Standby is shown correctly
- The GPU card shows the real clock speed, and Standby while an Intel GPU sleeps
- Sign in with SSO and with directory (domain/LDAP) administrators
- A read-only monitoring API, with an example for ioBroker
- Loader updates show their release notes properly, the progress bar only moves forward, and Arx's Update & Rebuild no longer says "Finish" before the rebuild is done
- Click a disk's name to see its UUID. The M.2 preview in Storage Manager is no longer blocked by ad blockers
- A new glass look, plain language everywhere and more help

**Arc Utils**
- App Installer 1.6.10: fix for Surveillance Station 9.3.0, MailPlus Server 4.0.1 added, Active Backup for Business 3.2.2
- The benchmark script recognises Arx

**Included**
- Arc 4.2.1, Arx 1.1.1, Addons 26.10.27, Modules 26.10.19, LKMs 26.10.18, Custom 26.10.27, Arc Control 5.0.24, Arc/Arx Flash 1.0.4 (new)

## 1.0.8

*2026-10-26*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.0.7

*2026-10-26*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.0.6

*2026-10-26*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.0.5

*2026-10-25*, released with Arc 4.1.3.

*Four weeks of making things just work: a static IP for every network card, disks that finally go to sleep, a "Format Disks" that really starts fresh, notifications rebuilt from the ground up, and an end to the "Welcome back" loop. Arx gets its first numbered release, and there is a new tool to flash and update your loader stick.*

**Arc: Network**
- **A static IP for every network card — for the loader and for DSM.** Each card can stay on DHCP or get a fixed address. Arc checks address, netmask and gateway before saving, and you can apply it right away or with the next reboot
- **A static address in the loader now really sticks.** Before, the loader's DHCP client quietly put its own address back
- **Network card order is always on.** Every port keeps the same name (eth0, eth1 …) in the loader and in DSM. Cards are sorted by where they sit in the machine, USB adapters last. The NIC Order menu shows up whenever there is more than one card, and configuring no longer asks about it
- **Netfix is gone** — it is not needed anymore, since all of the above is now the default. Existing configs are cleaned up automatically
- Cards in higher slots (0a, 0b …) are no longer sorted in front of slot 09

**Arc: Updates**
- **Update Loader now also updates the boot manager (GRUB)**, not just its menu
- **Updates run unattended from start to finish.** Two places could still stop and wait for someone at the screen — asking for MAC addresses, or after a failed download. If a download or check fails, Arc now says why and simply starts DSM with the build it already has. Failed downloads are retried
- **After a loader update, all modules of the new release are selected.** Before, the next build asked for modules that no longer existed and missed new ones
- **Offline Mode no longer switches itself on.** It was decided by a GitHub check that only allows 60 requests per hour, so a loader with internet could come up "offline" — and switching it off in the menu turned it right back on. Arc now checks once per boot, and your choice sticks
- Timezones with two slashes (like America/Argentina/Buenos_Aires) are set correctly

**Arc: Install & Disks**
- **"Format Disks" now really wipes the disks.** Old partition tables and RAID information were left behind, so the DSM installer found the old system, kept its settings and skipped installing the built-in packages — Storage Manager included. Disks are now wiped completely, the same way Arx does it
- DSM's extended partition (the one that holds your data partition) is no longer offered for formatting on its own — wiping it would have destroyed the data inside
- **No more "Welcome back" loop.** If DSM was installed from its own online download (no .pat uploaded), it failed a version check on every boot and showed "Welcome back" with Restore — and Restore did not help. Fixed (found on Arx, fixed in both)
- DSM config backups are read from their new location; backups made by older versions can still be downloaded

**Arc: Boot**
- **Machines no longer get stuck at the boot menu.** On boards with a serial port and nothing connected to it, electrical noise could stop the countdown. The menu is still shown on serial, but only the keyboard can interrupt it
- **New "DSM (Arc <version>) is booting" message** right before DSM starts. Webhook and Discord messages give up after 15 seconds, so an unreachable server can never hold up the boot
- Fixed a build step that could fail while preparing the kernel (thanks to **Sven Dreier**)

**Arc: Notifications**
- **Webhooks from DSM work again.** The setting was read from the wrong place, so DSM never sent one. Discord webhooks are fixed as well
- **Notifications are now built in** and replace the old notify and updatenotify addons. They are always installed; old configs are cleaned up automatically
- **The loader's webhook/Discord settings are only for the loader's own messages** (before DSM is running) and no longer need a rebuild. Where DSM sends its notifications is now set in Arc Control

**Arc: Web UI**
- **A new look**, shared with Arx and Arc Control: a cleaner sidebar with line icons, rounder cards and dialogs, and a new sign-in page
- The file manager matches the new look and follows the light/dark switch
- Dark mode no longer flashes white while the page loads

**Arc: Cleanup**
- An addon that is not available for your platform is now really removed from the config, instead of being looked for again on every build
- diskcompat is no longer a default addon — it is part of hdddb now

**Arx**

*Arx — the evolution of Arc, set up entirely in the browser — got its first numbered release and five updates since.*

- **Arx 1.0.0.** Arx moved from date versions (26.10.xx) to numbered releases. DSM systems built with a date-versioned Arx are told about the new releases too
- **DSM updates are handled on the next start.** If DSM updates itself, Arx notices, patches the update's boot files and starts DSM — no rebuild and no network needed
- **Network at a glance.** Every connection with the address, gateway and DNS it has right now. In advanced mode each card can get a static address, used by Arx and DSM alike. The address belongs to the card, not to a name like eth0, and eth0 in Arx is eth0 in DSM
- **Tested on more hardware.** Arx has now been run on a small set of real machines and VMs, not only VMware
- Everything in the Addons section below applies to Arx as well — sleeping disks, M.2 cards, drive compatibility, push service and more
- Notifications now say which loader booted DSM, e.g. "DSM (Arx 1.0.1) is running @ …"
- LED control and notifications find Arx's settings, so UGREEN LEDs and Arc Control's alerts work on Arx too
- The documentation now covers signing in, the boot menu, network, advanced mode, power and fans

**Addons (Arc & Arx)**

**Disks Can Sleep Again**
- **SATA disks spin down again.** A disk temperature sensor asked the disks for their temperature every few seconds (for the fan curve), which kept them awake around the clock. DSM reads disk temperatures itself, so the sensor is no longer used
- A disk check that was meant to leave sleeping disks alone woke them up first. Fixed
- powersched wrote a log line every minute, which kept every data disk awake. It is now filtered out (reducelogs)

**Disks & Storage Manager**
- **Generic M.2 adapter cards work properly** (QNAP QM2 and other ASM2824-based cards). DSM mistook them for a Synology FX2422N, so the drives got no M.2 slot or showed as "unverified". They now show up as normal M.2 drives. addincards is only needed for Synology's own cards now
- **Onboard SATA comes first.** On machines with onboard SATA plus an HBA, the onboard disks could end up as Drive 7–10 behind the HBA. Now it is onboard first, then HBAs
- Disks behind an HBA are ordered by their bay and keep matching their slot
- **Faster boot.** Several services waited 30 seconds each — about a minute in total — for disks that were already there. Most noticeable on VMs (VMware, VirtIO) and on the first boot after an install or model change
- **Fixed a startup conflict that could leave your storage pool unassembled and all packages stopped.** It was caused by the apppatch addon, which has been removed
- Storage Manager's disk panel and the compatibility checks now wait until all disks are mapped, so a slow disk is no longer skipped until the next boot
- Drives no longer show as unsupported on DSM 7.4

**Drive Compatibility (hdddb)**
- **Drives no longer flip back to "Not verified" after the first boot.** DSM installs an online update pack during the first boot that overwrote hdddb's changes. hdddb now runs after it
- **diskcompat is now part of hdddb** — one addon instead of two. Configs that still list diskcompat keep building
- The check no longer fails because of drives that are not even in your NAS
- On a first boot the check could fail because DSM's storage service was not ready yet. It now waits and retries
- No more "dhm_tool is not installed" / IronWolf errors in the log
- Every run is written to /var/log/hdddb.log, so problems during a first boot can still be looked at afterwards

**Notifications**
- **All settings are in Arc Control now** — alerts, limits and DSM's own notifications. Only the update and boot alerts are on by default
- One daily update check replaces updatenotify's reminder every two hours

**Network (DSM)**
- **Static IPs in DSM fixed:** they now work with Open vSwitch (the address used to land on eth0) and bonds, each card goes back to DHCP when its static address is removed, and DNS and gateway are no longer lost
- sortnetif is always installed now and no longer listed in the addon selection; netfix was removed

**After DSM Updates**
- **Addons no longer put back files from an older DSM version.** After a DSM update or a model change, several addons restored a backup taken on the old release. Backups are now tied to the DSM version they came from
- **No more 502 errors on the login page at boot** (cpuinfo), and an old web server config no longer comes back after a DSM update
- DSM config backups (dsmconfigbackup) are now stored on the loader's third partition, old ones are cleaned up properly, and a failed unmount can no longer wipe the loader partition

**Hardware**
- UGREEN iDX6011 Pro: the new fan driver is loaded automatically (see Custom Kernel)

**Custom Kernel (epyc7002 / epyc7003 / geminilakenk / icelaked / r1000nk / v1000nk)**

**Two New Platforms**
- **epyc7003 and icelaked** now get the custom kernel too (DSM 7.4 only). Both keep what makes them different in Synology's own kernel — epyc7003 its SAS HBA and multipath support, icelaked its Intel sensors and IOMMU — and get the same extras as epyc7002 on top: GPU drivers, Realtek network cards and more

**Based on DSM 7.4-90080, with 5,000 Linux Fixes**
- **The custom kernel now uses Synology's DSM 7.4-90080 kernel source.** The old 7.4 build tools were pulled by Synology and can no longer be downloaded
- **About 5,000 fixes from the Linux long-term branch** are now included — security and stability fixes for filesystems (btrfs, ext4), networking, USB, storage and more, collected from 2021 to today. A handful were left out on purpose, because they would break DSM's own prebuilt drivers

**Virtual Machines**
- **IDE disks in Proxmox/QEMU and Hyper-V Gen1 no longer disappear in DSM.** The loader could see them but DSM had no driver for them. The same goes for Intel SATA controllers set to IDE/legacy mode
- **Proxmox's default LSI SCSI controller** (LSI 53C895A/53C810) and QEMU's AM53C974 are now supported
- **Windows VMs in Virtual Machine Manager are more stable.** Two fixes for Windows guests that could crash with a blue screen (0x0A) or hang
- When a VM touches a CPU feature the hypervisor does not know, it is now logged, so blue screens like 0x3D on newer hosts can finally be traced

**Thunderbolt / USB4**
- **Thunderbolt now starts on Intel Tiger Lake and newer** (Alder Lake, Raptor Lake, Meteor Lake, Arrow Lake). The controller was found but never came up
- **AMD USB4 hosts (Ryzen AI / Strix) work.** They were detected, then stopped responding after the first packet
- On AMD, devices plugged in after boot are detected now, and no longer fall back to a slower mode

**Fans**
- **Fan control for the UGREEN iDX6011 and iDX6011 Pro** — DSM could not drive their fans at all. The Pro's fans were also hidden in DSM, because the model name is replaced at boot; the driver now reads the real one
- **Fan control for the Minisforum N5, N5 Pro and N5 Air** *(untested on the hardware)*

**Network & USB**
- **Aquantia/Marvell AQC 10GbE cards** no longer log "Driver has suspect GRO implementation" and TCP behaves as it should. Same speed as before; the hardware feature behind it is just off by default now
- **Mellanox cards:** a leftover DSM driver could mix with ours and crash once a Mellanox card was fitted. Fixed
- **Many more USB serial adapters** (USB-to-RS232/RS485 dongles) and **LTE/GSM modems** for SMS gateways. Zigbee, Thread and Z-Wave sticks were already supported
- eMMC tools (like mmc-utils) work again instead of failing on every multi-command request

**Graphics**
- **Graphics driver backport (Apex) updated** to `2026.02.3`
- **AMD Ryzen AI 300 (Strix Point) and Ryzen AI 9 465–475 (Gorgon Point):** the missing driver support and firmware have been added *(untested on the hardware)*. Strix Halo, Krackan Point and RDNA 4 are not supported yet
- **Intel Arrow Lake** graphics runs on the i915 driver *(untested)*. Lunar Lake and Panther Lake still are not supported

**Closer to Synology's Own Kernel**
- Drivers that Synology builds into its kernel — CPU temperature, SMBus, the USB controller on r1000nk/v1000nk — are now built in again instead of being separate modules
- Loop devices are available right from the start

**Good to Know**
- PS/2 keyboard support is no longer included, to match Synology's kernel — this mainly affects VM consoles that emulate a PS/2 keyboard
- There is no longer a framebuffer console inside DSM (also on Hyper-V and Xen). Hardware transcoding through the GPU is not affected

**Tools**

**Arc/Arx Flash — new**
- **Flash** writes Arc or Arx to a USB stick. **Update** puts a newer release on an existing loader stick and keeps its settings, the DSM partition and your files
- One file, nothing to install — Windows, macOS (Apple silicon and Intel) and Linux
- Checks for its own updates

**Arc Control 5.0**
- DSM's notification settings now live here: alerts, their limits, webhook and Discord

**Arc Utils**
- App Installer 1.6.9: fix for Surveillance Station 9.3.0, MailPlus Server 4.0.1 added
- The benchmark script recognises Arx

**Included**
- Arc 4.1.3, Arx 1.0.5, Addons 26.10.25, Modules 26.10.19, LKMs 26.10.18, Custom 26.10.24, Arc Control 5.0.20, Arc/Arx Flash 1.0.4 (new)

## 1.0.4

*2026-10-22*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.0.3

*2026-10-18*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.0.2

*2026-10-16*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.0.1

*2026-10-12*

Bug fixes and updated dependencies; no separate notes for this release.

## 1.0.0

*2026-10-11*, released with Arc 4.1.0.

**DSM 7.3/7.4 Note**
Read before update to DSM 7.3/7.4:
- Starting with DSM 7.3, Synology will officially drop support for older hardware. (Missing movbe support by CPU)
- Starting with DSM 7.4, Synology will officially drop support for older hardware. (Missing movbe and bmi2 support by CPU)
- These changes are made by Synology and there are enough discussion around how they did to bypass this for their own "unsupported" systems

**Update Note**
For Loader before 4.0.0 and 4.0.0 beta:
- A full clean installation of DSM is RECOMMENDED but you can try to update it. (Don't forget to backup your Data before you format the disks!)
- It will be like a complete rebuild of Arc -> Replace Bootimage and reconfigure to get all working
- Reselect the model and configure again to add missing parts.
- DSM 7.0/7.1 is not supported by loader anymore

*A fix release, in three parts: disks that were missing or in the wrong bay, virtual machines that would not boot, and a menu that fought back. Plus two data-loss bugs found and closed, a simple way to choose your network card order, and a fresh look for the web interface.*

**Arc: Loader Disk**
- **The loader no longer touches the partition table of its own disk on every boot.** This could leave the loader read-only and, when it went wrong, left no hint as to why. The partition is big enough as it is, so all of the resizing is simply gone
- Cloning the loader to another disk now works properly

**Arc: Virtual Machines**
- **Hyper-V now uses direct boot instead of kexec.** Hyper-V and the loader were fighting over memory during the handover, which showed up much later as a random hang or crash deep inside DSM. Rebooting into DSM the normal way avoids the whole problem
- **VirtIO/SCSI virtual machines are no longer pushed out of the model list.** Any SCSI or RAID controller used to make every Linux 5.x model disappear unless you enabled "Show all" — virtual machines were hit hardest, since their disk controller is exactly that kind of device

**Arc: Menus**
- **The main menu no longer hangs when you press OK on a "===== Main =====" heading.** It also stopped throwing your cursor back to the top of the list every time — the menu now remembers where you were
- **The menu sizes itself to what is in it.** Opening Arc Options used to visibly jump the whole frame wider
- **Custom .dts files can be saved again.** A stray character in the file path meant the check always failed, so every edited .dts was rejected as "Not a valid dts file" no matter what was in it. It also stopped dropping a stray test.dtb wherever you happened to run the loader from
- "Rebuild Loader (existing)" is gone — **"Build Loader" now always builds clean.** The rebuild path only re-patched files that were already there, so a half-written file survived it. One entry, one predictable result
- The "Switching Kernel" message no longer wraps mid-sentence

**Arc: Network**
- **A static IP now actually gets its gateway.** If a DHCP default route was already in place, setting the gateway failed silently — you ended up with the right address and no route off the box
- **Choose which network card becomes eth0, eth1 and so on.** With the sortnetif addon selected, Arc asks once while you configure the loader, and a new **NIC Order** entry under Arc Options lets you change it later. Just pick the card for each slot — every card is shown with its driver, link state and IP, so plugging a cable into the port you want is the easiest way to spot it. Before, the order could only be set by hand-editing the config file
- **Changing the order takes effect on the next boot** — no rebuild needed

**Arc: Web UI**
- **The web interface restarts itself if it crashes.** On a headless box it is the only way in, and it used to stay down until the next reboot
- **The HTTP port dialog reads your actual port again.** It always showed 7080, so confirming the dialog silently reset a custom port — and switching back to 7080 never restarted the server
- **A fresh look.** The web interface now matches Arc Control and arx: calmer colours in light and dark mode, a cleaner sidebar and tidier dialogs. It also works better on a phone
- **Restart from the browser.** The power button in the header now offers Restart as well as Shut down
- **Your account in the corner.** Click your name in the header to change your password or sign out
- The Wiki link is now **Documentation**, and the FAQ entry was removed

**Arc: Cleanup**
- DSM version detection from /etc/VERSION was reading the wrong thing
- Update mode runs unattended instead of stopping to ask
- **Automated builds no longer get stuck waiting for someone to press OK** — for example when a DSM file is missing in offline mode. They stop with a clear message instead
- No more jq parse errors printed over the boot screen when GitHub rate-limits the update check
- An unused file is no longer written to the loader partition

**Arc: Addons**

**Arc: Data Loss — two fixed**
- **mountloader could delete straight through a mounted partition.** It force-unmounted, then deleted regardless — and a "lazy" unmount only detaches the *name*; the filesystem stays live underneath. This emptied p1 on a running system and took part of p2 with it. Unmounting is now retried properly, a partition that will not release is left alone and logged, and deletion only happens when nothing is mounted there. What is left behind is recoverable instead of gone
- The same pattern sat on the mount path, deleting the mount point right before mounting it. Also gone
- "mountLoaderDisk -all" never actually found the ramdisk — it looked for a filename the loader never writes — and reported success having extracted nothing

**Arc: Disks**
- **NVMe drives missing from Storage Manager.** Several separate faults, each of which silently dropped a drive: a controller address written two different ways so nothing matched, an empty-vs-empty comparison that discarded a real disk as if it were the loader, NVMe-only machines skipping the wait for late-appearing drives entirely (M.2 carrier cards), and everything past roughly 15 drives vanishing with nothing in the log. Every skip is now logged with the drive and the reason, so "some disks are missing" is finally diagnosable
- **Phantom NVMe bays** that inflated the panel count and could never fill are gone, and plugging in an NVMe no longer rebuilds and reshuffles the whole disk layout on a live system
- **Disks behind a SAS/HBA controller get their own bay again.** Storage Manager listed every one of them as "Disk 1" — right model, right size, right pool, but no slot identity. Twelve disks, one bay. Now each disk lands where it belongs
- **…and they stay in that bay.** A disk's bay now follows the cable it is plugged into, so it no longer moves to a different bay after a reboot or a drive swap
- **Disks that start slowly no longer disappear.** A drive that took a moment to spin up could be removed for the whole boot. Only empty card readers and empty USB dock bays are hidden now
- **Late SATA disks get a bay too** — for example with staggered spin-up or cards like JMB585/ASM1166
- **Disks on add-in controller cards and most M.2 slots are placed correctly**, including the default Proxmox q35 layout (thanks to **Milkreis** for PR #943). The disk layout is also no longer rebuilt over and over during boot
- **Storage Manager errors and a missing File Station after a disk change are fixed** — boot no longer stalls while the disk panel waits for Storage Manager
- M.2 slots on bare-metal machines point at the right slot again
- **An uploaded custom .dts stopped working once DSM was up.** It was saved where nothing ever read it back, so any later regeneration quietly overwrote your slot layout with an auto-generated one. It is now a real source that survives upgrades — and a .dts that fails to compile is kept as user_model.dts.bad instead of being deleted, so you still have the file to fix
- Disks that never got named correctly are picked up in a second pass, so they are no longer simply missing
- **NVMe and SATA no longer collide on epyc7003ntb**, which produced a broken device tree on mixed systems
- Fixed a crash in the recovery ramdisk that stopped the disk layout from being generated at all
- KVM guests now load their VirtIO storage drivers by name instead of hoping they are picked up automatically

**Arc: Network Card Order**
- **Interfaces swapping places between boots.** A USB-network-card rule was firing for *every* PCIe NIC too, and it ran the network setup per interface, straight from udev, while sortnetif was still renaming things. On machines whose NICs sit on separate PCI roots, eth2 and eth3 traded places from one boot to the next. Reported on 4.0.4, absent in 3.1.0 — the rule was added in between
- The rule now checks the bus properly *and* the script re-checks before doing anything, so a PCIe NIC stops short either way

**Arc: Cpuinfo / Resource Monitor**
- **GPU charts in Resource Monitor now actually work.** DSM hides them on non-DVA models; Arc supplies the data for NVIDIA, AMD and Intel, so the panels are unhidden
- **The GPU chart keeps updating** instead of freezing after the first reading
- **Large file uploads in DSM work again.** The earlier way of feeding the GPU chart got in their way; the chart now gets its data differently
- Nvidia cards are no longer listed as "NVIDIA NVIDIA GeForce ..."
- The change to DSM's web server config is now checked before it is applied and rolled back if anything is wrong, so a bad edit can never make DSM unreachable

**Arc: UGREEN LEDs**
- **Disk LEDs now follow the actual bay a disk sits in**, read from the hardware instead of a per-model table. An empty bay darkens *that* LED — bay 6 empty darkens disk6, not disk4 — and pulling one disk no longer shifts every LED behind it
- **disk5 and disk6 light up again on the DXP6800.** Boxes that split their bays across two disk controllers had the last two LEDs permanently dark
- **Every disk LED showed a neighbour's temperature colour** on the DXP6800 and DXP8800 — shifted by two bays, so six of six disks were wrong. Fixed
- **All remaining UGREEN models added**: DXP480T Plus, the DXP4800 family (Plus/Pro/GT), DX4600 Pro, DX4700+, DXP2800 (and GT), and iDX6011 (and Pro). This also gets the bay count right, so a 2-bay DXP2800 no longer looks for eight disks
- The LED control script can now be started through Arc's privilege helper
- **A new disk LED map saved in Arc Control takes effect right away** — the old one no longer keeps running alongside it

**Arc: Misc**
- The fan control task no longer starts out full of commented-out example lines that look exactly like real settings
- A platform-specific patch no longer runs on all 41 platforms

**Arc: LKMs (redpill)**

*This is where most of the work went. Nearly all of it is about disks showing up correctly.*

**Arc: Virtual Machines**
- **Hyper-V disks are found again.** With the loader on the synthetic SCSI controller, DSM rejected every disk and dropped into recovery mode with "No devices found". Hyper-V disks are now recognized and given proper bay information
- **VirtIO disks are visible on DSM 7.x / kernel 4.4 device-tree models** (DS920+ and friends) — they existed, they were just never placed in a bay
- **LEDs, beeps and boot progress work in a VM again.** The emulated serial port was being registered and then immediately thrown away, because the kernel went looking for real hardware at that address and found nothing. Every write to it failed, which DSM sees as the front-panel controller being broken

**Arc: HBA / SAS**
- **HBAs that report no port type work again.** An LSI HBA on SA6400/epyc7002 lost its disk completely — not renamed, not misplaced, simply never appearing as a disk at all. This was a regression from an earlier VirtIO fix
- **Disks behind a SAS expander keep their own slots** instead of all collapsing into one bay
- **No more "-1 °C" and "Loading..." for a disk.** On a SAS HBA, the disk that took longest to spin up lost its serial number and temperature for the whole boot — a different disk each time. Slow disks now get the time they need
- **USB data disks can now be presented as internal bays** on device-tree models, matching the usbinternal option that already worked elsewhere

**Arc: Disk Identity**
- **Disks that report no serial number get a stable one.** The old fallback used the disk name (sata1, sda), which changes when disks or controllers are re-ordered — DSM read that as a drive having been swapped out. The new one is derived from where the disk actually sits and does not move
- Those disks also stopped costing 2 seconds of waiting on every single query
- Fixed a memory-corruption bug in the firmware-version handling that could write over kernel data shared by the whole storage subsystem

**Arc: Stability**
- Fixed a crash where a disk-identification helper called itself in a loop and took down the boot as soon as one real SATA disk was present. The replacement was verified directly against the shipped DSM kernel
- Storage controllers are now identified by what they actually are, instead of by a hardcoded list of driver names that was always wrong somewhere
- Build fixes for the 5.10 platforms and for purley

**Arc: Build**
- Source and releases were split into separate repositories, matching how Arc Control is organized. Downloads stay where they always were

**Arc: Custom Kernel (epyc7002 / geminilakenk / r1000nk / v1000nk)**

**Arc: Crashes**
- **Fixed a kernel panic on Intel I225-V network cards.** A link flap during heavy transfers could take the whole system down; two upstream fixes are now included
- **Fixed a crash during CPU idle-state setup** where the kernel read from a pointer it never checked

**Arc: Hybrid CPUs (12th gen and newer, P-cores + E-cores)**
- **E-cores were advertising a higher maximum clock than P-cores** — and one they physically cannot reach. On an i5-14400 the E-cores claimed 4862 MHz against a real 3500 MHz ceiling. No core now advertises a clock it cannot hit
- **The kernel spent the first ~22 seconds of every boot using guessed core strengths** instead of the real ones, because the code that reads them ran too late to ever see them. The scheduler was balancing load on bad numbers for that whole window

**Arc: Network & GPU**
- **Intel X550/E610 virtual functions** now use Intel's own out-of-tree driver, matching the pairing Synology's own modules use — E610 VFs previously matched nothing at all and stayed unbound
- **AMD Ryzen Embedded (r1000nk/v1000nk) get the backported AMD graphics driver**, which fixes missing VA-API hardware transcoding on the Ryzen Embedded refreshes
- **Drivers that DSM loads itself work again** — Realtek r8168/r8125 network cards, QLogic cards, the Intel SMBus driver and HFS+ disks failed to load because a part they depend on was missing
- Intel iavf now actually builds — no iavf.ko had ever shipped, so an i40e card went out without its matching VF driver
- Display drivers that these boards have no output for were dropped, and the GPU config unified across all four platforms

**Arc: Virtual Machines**
- **Hyper-V integration support added** (hv_sock). This is the channel Hyper-V Integration Services and PowerShell Direct use — the host-to-guest connection that keeps working even when guest networking does not
- GPU passthrough to a VM is now supported on the kernel side
- The KVM and virtualization stack is now verified present on every platform, not just some

**Arc: Hardware**
- **ASM116x-based boxes power off properly.** The platform hardware module could not load, and DSM read that missing module as a hardware fault — loading the web UI triggered a shutdown. Fixes disk LED control on these boards as well

**Included**
- Arc 26.09.26, Addons 26.09.26, LKMs 26.09.20, Custom 26.09.25

