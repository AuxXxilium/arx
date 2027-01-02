# Release notes

What each Arx release brings, the newest first. Arx is released together with Arc; where the notes are shared, they are the same as Arc's for that day.

## Next

## 2.0.26

*2027-01-02*

**If you use fan control, build DSM again in the loader after this update.** Only then does DSM get the change. Your data and settings stay.

- **Fan control no longer takes over the IT8620E chip.** On some boards with it, for example from Gigabyte, the computer switched off at once when Arx took over the fans. On these boards the mainboard now always controls the fans; temperatures and speeds are still shown.
- **The loader's page opens again without a network card.** When no network card was found, the first page stopped loading. It now says what is missing.

## 2.0.25

*2027-01-02*

**If you use the custom kernel, build DSM again in the loader after this update.** Only then does DSM get the corrected kernel. Your data and settings stay.

- **Important for ext4: a fault of the custom kernel could lose data.** It concerns the custom kernels for the 5.x platforms (for example SA6400, DS425+, DS1825+) since October 2026. When a program wrote to ext4 directly to the drive, past the memory (`O_DIRECT`), one block after the other, every block landed in the same place, without an error. Btrfs volumes, ordinary copies and network shares are not affected, and neither is DSM's own kernel. If you made copies or images onto an ext4 volume with such a program, for example `dd` with `oflag=direct`, please check them and make them again. Thank you, Jay187, for the excellent report.
- **The loader still gets online when your router's DNS server does not answer:** Google's servers are then a reserve. If you set a DNS server yourself, only that one is asked. DSM is not affected.
- **USB devices are seen on every port again when the board has a USB hub.** One hub, on the board or plugged in, hid the other ports of the same USB controller from DSM, for example for a Zigbee or Bluetooth stick used in a virtual machine. Thank you, ta611966, for finding it.

## 2.0.24

*2027-01-01*

**If you use the custom kernel, build DSM again in the loader after this update.** Only then does DSM get the new kernel. Your data and settings stay.

- **The custom kernel is faster.** Compared with DSM's own kernel on an Intel Core i5-14400:
  - Storage operations per second (4K, measured in memory): 57% more when reading, 43% more when writing
  - Web server: 6% more requests, and the slowest 1% are answered 12% sooner
  - Web server with little load: about 45% less energy for each request
  - Databases and many small tasks are about as fast as before
- **Processors with performance and efficiency cores:** a task now goes to a free performance core first, then to an efficiency core, and only then to the second thread of a busy core. A single task on an efficiency core needs more power than with DSM's own kernel.
- **The Performance mode works again on newer Intel processors.** With the custom kernel the processor ignored it and kept choosing its own clock. The other modes work as before.
- **A shorter boot menu.** The first page has only what you need, everything else is under "Extras": verbose config mode, recovery, reinstall, UEFI settings, RAM test, restart and power off. Restarts into one of these from DSM work as before.
- The loader's page shows problems more calmly: a gentle tint and a dot instead of coloured corners.

## 2.0.23

*2026-12-31*

**Build DSM again in the loader after this update.** Only then does DSM get the drive fix and the new kernel. Your data and settings stay.

- **Drives added later no longer stay "Unverified".** A drive that was not there at the first start, or that showed up a little later than the others, was never entered in DSM's drive list: it was shown as unverified after every restart, and its storage pool as "At risk". Now every drive is taken up, also one plugged in while DSM is running, and drives that are already affected are put right.
- Security: the custom kernel closes a gap that could be reached over the network (CVE-2026-157840) and one in the connection tracking for VPN (CVE-2026-31414). With DSM's own kernel the first one stays open until Synology closes it.
- With the dark look on, the page is dark from the first moment.

## 2.0.22

*2026-12-30*

- **Security: many known holes in the network and file parts of the DSM kernels are closed**, among them the IPv6, firewall and NFS server code. The custom kernels have the most of it.
- Security: the kernel of the loader, the terminal and the files page of the recovery mode, and the fan control are up to date.
- The update is about 25 MB smaller.
- **The loader speaks Turkish.** The page follows your browser's language, or pick Türkçe in the account menu. English fills in whatever is missing. Corrections are welcome.
- On a phone, a long press on a file or folder opens its menu.
- Hardware Check no longer warns about missing firmware files for Marvell AQtion network cards.

## 2.0.21

*2026-12-30*

- **The loader's page is on HTTPS only.** Old addresses lead there by themselves. Your browser warns once, because the loader makes its own certificate. The screen of the loader shows the fingerprint to compare, all of it is under System, Encryption.
- **Recovery mode asks for a sign-in.** Terminal and files are on one HTTPS page, with your loader password. The system partition is mounted there. The boot log and the clean-up of the system partition are there too, no longer open to everybody in your network.
- After "Start DSM" a page tells you when DSM is ready.
- sshx is no longer in the DSM installer either.
- **Encrypted volumes without a TPM.** On models such as DS925+, DS1525+, DS1825+, DS225+, DS425+ and DS725+, DSM only made an encrypted volume if the PC had a TPM. Now it works without one. Volumes your PC's TPM already protects keep working as before.
- **DSM no longer comes back to the Restore page again and again** when a newer update of the same DSM was chosen in the loader than the one on the disks. Restore is enough now, once. The loader then shows both versions; install the newer update in DSM itself.
- **More DSM versions to choose from**, among them DSM 7.4.1 with Update 2 for DS725neo+, DS925neo+, DS1525neo+, DS1825neo+, FS6420, HD6500 and RS11626xs+.
- Restarting right after DSM was rebuilt, from Arc Control or DSM, is safe: the restart waits until the loader has finished writing to its disk.
- **System Info is easier to read:** colours for processor, memory, network and disks, the network card shows with one corner how all ports are, and only a faulty one is marked. Buttons such as Refresh, Copy and Download are symbols. The menu on the left ends after its last entry.

## 2.0.20

*2026-12-29*

**Build DSM again in the loader after this update.** Only then does DSM get the new kernel with the security fixes. Your data and settings stay.

- A security gap in the kernel is closed: specially prepared, fragmented IPv6 packets could pass the DSM firewall's rules (CVE-2026-139281). It affects only computers reachable over IPv6.
- **AMD Ryzen and EPYC are much faster out of idle.** Sleeping cores no longer slow down the busy ones. The gain is largest where the BIOS offers deep sleep states, above all on mobile processors.
  - Waking a core: up to 83 % faster (13.4 → 2.3 µs)
  - One core waking another: up to 54 % faster (172 → 79 µs)
  - Memory access while other cores sleep briefly: up to 91 % faster (113.7 → 9.9 ns)
  - Data rate meanwhile: up to 90 % more (60 → 114 GB/s)
- Celeron N4500, N5105, N6005 and related processors (Jasper Lake and Elkhart Lake): they wake up faster from idle, which can make the network faster.
- Fragmented IPv6 packets with further extension headers arrive complete again; before, some of them were lost when the firewall or Docker was in use (CVE-2026-157642).
- **Encrypted volumes are faster and need less computing power.** On processors with VAES (such as Intel Core of the 12th generation, AMD Ryzen 5000 and newer ones) the encryption reads up to 39 % and writes up to 31 % faster, with up to 28 % less load. Others with AVX gain less. Where the drives are the limit, the load drops above all. Existing volumes need no change. Encrypted shared folders use another method and stay as they are.
- RAID 6 and SHR-2 write small changes faster on computers where DSM had chosen a slow way of calculating the parity.

## 2.0.19

*2026-12-28*

- Graphics of 12th and 13th generation Intel mobile processors (Alder Lake-P and Raptor Lake-P, such as the i9-12900H) start without switching on GPU Passthrough. Before, their firmware could fail to load and the GPU stayed unusable in DSM.
- Intel graphics whose memory protection (VT-d) was already on before DSM started, as on some computers with Thunderbolt or USB4, could stay blocked without GPU Passthrough. The loader no longer switches it on itself, and where the BIOS did, it lets DSM take it over.
- Hardware Check: a network or storage card that has a driver but does not respond to it is now shown as "Does not answer" instead of "Supported", with a note on what to check in the BIOS.
- Newer drivers for network cards: Realtek (1, 2.5, 5 and 10 Gbit and USB adapters) and QLogic FastLinQ, and for Thunderbolt networking. A few more cards are recognized, among them more QLogic FastLinQ cards and a USB adapter of ASUS.

## 2.0.18

*2026-12-28*

- The Model step has an overview of all platforms: which models it has, how many CPU threads it can use, what works with HBA, RAID, NVMe, USB and GPU, and whether it fits this computer. Every platform takes up to 26 drives. You can switch between pictures and the list; phones start with the list.
- Beside the platforms a card shows what the chosen platform supports, and its models, those with and without an Arc Patch apart. Models without an Arc Patch are also marked by color in the overview.
- System Info draws the storage and the network as Arc Control does: every drive hangs on its controller, the loader's own drive too, and network cards have the name of their chip.
- The recommendation no longer calls platforms "Intel" or "AMD Ryzen" platforms: they run on computers of both makers. What Arx recommends is unchanged.
- On AMD computers with a Marvell 88SE9230 SATA controller, such as the HPE MicroServer Gen10, the controller could hang while Arx was starting, and its disks were missing in Arx and in DSM. The loader now lets the controller reach the memory directly.
- System Info: copied, downloaded and backed up, MAC addresses and serial numbers show only their last four characters, and so does the console. On the page a button shows them whole.
- The logs you download on the System Info page no longer contain secrets: root's password hash from the setrootpw addon, the access token, webhook addresses, passwords and keys are taken out. Serial numbers and MAC addresses show only their last four characters. If you posted such an archive in public with setrootpw in use, choose a new root password.
- With an Intel GPU of the 11th generation or newer, DSM could freeze after some hours when the GPU was in use, for example by Plex or an AI model, and memory ran low. The graphics driver now gives its memory back correctly.
- Intel I226 network cards: a power saving mode of the card that can lose packets is switched off before DSM starts, if the BIOS has it on.

## 2.0.17

*2026-12-25*

- DSM in a virtual machine can use a shared Intel graphics unit (SR-IOV) again, to encode and decode videos. The host shares the graphics unit, on Proxmox for example, and passes one share into the machine; DSM finds it by itself. This works with Tiger Lake (11th generation in laptops and mini PCs), with the 12th to 14th generation and with Alder Lake-N, on the platforms epyc7002, epyc7003, geminilakenk, icelaked, r1000nk and v1000nk. The 10th generation and older and Rocket Lake (11th generation desktop) cannot share their graphics. Since the custom kernels of 13 December the driver did not start on such a share. A graphics unit passed through as a whole works as before.
- When two or more machines convert videos on the same shared graphics unit at the same time, the host has to give each of them a longer time slice. Without it, conversions stop with an error or the pictures come out damaged. The documentation says how to set it on Proxmox.
- Converting HDR videos to normal colors on the graphics unit (tone mapping through OpenCL or Vulkan, as ffmpeg and Jellyfin do it) works again.
- Arx's page opens faster, above all over a slow connection: it is sent compressed, the browser keeps it, and only the language in use is loaded.
- In the menu looks One UI and Corner, the open page lies on a light tint of its group's color instead of grey.
- Arx starts on a computer without any graphics in BIOS mode, such as a virtual machine without a display. The boot menu was very slow there, and the start ended in a restart, over and over. The menu then appears on the serial console only.
- DSM 7.4.1 Update 1 for the FS6420 and RS11626xs+ is in the list as 7.4.1-90080-1. Synology put it in place of the first 7.4.1 file on its server. A loader set to the first 7.4.1 still builds, and an installed DSM is not touched.
- Arx checks the list of DSM versions it gets from the internet before it uses it: when the list is damaged or incomplete, or without a network, the list on the loader stays. Only versions this Arx can build are offered, and an existing setup keeps its version.
- OpenSSL in the loader was updated, which closes known security issues.

## 2.0.16

*2026-12-23*

- A start of DSM that worked could still be counted as failed, because DSM kept the loader from noting it at that moment. After a few such starts Arx could offer or start the previous version without cause. A working start is now always noted.
- A rare failed DSM start, where DSM's kernel found its ramdisk damaged and then waited silently for ever, now restarts the computer after 5 seconds, and the loader starts DSM again.
- A power cut during an update of Arx no longer leaves a loader that does not start. The new version is written beside the installed one and takes its place in one step, so the computer starts with the complete old version or the complete new one. If the power goes after that step, the next start finishes the update by itself and then builds and starts DSM. The page says what happened, and offers the update again where nothing had changed yet. The same goes for the update of the dependencies and for going back to the previous version. The update to this version is still installed by the Arx you have now: do not switch the computer off while it runs.
- On a loader disk that is nearly full, an update or a build no longer ends with a DSM that does not start. An update that does not fit, or would leave no room for building DSM again, is refused before anything changes; the page says how much room is missing and what can be deleted. A build that fails or does not fit leaves the DSM build that is there. On a small loader disk the update gives up the version kept for going back first, then the DSM build, which is made again afterwards.
- With more than one loader disk connected, the one on USB is used, by the loader, by DSM and by Arc Control alike. If the computer starts the Arx on a disk inside although a stick with a loader is plugged in, that Arx restarts into the stick by itself; if the computer does not let it, the page says so and the disk inside is used. A stick whose loader is incomplete or damaged, and a USB disk with only data on it, are never used for this. This works from this version on: an older Arx inside does not know it, so with one of those choose the stick in the computer's boot menu.
- Without a stick, Arx always uses the disk the computer started from: a copy, an old image on another internal disk or an old loader disk is left alone. Settings, builds and updates could end up on the other one. If the disk it started from shows up late, Arx waits for it for up to a minute. If it cannot tell two copies apart or the disk does not show up at all, it names the disks it found and writes to none of them.
- DSM no longer sees the other loader disks. It took them for data disks: the installer partitioned them, and settings, updates and rebuilds from Arc Control could go to the wrong one. They are taken away from DSM before it starts, so they do not show up in Storage Manager. For a loader disk on SATA, SCSI, SAS or NVMe, DSM now finds its loader by the port it is on.
- A complete update without taking the loader disk out: Arx can copy itself from a USB stick onto the loader disk inside, and keeps the settings of the Arx there (model, serial number, MACs, passwords, DSM's hardware key). How to:
  1. Write the new Arx image to a USB stick and plug it in. The old loader disk stays where it is.
  2. Start the computer from the stick; choose it in the computer's boot menu. The older Arx on the disk inside does not hand over to the stick by itself: if it starts instead, switch the computer off and choose the stick.
  3. The page names the loader disk inside, with its model, size, port and version. Choose Copy.
  4. When the page says that the copy is finished and checked, pull out the stick and restart. The loader inside then builds DSM with your settings by itself and starts it. DSM and your data stay as they are.

  A disk that is too small is named and cannot be chosen, a disk of DSM only with a clear warning. If the power goes while it copies, the stick still starts and offers the copy again, with your settings. The same page is Clone loader under System (advanced mode).
- A build of the loader that was cut off, by a power cut for example, is made again by itself at the next start, and DSM starts from the finished build. After three builds in a row that were cut off, the loader stays up and says so.
- The same holds for updates and rebuilds started from Arc Control in DSM: if the power goes, Arx starts with the complete old version or the complete new one, finishes the update at the next start, and puts the DSM build from before a cut off rebuild back. Needs Arc Control 5.1.33.
- With less than 4 GB of memory, the loader now says so on the screen and the serial console, as Arc does: if building the loader fails, give the computer more memory.
- On a computer with little memory, building and starting DSM needs several hundred MB less. A computer with clearly less than 2 GB is told so at the start of the build. If the memory still runs out, the page comes back by itself and says why the build stopped; until now the page was gone and the screen stayed at "Writing the ramdisk to the loader disk".
- On a network with IPv6 only, the loader now shows its IPv6 address (in brackets, for example http://[2001:db8::5]:7080) on the screen, in the notifications and on the screen shown while DSM starts. Before, it showed no address at all. With IPv4 and IPv6 the IPv4 address stays first.
- The serial console now also names a network address that arrives after the loader has started, for example an IPv4 address that comes later than the IPv6 one. The screen already did.
- A USB data disk with the same vendor and product id as the loader stick (two identical USB-SATA adapters or two identical sticks) is no longer taken for the loader disk. DSM could take the data disk as its boot disk, and the DSM installation then wrote its boot files into that disk's second partition. The loader now tells DSM which of the devices is its own, by the serial number or, without one, by the USB port. With a redpill module (LKM) older than 26.12.22 the loader refuses to start DSM while such a second device is connected and names the devices: unplug the other one, or connect that disk inside the computer.
- Disks on controllers that send their interrupts under another device number, such as the Marvell 88SE9230 and other 88SE91xx/92xx SATA controllers (for example the onboard controller of the HPE MicroServer Gen10), show up again. The loader found no disk on them ("Disks: 0" in the System Info), and DSM then could not start the controller either ("controller reset failed"). The loader now lets these interrupts through, on every computer and for every model: on Intel it keeps interrupt remapping on and only skips the check of the sender, on AMD it starts without interrupt remapping, as the Arc loader did up to 4.2.
- On some boards with a Marvell SATA controller (such as the 88SE9230), DSM was missing the disks on it: the controller did not come back from its reset when DSM started from the loader. The custom kernels now restart its connection and try once more.
- SATA disks on SAS ports whose driver left them out show up in DSM: the SCU ports of Intel C600 boards (such as the Intel S2600CP) and controllers with the mvsas or aic94xx driver.
- The sensors addon can let each fan follow its own temperature: the processor, another sensor of the board or the hottest of the disks you choose. Set it in Arc Control 5.1.22 or newer.
- A new look for the loader's pages. The setup is a wizard: Back and Next sit at the top of each step, and the sidebar marks each step done or to build again. The Model step goes through Model, DSM version and SN & MAC one at a time; a part that is done shows only its name, with Change, and the model and DSM version are in the header. Extras has tabs: the addons grouped by category (Hardware, Storage, System, Network, Tools) with a filter, Addon settings, Hardware fixes, Command line (advanced mode) and Order (network cards). Update, DSM Tools (advanced mode) and System list their pages beside the page shown: Update has Loader, Dependencies, Previous version (with Go back by itself) and From a file; System has System Info, Logs, Files and Terminal (expert options) and the Arx options. Build, or Start DSM once the loader is built, is always at the top right, with Rebuild needed beside it when the settings changed, and the header shows the mode (Standard, Advanced, Expert), a click switches advanced mode. On a phone the steps are marks with "Step n of 6", Back and Next stay at the bottom of the screen, and Update, DSM Tools and System open one level at a time. A search at the top of the sidebar finds the pages.
- The menu has three looks to choose from, under Appearance: One UI (the new default, with a color for each group of the menu), Corner, and Simple, where the open page is a grey step with its icon on a filled tile. The choice applies at once and is kept in this browser. The rows have the same size in all three, with the same space on every side.
- The tabs in Extras are a bar over the box, each with its glyph, and the open one has the mark of the menu's look. The arrow keys go between them.
- When information arrives from the loader while you use a page, the field or button you are in, what you typed, how far you scrolled and an open menu stay as they are, and a click at that moment counts. Before, the page could jump to its top and lose them.
- Serial number and MACs are never listed on the page: SN & MAC offers Arc Patch (the default), Random or Own, and Own has masked fields for the serial and each connection's MAC, each with its own Show. Your own MACs are set there now, not on the Network page.
- A MAC in the settings that is not a MAC address (Arc up to 5.0.15 could write one when rebuilt from Arc Control with VLAN interfaces in DSM) is repaired when Arx reads its settings, and the next build gives that card its MAC again; it never reaches DSM's command line, where the card's own MAC takes its place. VLAN and other virtual interfaces are never counted as network cards.
- Looking for a newer Arx no longer runs into GitHub's limit for requests without sign-in, which every device behind the same internet connection shares: the Update page, the update and Upgrade read the release pages and the release's own checksum files instead, and ask GitHub's API only when those do not answer as expected.
- When the update check or an update does not work, the Update page says why, in your language: no network connection, no DNS, the loader's clock is wrong (with the time it shows), GitHub's limit, GitHub not reachable, a release not complete yet, or a download damaged on the way. An update from a file says why it was refused: an update for Arc, a loader image instead of update-<version>.zip, an older version made differently, a file that is no Arx update, one that is incomplete or damaged, or not enough room. A damaged file is found before anything is changed.
- On a phone, a row of buttons wraps onto the next line instead of running past the edge of the screen (the Update page in Russian cut off Check again).
- Starts into DSM's Reinstall Mode (Junior) or Recovery Mode no longer count as DSM starts that did not come up after an update, so they never lead Go back by itself to the previous version. Only a start of the installed DSM counts.
- On a phone, the Network page shows each network card as a block of its own with its values one per line, instead of a table that scrolled sideways.
- The update entry of the boot menu (also loader-reboot.sh update from DSM) said "2.0.16 is the newest release" on a build newer than the newest release. It now says "Arx 2.0.16 is up to date (newest release 2.0.15)", as Arc.
- New hardware in the loader: the onboard Intel network card of Panther Lake boards, the Realtek network chips RTL8125K, RTL8125CP and RTL9151A, the USB network adapter TRENDnet TUC-ET2G v2.0, the NVMe SSD Memblaze PBlaze5 (it showed no disk) and the wireless receivers of EWEADN mice and Keychron keyboards. Which of them DSM can use as well depends on its own drivers.
- USB network adapters with the RTL8156B chip could show no link in the loader; they connect again. The NVMe SSDs Micron 2200 and UMIS AM6B0, and Samsung SATA SSDs on AMD controllers, are read without errors in the loader.
- The page asks the server of DSM's boot files a second time before it takes the computer for one without internet and offers to upload the file.
- A computer without internet builds with what is on the loader. Only DSM's boot file for the chosen model and DSM version may be missing: the page names the file with its link, takes it as an upload (download it on another device) and checks it. An automatic build no longer stops there; it waits, also for the internet to come back, then goes on by itself and starts DSM. The update entry of the boot menu starts DSM when there is no internet connection, instead of staying in the loader.

## 2.0.15

*2026-12-20*

- Rebooting into the UEFI firmware settings from DSM (Arc Control, reboot to loader: UEFI) now opens them instead of starting DSM again. The boot menu also has the entry UEFI Firmware Settings, as Arc's has, on computers that start in UEFI mode.
- The boot menu shows all its entries at once at 1024x768 and above. The lower ones, such as Reboot, Power off and the RAM test, no longer have to be scrolled to.
- Back to the previous version: an update of Arx or of its dependencies (addons, modules, custom kernel, LKMs, configs, patches) now keeps what it replaces on the loader disk, with your settings and the DSM build made with them. The Update page and the console menu show what going back restores and do it in one step, and the boot menu has a Back to the previous version entry. If DSM did not come up after an update, the boot menu says so and waits 30 seconds, the loader says how many starts failed, and under Update, Go back by itself can do it on its own after 2, 3 or 5 failed starts (off by default: the loader only offers it). Where the loader disk is short of room, the modules and the custom kernel are left out first, and the update and the Update page say what was not kept. Only the newest previous version is kept, and your DSM disks are never touched. It works from the first update made with this version on, in the loader; an update made from Arc Control in DSM does not keep a previous version yet.
- Recommended for this machine: the model step shows the models that fit this computer best, each with why, the drivers this computer needs (network cards, disk controllers, graphics) and what to know before choosing it. It weighs the platform's kernel and thread limit, the graphics, controllers and NVMe drives this computer has, and, where arc.auxxxilium.tech answers, the platforms others ran this CPU on in published benchmarks (only the CPU's name is sent). Any model can still be chosen.
- The Arx image is 2 GB now (it was 1 GB), so an update keeps the whole previous version for going back: the loader, the addons, the custom kernel, the modules and the DSM build. A loader on a 1 GB disk keeps working as before; there an update keeps what fits and the Update page lists what was not kept. Upgrade (the whole image written over the loader disk) needs a disk of at least 2 GB and says so on a smaller one; use Update there.

## 2.0.14

*2026-12-20*

- Intel graphics: DSM drives the screen again as it did before 26.12.18, on every Intel GPU (integrated graphics of every generation and dedicated cards), with the custom kernels. Once DSM loads the Intel graphics driver, the screen goes black instead of keeping the loader's picture. Keeping that picture caused coloured lines, and on some computers, such as one with a Core i3-4130, DSM did not start. If you added `i915.probe_display=1` to the command line, you can remove it; it is no longer needed.

## 2.0.13

*2026-12-20*

- The loader's own message "DSM is booting" now reaches your webhook and nDesk on every start of DSM, also after a rebuild (for example after a loader update from Arc Control or the Rebuild entry in the boot menu) and with the reinstall and recovery entries. Until now it was only sent from the normal DSM entry. A check of the Access Token that got no answer from arc.auxxxilium.tech, for example while the service was busy, no longer removes the registration and switches nDesk notifications off; only an Access Token the service does not know does that. Where nDesk notifications were switched off this way, switch them on again under Arx Options.
- Sending your config and System Info to arc.auxxxilium.tech is a choice again: the Online backup switch under Arx Options, Access token, off by default and shown once your Access Token is registered. With it on, the loader sends them after a build and when DSM starts. Until now they were sent whenever an Access Token was registered.
- Computers with Intel graphics of the 4th or 5th generation (Haswell and Broadwell, such as a Core i3-4130) or older start DSM again. With the custom kernels of 26.12.18, the screen filled with coloured lines once DSM loaded the Intel graphics driver, and DSM could hang before it came up on the network. The driver now leaves the screen alone only on Intel graphics of the 6th generation (Skylake) and newer. On older Intel graphics and on dedicated Intel graphics cards such as the Arc A310, it drives the display as it did before 26.12.18. Until the update arrives, adding `i915.probe_display=1` to the command line works around it.
- An Intel iGPU passed through to a virtual machine gets its full video BIOS table (VBT). On Intel graphics of Ice Lake and newer, such as the UHD Graphics 730 of a Core i5-14400, the VBT lies outside the 8 KB OpRegion, and DSM handed only those 8 KB to the virtual machine: Windows stopped the Intel driver with Code 43 or crashed with a blue screen (0x50). The custom kernels now hand over the OpRegion together with the VBT, and the Intel driver starts in Windows, with or without an option ROM. Keep the emulated graphics of the virtual machine on: with the iGPU as its only graphics card Windows still hangs at start.

## 2.0.12

*2026-12-19*

- The boot menu has a RAM test, as the shell version of Arc had: "RAM test (Memtest86+)" starts Memtest86+ 9.20 to check the computer's memory, with BIOS and with UEFI. A loader update brings it too.
- The network cards keep the numbers they had at the first setup (eth0, eth1 and so on, LAN 1, LAN 2 and so on in DSM), in the loader and in DSM. Until now the loader numbered them anew at every start, in the order they sit in the computer, so a USB adapter moved to another port could take the first place from the other card. The loader now stores the order at the first build or start: a card added later goes to the end, and a card that is missing gets its old place back when it returns. An existing installation keeps the order it uses now. On the Network page you can change the order or set it to the order of the slots.
- USB network adapters, such as the ones in a dock, get the place in DSM's network order (LAN 1, LAN 2 and so on) that the loader gives them again. An adapter that came up a few seconds late, after DSM had already named its network adapters, kept the next free name: the dock's adapter could become LAN 2 instead of LAN 1, and a fixed address set for LAN 1 landed on the other adapter. DSM now waits up to 20 seconds for every adapter in the order before it names them, and checks the order once more just before it starts its network. What it did on each start is in /var/log/arc-sortnetif.log in DSM.
- The loader no longer starts with `intremap=off` and `amd_iommu_intr=legacy`. Every Arx model runs DSM on Linux 5.10, which switches off the interrupt remapping the loader leaves on by itself, so these options only caused trouble: a loader disk moved to another computer, such as one with an Intel Core 3 N-series processor, restarted over and over there, and computers whose BIOS hands over with interrupt remapping switched on, such as a Dell PowerEdge with "x2APIC Mode" on in the BIOS, hung on a black screen. A loader that already hangs can be started once with the options removed in the boot menu (press `e` on the entry) or with the Arx config (verbose) entry, and starts normally after the update.
- Fans and temperatures of mainboards with an ITE sensor chip show up on more boards without extra boot options. The sensor driver now also finds chips such as the IT8628E that only answer once they are woken up, and on boards whose firmware claims the sensor ports for itself the fans are shown while fan control stays with the board.
- Intel graphics: the screen keeps showing what the loader left on it once DSM loads the Intel GPU driver, as it already did with AMD graphics. The driver now leaves the display alone and uses the GPU only for transcoding and AI (i915, and xe on newer Intel GPUs). If you need DSM to drive the display, add `i915.probe_display=1` to the command line.
- With a registered Access Token, the loader sends your config and System Info to arc.auxxxilium.tech after a build and when DSM starts, so they show behind the Config and SysInfo buttons of your device. The webhook address and the DSM root password are left out. Without a token nothing is sent.

## 2.0.11

*2026-12-18*

- A power cut or a hard reset right after the loader has saved its boot settings no longer leaves them broken. The loader now writes its boot settings, its configuration and the other files it starts from so that they are complete on the loader disk before it goes on, and at the next start it writes boot settings it finds empty or damaged anew, so GRUB and the loader start normally again.

## 2.0.10

*2026-12-18*

- On computers with VT-d switched on in the BIOS, the loader starts with `intremap=off` and `amd_iommu_intr=legacy` again, as in earlier versions, so it no longer leaves interrupt remapping on when it hands over to DSM. After the update it restarts once by itself so the setting takes effect. On processors whose BIOS keeps x2APIC switched on for good, such as the Intel Core 3 N-series, the loader detects this beforehand and starts without these two options.

## 2.0.9

*2026-12-17*

- Notifications now arrive in nDesk, and the notification addon in DSM sends there too. If your access token is still registered with Discord, Arx Options tells you so: Discord notifications will be removed soon, so link that Discord account in nDesk (Settings, Account) and check the registration again; from then on your messages arrive in nDesk.
- Build and start:
  - The compressed ramdisk option (`rd_compressed`) is gone: DSM did not start from it ("RAMDISK: EOF while reading compressed data"). A loader.json that still has it is read without it, and a loader built with it is built again at the next start.
  - DSM's start files keep their exact file permissions when the loader adds its changes: the setuid, setgid and sticky bits were lost before, for example on `/tmp` and on `su`.
  - Settings can no longer be saved while the loader is being built, updated or upgraded, or while a clone or dependency update runs: the build used the settings the save replaced. Starting DSM and a loader update are refused meanwhile too, with a message to wait.
  - When the loader itself fails, the reason is now in the boot log.
- Web interface:
  - The back and forward buttons of the setup steps (with the hardware check on the model step) now sit above the page instead of below it, in the same place on every step, so you no longer have to scroll to them. Both have the same width. In Chrome and Edge they stay at the top while the page scrolls.
  - The sidebar sections have their own colours (Loader in red), and the page you are on keeps the normal colour of its name, with a bar in its section's colour at the left edge.
  - nDesk Support is the first entry under External.
  - On the model step, a model name is no longer squeezed by its tags on narrower screens: the tags move to their own line.
  - Quick clicks on several extras or tweaks are no longer lost: each change is saved after the previous one, and the switches wait while a change is saved.
  - System Info no longer stays empty when the loader reports no component versions.

## 2.0.8

*2026-12-17*

- DS425+ (geminilakenk): DSM can use x2APIC now, and the loader no longer puts `nox2apic` on DSM's command line. On processors whose BIOS keeps x2APIC switched on for good, the DS425+ can be built again.

## 2.0.6

*2026-12-17*

- The loader's screen no longer says "No network address yet" and to check the cable while the network card is still getting its address, as in the first seconds after the start: it says it is waiting for a network address and shows the address the moment it is there. An address the screen showed once stays on it, also while the loader stops the network to start DSM or when the address is away for a moment. Only when the loader got no address at all within its minute of waiting does the screen say to check the cable.

## 2.0.5

*2026-12-16*

- On computers without a serial port (COM port), or with it switched off in the BIOS, the loader no longer risks stopping at its start or during an automated rebuild. It writes its start screen and the rebuild's steps to that port as well, which on such a computer takes about 4 KB and then holds every further line; it now writes there only what the port takes at once, and nothing when the port has no hardware behind it.
- On processors whose BIOS keeps x2APIC switched on for good, for example an Intel Core 3 N-series, the loader no longer builds the DS425+ (geminilakenk), whose DSM kernel cannot use x2APIC. DSM would not start there; the build now stops and says to choose a model of another platform, such as SA6400.
- DSM no longer traps split locks on newer Intel processors, for example a Core i5-14400 or a Core 3 N-series. The loader left split-lock detection switched on, and DSM's kernel cannot switch it off on processors newer than Alder Lake: a program that did a split lock got a warning in DSM's log, one in DSM's own kernel would stop DSM, and a virtual machine could crash. The loader now starts with the same kernel options as Arc's loader (those of Arc 4, without `intremap=off` and `amd_iommu_intr=legacy`), which keep split-lock detection off and keep the loader from switching on other processor features that DSM cannot switch off again. Its messages go to the serial port, the screen shows the Arx menu; the verbose entry still shows them on the screen.
- The loader now leaves your BIOS's PCIe link settings (ASPM) alone for DSM, as Arc's does. Graphics Card Power Saving still works: with it on, the loader restarts once by itself at the first start of DSM after you switch it on.
- CPU frequency scaling: on Intel CPUs with Speed Shift (HWP, 6th generation and newer), the custom kernel lets the processor choose its own speed again, as before custom kernel `26.12.14`. That uses clearly less power under load, and Energy Performance Preference in Arc Control steers it. The CPU frequency scaling setting (advanced mode, Optional extras) now offers HWP as a choice and as the default on these CPUs. Choosing schedutil, performance or powersave switches HWP off, and the chosen governor sets the speed again. Arc Control can switch HWP off and on as well. A change applies at the next start of DSM: the loader no longer stops to be built again for it. DSM also no longer logs "Write to unrecognized MSR 0x774 ... Please report to x86@kernel.org" when Arc Control sets the energy preference. Needs custom kernel `26.12.16`.
- CPU frequency scaling on AMD: on AMD processors with CPPC built into the processor (Ryzen 5000 and newer, Ryzen 4000 laptop processors, EPYC 7003 and newer), the custom kernel lets the processor pick its own clock, as it does on Intel processors with Speed Shift. The CPU frequency scaling setting (advanced mode, Optional extras) calls this Dynamic on both, next to schedutil, performance and powersave, and it is the default where the processor has it. On AMD the governor keeps its effect: the processor picks its clock within the range schedutil allows, and Energy Performance Preference in Arc Control steers it. Choosing schedutil, performance or powersave switches Dynamic off. The list shows only what works on your computer: Dynamic only with the custom kernel and a processor that has it, the classic governors everywhere, and a line under the list says whether the governor sets the clock. A change applies at the next start of DSM: the loader does not stop to be built again for it. Needs custom kernel `26.12.16`.
- The loader now starts without x2APIC on every computer, as Arc's loader does. Before, it left the processor in x2APIC mode, and DSM's kernel had to switch it back off wherever it cannot use it, which it handles badly: DSM could stop at boot or run on a single processor core, for example with an AMD graphics card on an AMD processor, or with `intremap=off` on DSM's command line. DSM still turns x2APIC on by itself wherever it can use it (on a physical machine this needs VT-d enabled in the BIOS), so DSM is just as fast as before. The update brings the new `grub.cfg` along.
- Ice Lake-D models (icelaked) get `nox2apic` on DSM's command line, as with Arc. DSM's kernel there cannot use x2APIC, and the option says so; DSM's command line is otherwise the same as Arc's for the same model, settings and computer.
- Notifications arrive in nDesk now: the Discord notification option is called nDesk, and its messages go to the nDesk account the access token is registered to. An access token registered with nDesk counts as registered again; before, the loader said it was not registered yet. A token registered with Discord keeps working, and once that Discord account is linked to an nDesk account, its messages go to nDesk too. Your settings stay as they are.
- DSM no longer risks crashing at its start because of network traffic. When the loader handed over to DSM, some network cards kept receiving, among them Intel cards with the e1000e driver such as the 82574L found on many Supermicro boards. Whatever arrived over the network while DSM was starting was written into memory DSM was already using, the moment DSM's driver took the card over, and DSM could crash then or a little later ("double fault", "unable to handle page fault") and restart, or run on with damaged memory. The more traffic on the network, the more likely. The loader now takes every network card from its driver before it starts DSM, so each one stops the way its driver stops it, and DSM finds it quiet.
- The screen that says DSM is starting now always names the address the loader could be reached on. When the network address was away at the very moment the loader handed over to DSM, for example because the link dropped for a moment, that screen said the loader got no network address, right after the menu had shown the address. It now names the address the menu or the serial port showed last, which DSM normally gets again (same network port, same MAC address); it says the loader got no address only when it never had one.
- CPU frequency scaling: DSM's command line carries `governor=` only when the cpufreqscaling addon is selected. With the addon, it alone sets the governor, and DSM no longer changes it back afterwards (needs lkm `26.12.16`). Without the addon, DSM sets its governor itself, as it always did.

## 2.0.4

*2026-12-15*

- Onboard Realtek network ports with DASH remote management (found in business PCs such as the HP EliteDesk 705 G4) now get a link in DSM. The loader had a link on them, DSM had none: the loader's driver left the chip in a state DSM's driver did not recover from. The loader now takes these ports from their driver and resets them before it starts DSM, and addons `26.12.15` reset them once more in DSM before the driver starts. If a port offers no reset, that step is skipped and the boot log says so. Every other network card, other Realtek cards included, works as before.
- CPU frequency scaling: where the processor chooses its own speed (HWP), the addon no longer sets a processor speed setting that would have no effect, and the log says why. Needs addons `26.12.15`.

## 2.0.3

*2026-12-15*

- System Info: the page reads the loader again each time you open it, so it and the text you copy or download no longer say "not configured" or "not built" from an earlier visit after you built the loader or changed a setting. The kernel line now says the custom kernel Arx uses, "legacy (custom)".
- System Info: a new Loader disk line at the top of Storage, in the page and in the text you copy or download, says which disk the loader started from: its name, how it is attached (SATA, SAS, SCSI, NVMe, USB, virtio or MMC) and to which controller, its size and model, and for a USB stick its USB ID. The disk is still left out of the controller list and the disk count, which show what DSM gets. It says "not found" when the loader cannot tell, for example when it runs from memory.
- The loader now closes its partitions properly before it starts DSM, restarts or powers off. Before, DSM reported "Volume was not properly unmounted" for the loader's first partition (synoboot1) on every start, and some UEFI firmware handles a partition left like that badly. The screen shown while DSM starts also no longer says it goes blank: DSM does not use the screen, so it keeps showing where to open DSM.
- AMD graphics: Southern and Sea Islands cards (GCN 1 and 2, for example the Radeon HD 7000 and R9 200 series and the FirePro D700 of the Mac Pro 2013) are shown as supported with the custom kernel, whose drivers include them from `26.12.14` on. With older drivers Arx says they need newer drivers instead of calling them too old.
- CPU frequency scaling: on computers whose CPUs share one scaling policy (for example the Mac Pro 2013), DSM's start no longer logs a series of kernel warnings (freq_qos_remove_request, "Failed to add freq constraint"), and the CPU's thermal limits work again after the start. Needs custom kernel `26.12.14` and addons `26.12.14`.
- Model page: the graphics tag is now one tag per maker this computer has (iGPU, or Intel GPU for an Arc B card alone, AMD GPU, NVIDIA), each saying in its own words why it is green or red. An NVIDIA card is green with a + for the NVIDIA driver package (GTX 600 to RTX 50). The Hybrid CPU tag's explanation is now in your language too.
- Custom kernel `26.12.14`: the processor speed setting works again on Intel CPUs from the 6th generation (Skylake) on that are not hybrid. The custom kernel let the processor choose its speed itself (HWP) on every Intel CPU that can, and then powersave, schedutil and performance all ran at the same speed. Now the processor chooses itself only on hybrid CPUs (performance and efficiency cores), on Alder Lake-N, where the base clock is below a third of the maximum, and where the BIOS lists no speed steps (for example with SpeedStep switched off); everywhere else DSM's acpi-cpufreq sets the speed.

## 2.0.2

*2026-12-14*

- Setting a static address on the loader's screen (2) works, and a static address that does not come up no longer leaves the loader unreachable. Before, the console could not reach the loader to set the address at all ("could not reach arx-boot" after 15 s), and an address set in the web interface that another device already used was dropped without a word: the network card was left without any address. Now the console lists the network cards with their link and address and offers the one with a link, takes an address with or without its prefix (without one it says it uses /24), refuses anything that is not an address and asks again, and waits to say whether the address came up. One that does not come up on a card with a link is taken back, and the card asks for its address by DHCP again; one on a card without a cable stays set and comes up once a cable is in. The screen only shows addresses the loader really has, and says when a static address is set but not up. The web interface's Network page follows the change the same way and tells you where to reconnect. Leave the address blank to go back to DHCP. A saved static address that does not come up when the loader starts is used again at the next start; until then that card uses DHCP.
- Model page: the graphics mark's tooltip says in plain words whether your Intel graphics work in DSM, without driver names.

## 2.0.1

*2026-12-13*

- Custom kernel `26.12.13`, updated: Intel graphics on the xe driver (Core Ultra 200V, Core Ultra 300, the Arc B-series, and now Core Ultra 100/200) no longer fill the screen with colourful noise once DSM loads xe. The picture the BIOS left on screen kept reading from memory that xe then used for itself; xe now switches it off. If your loader already has `26.12.13`, choose Custom Kernel under Update dependencies even though it shows the same version, then build the loader again.
- A build is now on the loader disk before it says it is done. Switching a VM off hard right after a build could lose it, so the next start found no DSM boot files to start.
- Intel Core Ultra 100/200 graphics (Meteor Lake, Arrow Lake) now use the xe driver on the custom kernel, which makes hardware transcoding work there: with i915 the GPU did not start ("iHD_drv_video.so init failed"). Arx also leaves the IOMMU on for these GPUs, as GPU Passthrough does and as for Lunar, Panther and Wildcat Lake, because their firmware cannot load without it. Needs the custom kernel release that comes with this loader. The "iGPU Fix" tweak is no longer shown on these machines: it is for the i915 driver and does nothing with xe. If it was on, the loader no longer applies it.
- A damaged `loader.json` no longer costs your settings. Switching a VM off hard (or a power cut) shortly after the loader saved its settings could leave the file empty; Arx then started with new settings and replaced the damaged file at its next save, your serial with it. The loader now saves the file so that a power cut leaves the old or the new settings, never an empty file, and keeps a copy of the last good one, `loader.json.good`. If the file is damaged anyway, the loader puts it aside as `loader.json.broken-<date>`, takes your settings from the copy and tells you once in the web interface. Without a copy it starts with new settings and you choose your model again; DSM and your data stay as they are.
- Model page: the platform card on the right no longer cuts off long values (Intel and AMD graphics) at its edge.

## 2.0.0

*2026-12-13*

> **Please write the new boot image instead of updating.** Arx 2.0.0 is a major release. Replace the boot image (VM) or flash your USB stick again with `arx-2.0.0.img.zip`, then set up the loader once more. Save your configuration first: a backup in Arc Control, or `loader.json` from the first partition of the old stick. Your DSM, its settings and your data stay as they are. Changing between Arc and Arx also needs the other loader's boot image: an update of one cannot turn it into the other.

**Addons**
- Addons `26.12.09`, misc: the imnks package source is gone. It closed on 2026-10-31, so Package Center could no longer reach it; the addon no longer adds it and takes it out of your package sources where it is still listed. Sources you added yourself stay.
- Addons `26.12.09`, ledcontrol: the LEDs of more UGREEN models work. The addon now talks to the LED controllers the way UGREEN's own drivers do, so the models whose controller takes the other command format (DXP2800 V1.2, DXP6800, DXP6800S, DXP4800 GT, iDX6011, iDX6012, iDX6011 Pro) get their LEDs, as do the DXP2800 GT, the DH2600 and the power LED of the DXP480T Plus. On the iDX6011 Pro the second network LED shows the network too. Yellow is now UGREEN's orange.
- Addons `26.12.09`, vmtools: on Proxmox with the QEMU guest agent turned on, Shutdown and Reboot of the VM work again. DSM ended the agent's shutdown with an error although it shut down, so Proxmox stopped with "VM quit/powerdown failed" and a Reboot left the VM switched off. The agent now hands the shutdown or reboot to DSM and answers at once.
- Addons `26.12.09`, acpid: the power button (and Shutdown in Proxmox or another hypervisor) also works while DSM is not installed yet. Before, the installer ignored it and the VM had to be switched off by force.
- Addons `26.12.12`, eudev: Intel graphics that only the newer xe driver runs (Core Ultra 200V "Lunar Lake", Core Ultra 300 "Panther Lake" and "Wildcat Lake", the Arc B-series) work through the loader. eudev removed xe together with the graphics core and MEI modules it needs, so these GPUs had no driver in DSM even with the custom kernel.
- Addons `26.12.10`, beep: the loader beeps once at boot again. A BeepOnBoot task left by older versions beeped a second time; the addon removes it.

**Modules**
- Modules `26.12.12`:
  - Official kernels: graphics as in `26.12.08` (Intel up to Arrow Lake and the Arc A-series with i915, AMD up to RDNA 3 with amdgpu). On geminilakenk, amdgpu now loads beside i915; before, it was built against DSM's older graphics core and could not load.
  - bochs-drm, virtio-gpu, virtio_dma_buf, udl, arcpgu and drm_vram_helper are no longer in any module pack.
  - Firmware: 93 amdgpu files (RDNA 3, 3.5 and 4), the display firmware of Wildcat Lake and the GuC, HuC and GSC files of xe.

**Custom kernels**
- Custom kernel `26.12.13`:
  - Graphics: i915, xe and amdgpu now run on one graphics core from Linux 6.18. New are Intel Core Ultra 200V (Lunar Lake), Core Ultra 300 (Panther Lake, Wildcat Lake) and the Arc B-series on xe, and AMD's RDNA 4 (Radeon RX 9000) and RDNA 3.5 (Radeon 800M of the Ryzen AI 300) on amdgpu, for video and compute without display output. On AMD's Phoenix (for example the Z1), video encoding works; with the older graphics core it reset the GPU. These GPUs need the custom kernel; the official kernel keeps the graphics of the modules above.

**Loader**
- DSM needs less CPU. The loader's own kernel turned on CPU protections (against Spectre-type attacks) that stayed on in DSM after the handover, although DSM's kernel is built to run without them: every program in DSM ran slower. How much depends on the CPU; older Intel CPUs and VMs suffer most. The loader no longer turns them on, so DSM starts with the CPU as the firmware handed it over and runs with the settings of its own kernel.
- New Tweak "CPU protection for DSM", off by default. It keeps the processor's Spectre v2 protection (IBRS) switched on when DSM starts, which DSM itself cannot do: its kernel ignores `spectre_v2=`. Safer if you run Docker, VMs or apps you do not trust in DSM; it costs some speed (system calls about 30% slower). Changing it needs a rebuild of the loader, which writes both the loader's own start line and DSM's (`mitigations=auto`); right before DSM starts the loader also sets the processor's IBRS to match, so the first start after a change is already right without a restart.
- Intel graphics on the xe driver: Core Ultra 200V (Lunar Lake), Core Ultra 300 (Panther Lake, Wildcat Lake) and the Arc B-series. A GPU counts as supported only where the platform's custom kernel has a driver for it; the platform card names the graphics each kernel supports. These iGPUs no longer get `intel_iommu=igfx_off`, which they cannot run with.
- The status pills of a card sit on the right of its title, as in Arc Control.
- The handover screen is shorter and readable from across the room: it says that DSM is starting and where to open it.
- The sidebar: the selected entry's icon keeps its colour.

## 1.1.24

*2026-12-09*

**Addons**
- Addons `26.12.09`, misc: package sources you add in Package Center stay after a reboot. The addon wrote its own list of sources at every boot and so removed the ones you added; it now only adds its three sources (xpenology, SynoCommunity, imnks) when they are missing. Thanks to the user who reported it.

## 1.1.23

*2026-12-08*

**Custom kernels**
- Custom kernel `26.12.08`:
  - Intel Meteor Lake and Arrow Lake graphics: the graphics driver now applies the same three firmware (GuC) and render workarounds for these chips as newer Linux kernels do.
- Custom kernel `26.12.07`:
  - All platforms: the kernel log no longer fills with "BUG: sleeping function called from invalid context" from IPv6 (igmp6_send). With IPv6 on, for example Docker with IPv6 or AdGuard Home, the kernel sends multicast reports from a timer, and since custom kernel `26.11.28` it asked for memory there in a way that may wait. Under memory pressure that could also stall the system. Thanks to the user who found and reported it.

**Loader**
- Update Dependencies checks the downloaded firmware archive before it replaces the one on the loader disk, and writes it to the disk completely before it finishes. If the archive on the loader disk is damaged (for example by a failing USB stick), "Patch the ramdisk" now says how to fix it: run Update Dependencies, or write the loader to the stick again.

## 1.1.22

*2026-12-06*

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
- Single controller only.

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
- **Fan control for the Minisforum N5, N5 Pro and N5 Air**

**Network & USB**
- **Aquantia/Marvell AQC 10GbE cards** no longer log "Driver has suspect GRO implementation" and TCP behaves as it should. Same speed as before; the hardware feature behind it is just off by default now
- **Mellanox cards:** a leftover DSM driver could mix with ours and crash once a Mellanox card was fitted. Fixed
- **Many more USB serial adapters** (USB-to-RS232/RS485 dongles) and **LTE/GSM modems** for SMS gateways. Zigbee, Thread and Z-Wave sticks were already supported
- eMMC tools (like mmc-utils) work again instead of failing on every multi-command request

**Graphics**
- **Graphics driver backport (Apex) updated** to `2026.02.3`
- **AMD Ryzen AI 300 (Strix Point) and Ryzen AI 9 465–475 (Gorgon Point):** the missing driver support and firmware have been added. Strix Halo, Krackan Point and RDNA 4 are not supported yet
- **Intel Arrow Lake** graphics runs on the i915 driver. Lunar Lake and Panther Lake still are not supported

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
- **Fan control for the Minisforum N5, N5 Pro and N5 Air**

**Network & USB**
- **Aquantia/Marvell AQC 10GbE cards** no longer log "Driver has suspect GRO implementation" and TCP behaves as it should. Same speed as before; the hardware feature behind it is just off by default now
- **Mellanox cards:** a leftover DSM driver could mix with ours and crash once a Mellanox card was fitted. Fixed
- **Many more USB serial adapters** (USB-to-RS232/RS485 dongles) and **LTE/GSM modems** for SMS gateways. Zigbee, Thread and Z-Wave sticks were already supported
- eMMC tools (like mmc-utils) work again instead of failing on every multi-command request

**Graphics**
- **Graphics driver backport (Apex) updated** to `2026.02.3`
- **AMD Ryzen AI 300 (Strix Point) and Ryzen AI 9 465–475 (Gorgon Point):** the missing driver support and firmware have been added. Strix Halo, Krackan Point and RDNA 4 are not supported yet
- **Intel Arrow Lake** graphics runs on the i915 driver. Lunar Lake and Panther Lake still are not supported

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
- **Fan control for the Minisforum N5, N5 Pro and N5 Air**

**Network & USB**
- **Aquantia/Marvell AQC 10GbE cards** no longer log "Driver has suspect GRO implementation" and TCP behaves as it should. Same speed as before; the hardware feature behind it is just off by default now
- **Mellanox cards:** a leftover DSM driver could mix with ours and crash once a Mellanox card was fitted. Fixed
- **Many more USB serial adapters** (USB-to-RS232/RS485 dongles) and **LTE/GSM modems** for SMS gateways. Zigbee, Thread and Z-Wave sticks were already supported
- eMMC tools (like mmc-utils) work again instead of failing on every multi-command request

**Graphics**
- **Graphics driver backport (Apex) updated** to `2026.02.3`
- **AMD Ryzen AI 300 (Strix Point) and Ryzen AI 9 465–475 (Gorgon Point):** the missing driver support and firmware have been added. Strix Halo, Krackan Point and RDNA 4 are not supported yet
- **Intel Arrow Lake** graphics runs on the i915 driver. Lunar Lake and Panther Lake still are not supported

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
- **Fan control for the Minisforum N5, N5 Pro and N5 Air**

**Network & USB**
- **Aquantia/Marvell AQC 10GbE cards** no longer log "Driver has suspect GRO implementation" and TCP behaves as it should. Same speed as before; the hardware feature behind it is just off by default now
- **Mellanox cards:** a leftover DSM driver could mix with ours and crash once a Mellanox card was fitted. Fixed
- **Many more USB serial adapters** (USB-to-RS232/RS485 dongles) and **LTE/GSM modems** for SMS gateways. Zigbee, Thread and Z-Wave sticks were already supported
- eMMC tools (like mmc-utils) work again instead of failing on every multi-command request

**Graphics**
- **Graphics driver backport (Apex) updated** to `2026.02.3`
- **AMD Ryzen AI 300 (Strix Point) and Ryzen AI 9 465–475 (Gorgon Point):** the missing driver support and firmware have been added. Strix Halo, Krackan Point and RDNA 4 are not supported yet
- **Intel Arrow Lake** graphics runs on the i915 driver. Lunar Lake and Panther Lake still are not supported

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
- Fixed a crash where a disk-identification helper called itself in a loop and took down the boot as soon as one real SATA disk was present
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

