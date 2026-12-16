# Archer-C2300-OpenWRT-Linux-6.18-build-Latest-Release-Full-Support-2.4ghz-5ghz

Since 2017, the Archer C2300 V1 known as the Archer C2300 was known famously for it's stealth design where it's flagship type hardware was packed inside a mid range shell. I had mine since 2017 and thought to myself "Why should I abandon this i'll get it working as T01iK got a port for it" so, I went and compiled it, and it was nice. 5ghz range was garbage. So I reverted to stock. Then 1 month later (This Month) I remembered about it even though last month I wanted to forget about it. So I flashed again, fixed the range and was happy. The missing 2.4ghz radio bothered me. So then I did more research and found out it used a SoftMAC driver instead of a FullMAC driver which the 5ghz used. I compiled with b43-ac-wip as I found aleferri a developer, commented on https://github.com/openwrt/openwrt/#24902. So then I compiled with that. Then I waited for so many days, and finally got approval of my account on the OpenWRT forum. Here is my comment: https://forum.openwrt.org/t/support-for-tp-link-archer-c2300/24957/40 https://forum.openwrt.org/t/support-for-tp-link-archer-c2300/24957/41. Then aleferri replied to me a few days later. Here is the comment:
https://forum.openwrt.org/t/support-for-tp-link-archer-c2300/24957/43
Then I compiled with it. I had to do so many edits such as these: https://github.com/aleferri/b43-next/pull/108 https://github.com/aleferri/b43-next/pull/86 https://github.com/aleferri/b43-next/pull/76
During when 5ghz was only working that was when I installed Tailscale. This.bin does not include any package just pure stock OpenWRT.
The last link I mentioned was just for backporting but was not needed for this .bin as it was Linux 6.18. Then I develioped a plan which you can see in this and I also included the test results: https://forum.openwrt.org/t/support-for-tp-link-archer-c2300/24957/57 https://forum.openwrt.org/t/support-for-tp-link-archer-c2300/24957/58
Then it all worked out, T01iK updated PR #24902 then he credited me,aleferri,flatstik,rkboni, and egc112 for the work done.
The rest is a copy paste from my old repo



 DO NOT CLICK ON THIS LINK: https://github.com/RouteryGuy/Archer-C2300-V1-OpenWRT-Full-working-build/tree/main

 This repository is again new not old after just maybe 0 days of opening, since I let go of on to Linux 6.12. PR #76 is now officially closed by me and will be missed for bringing up b43-next on the C2300 with Linux 6.12. Go ahead to the new repository: NO LINK HERE FARTERYGUY by the way I am roasting myself not you. Here is the link but do not go to it: https://github.com/RouteryGuy/Archer-C2300-V1-OpenWRT-Full-working-build/tree/main
 don't go to this link as well: https://github.com/RouteryGuy/Archer-C2300-V1-Firmware-Download-
The Archer C2300, what I call a Farcher C2300 after my sleep deprivation in my PR #86 https://github.com/aleferri/b43-next/pull/86 is now fully supported unofficially with the 2.4ghz radio, SPEC: BCM4360 with a in-built BCM2069 radio with 802.11ac Wave 1 in 2.4ghz mode 3x3 MIMO 40Mhz stream for the V1  which maxes out at 450 Mbps but boosts to 600 Mbps with NitroQAM on stock firmware, OpenWRT does not support NitroQAM although I will work out on it and the 5ghz radio, BCM4365E with a in-built BCM20693 Radio 802.11ac Wave 2 with MU-MIMO 3x3 stream on the V1 which maxes out at 1300 Mbps but boosts up to 1625 Mbps on NitroQAM. The Archer C2300 V1 also has a BCM 4906 SoC with a clock speed of 1.8 Ghz and 2 cores aka a dual core SoC System-on-Chip. Even more powerful than my Firestick Model E9L29Y aka mantis which has been rooted by me! It also has 512 MB of DDR3 RAM and 128MB of SPI NAND Flash, particularly the Macronix MX30LF1G18AC or ESMT F59L1G81LA. This build also implements a fallback SPROM that b43-next uses incase it fails to read from Fallback SPROM, which for me it always does. No DTS tree for SPROM patch since upstream OpenWrt's BCM4908 DTS (bcm4906-tplink-archer-c2300-v1.dts) does not define a brcm,sprom fixup node on the PCIe bus (0001:01:00.0), so bcma_arch_fallback_sprom returns -22 (-EINVAL) unless bcma-next/sprom.c supplies the fallback directly. The MSI fix also guarentees that the b43-next driver does not print a ERROR: Cannot request IRQ-0 error. The build is also built across bcma-next which does not use B43_KERNEL_BUS=y so that no PLL lock timeout occurs. It also has backported b43-next from Linux 6.18 to Linux 6.12 using PR #76 https://github.com/aleferri/b43-next/pull/76 and it also fixes the FEM issue from PR #108 https://github.com/aleferri/b43-next/pull/108. This build also enables a hardcoded FEM table for the brcmfmac driver to read, since some C2300 units come with bad tp_data from the factory like mine did. So, this build has a FEM table that automatically sets the FEMs to full power. FEM - Front End Module. This same fix was for the 2.4ghz radio too as observed the Netgear R7000's FEM tables from b43-next, the C2300 uses a multi-step process to initialize the FEMs. femctrl = 3, sub = 5. 

No build is here at the moment so please wait for a few hours/minutes/days/years/decades/centuries while I am compiling

A century has passed and now it is December 16 2026 That my .bin has finished at 7 hours whatever minutes PM. Tested on the C2300 V1 and now it works out of the box directly with 2.4ghz! No NitroQAM and there is DTS SPROM fixup though. (NitroQAM and TurboQAM will never be supported as OpenWRT maintainers will reject it.)

These next few steps are copy-pasted from my old README with a few edits.

FOR FLASHING OPENWRT AND REVERTING TO STOCK!

DO NOT FLASH ON V2 SINCE IT DOES NOT HAVE CFE!!!!

This repository is new so don't go ahead to the old repository: Do not click on this: https://github.com/RouteryGuy/Archer-C2300-V1-Firmware-Download-

1. Download the firmware file from here.

2. Rename it to "ArcherC2300v1_tp_recovery"

3. If your PC has file format or whatever it is called turned off, do not add.bin as the bootloader will not accept it.

4. If it is on and you see the file format, make sure .bin is there at the end. Mine has it turned on and flashing is successful.

5. Next, I recommend you to not make it your main router after this and replace it with a better router maybe.

6. Now download a free software like Tftpd64 and make the file directory to whatever folder you kept it in.

7. Next, set your PC's Static IP to 192.168.0.66 (For windows, press WIN+R at the same time or right click on the Windows Start Icon and press Run. Then type ncpa.cpl and once youare in the config menu, Right click on Ethernet, right click on TCP/IPv4 Properties and select properties, then choose set your own IP or whatever it is called.

8. Set the IP to 192.168.0.66, and Subnet Mask will be 255.255.255.0 no default gateway is needed.)

9. Turn off the router.

10. Next, while it is off, press and hold the Reset pin button and turn on the router, until you see the WPS light on at the top.

11. Tftpd64 will start the transfer. Once it is done, you are successfully in OpenWRT!

12. Next to enter OpenWRT, type 192.168.1.1

13. Log into OpenWRT with root, then password root.

14. Now you have wireless freedom and good not garbage range!

To revert back to stock, use the mtd functiom in the SSH terminal.

1. To log in, type ssh root@192.168.1.1

2. It will ask you for a fingerprint thingy or whatever.

3. Type yes.

4. Then type the password "root"

5. Type this command: 
```sh
cat /proc/mtd
```
6. You will see a firmware directory.

7. Then exit the SSH Shell.

8. Once you are out, open the folder of your Archer firmware file. I name it ArcherC2300v1_tp_recovery

9. Type or paste this command:
```powershell
$bytes = [System.IO.File]::ReadAllBytes(".\Your_Firmware_Name.bin")
$text = [System.Text.Encoding]::ASCII.GetString($bytes)
$offset = $text.IndexOf("fwup-ptn")
"Offset in decimal: $offset | Hex: 0x{0:X}" -f $offset
```

10. Replace Your Firmware Name with whatever the file name is.

Note: On most TP-Link Broadcom/SafeLoader images, this prints 131584 (0x20200) or 524800 (0x80200).

11. If it returns -1, use 0x20200 (131584) as the standard TP-Link bootloader skip length.

12. After it is done, then type or paste this command:
```powershell
$inFile  = ".\Your_Firmware_File.bin"
$outFile = ".\ArcherC2300v1_tp_recovery.bin"
$skip    = 0x20200  # Replace with the exact $offset found in Step 1

$bytes = [System.IO.File]::ReadAllBytes($inFile)
$stripped = $bytes[$skip..($bytes.Length - 1)]
[System.IO.File]::WriteAllBytes($outFile, $stripped)
```


Note again: Replace "Your_Firmware_File" with the name but not .bin


Note 2: Please do not change the name of the stripped bootloader bin file.

13. After that, type this command:
```powershell
Get-Item $inFile, $outFile | Select-Object Name, Length
[System.Text.Encoding]::ASCII.GetString([System.IO.File]::ReadAllBytes($outFile)[0..31])
```

Note: ArcherC2300v1_tp_recovery.bin will be smaller than the original file by $skip bytes (e.g., 131,584 bytes smaller),
and the first 32 characters will show fwup-ptn (or your kernel header) instead of U-Boot/CFE strings.

14. After that, download a free software called WinSCP.

15. Then make whatever a session just type the Host, 192.168.1.1, then in username type root and password root.

16. Then drag and drop your stripped firmware file into the tmp folder.

17. Then after that, paste this command:
```sh
mtd -r write /tmp/ArcherC2300v1_tp_recovery.bin firmware
```
Note: If it does not reboot, type:
```sh
reboot
```
And wallah! You are back into Stock firmware.

@RouteryGuy - Firmware Compiler and README Writer along with b43-next driver contributor along with openwrt contributor and Archer C2300 2.4ghz developer.
-----------------------------------------------------------------------------------------------------------------------------------------------------


Bootlogs:

BIG-FART:~$ ssh root@192.168.1.1


BusyBox v1.38.0 (2026-05-13 02:19:59 UTC) built-in shell (ash)

  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 OpenWrt SNAPSHOT, r0+80-954fb2b202
 -----------------------------------------------------

 === WARNING! =====================================
 There is no root password defined on this device!
 Use the "passwd" command to set up a new password
 in order to prevent unauthorized SSH logins.
 --------------------------------------------------

root@OpenWrt:~# dmesg
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x420f1000]
[    0.000000] Linux version 6.18.67 (dennis-edubuntu-24-04lts@dennis-edubuntu-24-04lts-HP-Pavilion-x360-Convertible) (aarch64-openwrt-linux-musl-gcc (OpenWrt GCC 15.3.0 toolchain-357d8dbb03) 15.3.0, GNU ld (GNU Binutils) 2.46.1) #0 SMP Tue Dec 15 08:20:30 2026
[    0.000000] Machine model: TP-Link Archer C2300 V1
[    0.000000] earlycon: bcm63xx_uart0 at MMIO 0x00000000ff800640 (options '')
[    0.000000] printk: legacy bootconsole [bcm63xx_uart0] enabled
[    0.000000] [Firmware Bug]: Kernel image misaligned at boot, please fix your bootloader!
[    0.000000] OF: reserved mem: 0x0000000000000000..0x0000000000000fff (4 KiB) map non-reusable cfe-stub@0
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000000000000-0x000000001fffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000000000000-0x000000001fffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000000000000-0x000000001fffffff]
[    0.000000] percpu: Embedded 18 pages/cpu s34456 r8192 d31080 u73728
[    0.000000] pcpu-alloc: s34456 r8192 d31080 u73728 alloc=18*4096
[    0.000000] pcpu-alloc: [0] 0 [0] 1 
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] alternatives: applying boot alternatives
[    0.000000] Kernel command line: earlycon=bcm63xx_uart,0xff800640 console=ttyS0,115200
[    0.000000] printk: log buffer data + meta data: 131072 + 458752 = 589824 bytes
[    0.000000] Dentry cache hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    0.000000] Inode-cache hash table entries: 32768 (order: 6, 262144 bytes, linear)
[    0.000000] software IO TLB: SWIOTLB bounce buffer size adjusted to 0MB
[    0.000000] software IO TLB: area num 2.
[    0.000000] software IO TLB: mapped [mem 0x000000001f540000-0x000000001f5c0000] (0MB)
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 131072
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
[    0.000000] rcu: Hierarchical RCU implementation.
[    0.000000] rcu: 	RCU restricting CPUs from NR_CPUS=4 to nr_cpu_ids=2.
[    0.000000] 	Tracing variant of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 10 jiffies.
[    0.000000] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=2
[    0.000000] RCU Tasks Trace: Setting shift to 1 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=2.
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] Root IRQ handler: gic_handle_irq
[    0.000000] GIC: Using split EOI/Deactivate mode
[    0.000000] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    0.000000] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.000000] arch_timer: cp15 timer running at 50.00MHz (phys).
[    0.000000] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0xb8812736b, max_idle_ns: 440795202655 ns
[    0.000000] sched_clock: 56 bits at 50MHz, resolution 20ns, wraps every 4398046511100ns
[    0.008357] Calibrating delay loop (skipped), value calculated using timer frequency.. 100.00 BogoMIPS (lpj=500000)
[    0.019042] pid_max: default: 32768 minimum: 301
[    0.025607] Mount-cache hash table entries: 1024 (order: 1, 8192 bytes, linear)
[    0.033068] Mountpoint-cache hash table entries: 1024 (order: 1, 8192 bytes, linear)
[    0.045420] rcu: Hierarchical SRCU implementation.
[    0.050273] rcu: 	Max phase no-delay instances is 1000.
[    0.055972] smp: Bringing up secondary CPUs ...
[    0.060826] Detected VIPT I-cache on CPU1
[    0.060896] CPU1: Booted secondary processor 0x0000000001 [0x420f1000]
[    0.060945] smp: Brought up 1 node, 2 CPUs
[    0.075926] SMP: Total of 2 processors activated.
[    0.080764] CPU: All CPU(s) started at EL2
[    0.084981] CPU features: detected: 32-bit EL0 Support
[    0.090262] CPU features: detected: CRC32 instructions
[    0.095570] alternatives: applying system-wide alternatives
[    0.101407] CPU features: emulated: Privileged Access Never (PAN) using TTBR0_EL1 switching
[    0.110187] Memory: 499268K/524288K available (8000K kernel code, 802K rwdata, 2160K rodata, 768K init, 279K bss, 23060K reserved, 0K cma-reserved)
[    0.125921] posixtimers hash table entries: 1024 (order: 2, 16384 bytes, linear)
[    0.133503] futex hash table entries: 512 (32768 bytes on 1 NUMA nodes, total 32 KiB, linear).
[    0.142375] 29712 pages in range for non-PLT usage
[    0.142378] 521232 pages in range for PLT usage
[    0.148279] pinctrl core: initialized pinctrl subsystem
[    0.159030] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.165296] DMA: preallocated 128 KiB GFP_KERNEL pool for atomic allocations
[    0.172500] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.180480] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.188782] ASID allocator initialised with 65536 entries
[    0.195796] /pcie@80040000: Fixed dependency cycle(s) with /pcie@80040000
[    0.202840] /pcie@80050000: Fixed dependency cycle(s) with /pcie@80050000
[    0.221255] clocksource: Switched to clocksource arch_sys_counter
[    0.229189] NET: Registered PF_INET protocol family
[    0.234235] IP idents hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.242530] tcp_listen_portaddr_hash hash table entries: 256 (order: 0, 4096 bytes, linear)
[    0.251063] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.259044] TCP established hash table entries: 4096 (order: 3, 32768 bytes, linear)
[    0.267032] TCP bind hash table entries: 4096 (order: 5, 131072 bytes, linear)
[    0.274554] TCP: Hash tables configured (established 4096 bind 4096)
[    0.281202] MPTCP token hash table entries: 512 (order: 2, 12288 bytes, linear)
[    0.288742] UDP hash table entries: 256 (order: 2, 16384 bytes, linear)
[    0.295491] UDP-Lite hash table entries: 256 (order: 2, 16384 bytes, linear)
[    0.302943] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.308710] PCI: CLS 0 bytes, default 64
[    0.313539] workingset: timestamp_bits=46 max_order=17 bucket_order=0
[    0.320309] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.326244] jffs2: version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 2001-2006 Red Hat, Inc.
[    0.337495] cryptd: max_cpu_qlen set to 1000
[    0.345952] ff800640.serial: ttyS0 at MMIO 0xff800640 (irq = 13, base_baud = 1562500) is a bcm63xx_uart
[    0.355613] printk: legacy console [ttyS0] enabled
[    0.365398] printk: legacy bootconsole [bcm63xx_uart0] disabled
[    0.378668] nand: device found, Manufacturer ID: 0xc8, Chip ID: 0xd1
[    0.385153] nand: ESMT NAND 128MiB 3,3V 8-bit
[    0.389619] nand: 128 MiB, SLC, erase size: 128 KiB, page size: 2048, OOB size: 64
[    0.397437] bcmbca_nand ff801800.nand-controller: detected 128MiB total, 128KiB blocks, 2KiB pages, 16B OOB, 8-bit, BCH-4
[    0.409854] Bad block table found at page 65472, version 0x01
[    0.417535] Bad block table found at page 65408, version 0x01
[    0.423786] 4 fixed-partitions partitions found on MTD device brcmnand.0
[    0.430626] OF: Bad cell count for /bus@ff800000/nand-controller@1800/nand@0/partitions
[    0.438867] OF: Bad cell count for /bus@ff800000/nand-controller@1800/nand@0/partitions
[    0.447214] OF: Bad cell count for /bus@ff800000/nand-controller@1800/nand@0/partitions
[    0.455393] OF: Bad cell count for /bus@ff800000/nand-controller@1800/nand@0/partitions
[    0.463700] OF: Bad cell count for /bus@ff800000/nand-controller@1800/nand@0/partitions
[    0.471883] OF: Bad cell count for /bus@ff800000/nand-controller@1800/nand@0/partitions
[    0.480180] Creating 4 MTD partitions on "brcmnand.0":
[    0.485410] 0x000000000000-0x000000100000 : "cferom"
[    0.491007] 0x000000100000-0x000003a00000 : "backup"
[    0.496392] 0x000003a00000-0x000007300000 : "firmware"
[    0.671691] 2 cfe-bootfs partitions found on MTD device firmware
[    0.677800] Creating 2 MTD partitions on "firmware":
[    0.682915] 0x000000000000-0x000000900000 : "bootfs"
[    0.688338] 0x000000900000-0x000003900000 : "ubi"
[    0.693475] 0x000007300000-0x000008000000 : "tp_data"
[    0.700562] ubi0: attaching mtd5
[    0.703820] ubi0: MTD device 5 is write-protected, attach in read-only mode
[    0.788247] ubi0: scanning is finished
[    0.841490] ubi0: attached mtd5 (name "tp_data", size 13 MiB)
[    0.847332] ubi0: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
[    0.854417] ubi0: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
[    0.861402] ubi0: VID header offset: 2048 (aligned 2048), data offset: 4096
[    0.868567] ubi0: good PEBs: 100, bad PEBs: 4, corrupted PEBs: 0
[    0.874752] ubi0: user volume: 1, internal volumes: 1, max. volumes count: 128
[    0.882189] ubi0: max/mean erase counter: 323/186, WL threshold: 4096, image sequence number: 36006827
[    0.891776] ubi0: available PEBs: 24, total reserved PEBs: 76, PEBs reserved for bad PEB handling: 16
[    0.901282] ubi0: background thread "ubi_bgt0d" started, PID 149
[    0.904294] unimac-mdio 800c05c0.mdio: Broadcom UniMAC MDIO bus
[    0.915244] brcm-sf2 80080000.ethernet-switch: found switch: BCM4908, rev 0
[    0.923738] bcm7038-wdt ff800428.watchdog: Registered BCM7038 Watchdog
[    0.931005] NET: Registered PF_INET6 protocol family
[    0.936904] Segment Routing with IPv6
[    0.940612] In-situ OAM (IOAM) with IPv6
[    0.944681] NET: Registered PF_PACKET protocol family
[    0.950042] 8021q: 802.1Q VLAN Support v1.8
[    0.964330] brcmstb-usb-phy 8000c200.usb-phy: Clock not found in Device Tree
[    0.971704] brcmstb-usb-phy 8000c200.usb-phy: USB3.0 clock not found in Device Tree
[    0.979513] brcmstb-usb-phy 8000c200.usb-phy: Suspend Clock not found in Device Tree
[    0.987500] brcmstb-usb-phy 8000c200.usb-phy: Wake interrupt missing, system wake not supported
[    0.996646] brcm-pcie 80040000.pcie: host bridge /pcie@80040000 ranges:
[    1.003403] brcm-pcie 80040000.pcie:      MEM 0x00c0000000..0x00cfffffff -> 0x00c0000000
[    1.011729] brcm-pcie 80040000.pcie:   IB MEM 0x0000000000..0x001fffffff -> 0x0000000000
[    1.020819] brcm-pcie 80040000.pcie: PCI host bridge to bus 0000:00
[    1.027211] pci_bus 0000:00: root bus resource [bus 00-ff]
[    1.032858] pci_bus 0000:00: root bus resource [mem 0xc0000000-0xcfffffff]
[    1.039947] pci 0000:00:00.0: [14e4:4906] type 01 class 0x060400 PCIe Root Port
[    1.047466] pci 0000:00:00.0: PCI bridge to [bus 00]
[    1.052566] pci 0000:00:00.0:   bridge window [mem 0x00000000-0x000fffff]
[    1.059544] pci 0000:00:00.0:   bridge window [mem 0x00000000-0x000fffff 64bit pref]
[    1.067553] pci 0000:00:00.0: PME# supported from D0 D3hot
[    1.073880] pci 0000:00:00.0: bridge configuration invalid ([bus 00-00]), reconfiguring
[    1.191257] brcm-pcie 80040000.pcie: clkreq-mode set to default
[    1.197275] brcm-pcie 80040000.pcie: link up, 5.0 GT/s PCIe x1 (!SSC)
[    1.203941] pci 0000:01:00.0: [14e4:4365] type 00 class 0x028000 PCIe Endpoint
[    1.211384] pci 0000:01:00.0: BAR 0 [mem 0x00000000-0x00007fff 64bit]
[    1.217974] pci 0000:01:00.0: BAR 2 [mem 0x00000000-0x007fffff 64bit]
[    1.224609] pci 0000:01:00.0: BAR 4 [mem 0x00000000-0x000fffff 64bit pref]
[    1.231798] pci 0000:01:00.0: supports D1 D2
[    1.236255] pci_bus 0000:01: busn_res: [bus 01-ff] end is updated to 01
[    1.243011] pci 0000:00:00.0: bridge window [mem 0xc0000000-0xc08fffff]: assigned
[    1.250695] pci 0000:00:00.0: bridge window [mem 0xc0900000-0xc09fffff 64bit pref]: assigned
[    1.259395] pci 0000:01:00.0: BAR 2 [mem 0xc0000000-0xc07fffff 64bit]: assigned
[    1.266923] pci 0000:01:00.0: BAR 4 [mem 0xc0900000-0xc09fffff 64bit pref]: assigned
[    1.274898] pci 0000:01:00.0: BAR 0 [mem 0xc0800000-0xc0807fff 64bit]: assigned
[    1.282423] pci 0000:00:00.0: PCI bridge to [bus 01]
[    1.287521] pci 0000:00:00.0:   bridge window [mem 0xc0000000-0xc08fffff]
[    1.294512] pci 0000:00:00.0:   bridge window [mem 0xc0900000-0xc09fffff 64bit pref]
[    1.302487] pci_bus 0000:00: resource 4 [mem 0xc0000000-0xcfffffff]
[    1.308934] pci_bus 0000:01: resource 1 [mem 0xc0000000-0xc08fffff]
[    1.315391] pci_bus 0000:01: resource 2 [mem 0xc0900000-0xc09fffff 64bit pref]
[    1.323158] brcm-pcie 80050000.pcie: host bridge /pcie@80050000 ranges:
[    1.329901] brcm-pcie 80050000.pcie:      MEM 0x00d0000000..0x00dfffffff -> 0x00d0000000
[    1.338237] brcm-pcie 80050000.pcie:   IB MEM 0x0000000000..0x001fffffff -> 0x0000000000
[    1.347190] brcm-pcie 80050000.pcie: PCI host bridge to bus 0001:00
[    1.353572] pci_bus 0001:00: root bus resource [bus 00-ff]
[    1.359209] pci_bus 0001:00: root bus resource [mem 0xd0000000-0xdfffffff]
[    1.366303] pci 0001:00:00.0: [14e4:4906] type 01 class 0x060400 PCIe Root Port
[    1.373826] pci 0001:00:00.0: PCI bridge to [bus 00]
[    1.378922] pci 0001:00:00.0:   bridge window [mem 0x00000000-0x000fffff]
[    1.385916] pci 0001:00:00.0:   bridge window [mem 0x00000000-0x000fffff 64bit pref]
[    1.393906] pci 0001:00:00.0: PME# supported from D0 D3hot
[    1.400196] pci 0001:00:00.0: bridge configuration invalid ([bus 00-00]), reconfiguring
[    1.511255] brcm-pcie 80050000.pcie: clkreq-mode set to default
[    1.517272] brcm-pcie 80050000.pcie: link up, 5.0 GT/s PCIe x1 (!SSC)
[    1.523936] pci 0001:01:00.0: [14e4:4360] type 00 class 0x028000 PCIe Endpoint
[    1.531380] pci 0001:01:00.0: BAR 0 [mem 0x00000000-0x00007fff 64bit]
[    1.538072] pci 0001:01:00.0: supports D1 D2
[    1.542496] pci_bus 0001:01: busn_res: [bus 01-ff] end is updated to 01
[    1.549238] pci 0001:00:00.0: bridge window [mem 0xd0000000-0xd00fffff]: assigned
[    1.556945] pci 0001:01:00.0: BAR 0 [mem 0xd0000000-0xd0007fff 64bit]: assigned
[    1.564477] pci 0001:00:00.0: PCI bridge to [bus 01]
[    1.569571] pci 0001:00:00.0:   bridge window [mem 0xd0000000-0xd00fffff]
[    1.576567] pci_bus 0001:00: resource 4 [mem 0xd0000000-0xdfffffff]
[    1.583015] pci_bus 0001:01: resource 1 [mem 0xd0000000-0xd00fffff]
[    1.591110] brcm-sf2 80080000.ethernet-switch: found switch: BCM4908, rev 0
[    1.598657] brcm-sf2 80080000.ethernet-switch: configuring for fixed/internal link mode
[    1.607228] brcm-sf2 80080000.ethernet-switch lan4 (uninitialized): PHY [800c05c0.mdio--1:08] driver [Generic PHY] (irq=POLL)
[    1.611260] brcm-sf2 80080000.ethernet-switch: Link is Up - 1Gbps/Full - flow control off
[    1.619774] brcm-sf2 80080000.ethernet-switch lan3 (uninitialized): PHY [800c05c0.mdio--1:09] driver [Generic PHY] (irq=POLL)
[    1.639727] brcm-sf2 80080000.ethernet-switch lan2 (uninitialized): PHY [800c05c0.mdio--1:0a] driver [Generic PHY] (irq=POLL)
[    1.652121] brcm-sf2 80080000.ethernet-switch lan1 (uninitialized): PHY [800c05c0.mdio--1:0b] driver [Generic PHY] (irq=POLL)
[    1.664537] brcm-sf2 80080000.ethernet-switch wan (uninitialized): PHY [800c05c0.mdio--1:0c] driver [Generic PHY] (irq=POLL)
[    1.676579] eth0: mtu greater than device maximum
[    1.681349] bcm4908_enet 80002000.ethernet eth0: error -22 setting MTU to 1504 to include DSA overhead
[    1.690927] bcm4908_enet 80002000.ethernet eth0: entered promiscuous mode
[    1.697950] DSA: tree 0 setup
[    1.701963] brcm-sf2 80080000.ethernet-switch: Starfighter 2 top: 4.07, core: 5.00, IRQs: 15, 16
[    1.711453] UBI: auto-attach mtd4
[    1.714800] ubi1: attaching mtd4
[    1.980640] ubi1: scanning is finished
[    2.031599] ubi1: attached mtd4 (name "ubi", size 48 MiB)
[    2.037077] ubi1: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
[    2.044162] ubi1: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
[    2.051143] ubi1: VID header offset: 2048 (aligned 2048), data offset: 4096
[    2.058316] ubi1: good PEBs: 384, bad PEBs: 0, corrupted PEBs: 0
[    2.064498] ubi1: user volume: 2, internal volumes: 1, max. volumes count: 128
[    2.071934] ubi1: max/mean erase counter: 9/4, WL threshold: 4096, image sequence number: 1597897566
[    2.081343] ubi1: available PEBs: 0, total reserved PEBs: 384, PEBs reserved for bad PEB handling: 20
[    2.090842] ubi1: background thread "ubi_bgt1d" started, PID 403
[    2.091684] block ubiblock1_0: created from ubi1:0(rootfs)
[    2.102672] ubiblock: device ubiblock1_0 (rootfs) set to be root filesystem
[    2.109930] clk: Disabling unused clocks
[    2.113895] PM: genpd: Disabling unused power domains
[    2.119246] check access for rdinit=/init failed: -2, ignoring
[    2.127477] VFS: Mounted root (squashfs filesystem) readonly on device 254:0.
[    2.135062] Freeing unused kernel memory: 768K
[    2.139601] Run /sbin/init as init process
[    2.143767]   with arguments:
[    2.143769]     /sbin/init
[    2.143772]   with environment:
[    2.143774]     HOME=/
[    2.143777]     TERM=linux
[    2.413910] init: Console is alive
[    2.417431] init: - watchdog -
[    2.876962] kmodloader: loading kernel modules from /etc/modules-boot.d/*
[    2.910806] usbcore: registered new interface driver usbfs
[    2.916438] usbcore: registered new interface driver hub
[    2.921904] usbcore: registered new device driver usb
[    2.927797] gpio_button_hotplug: loading out-of-tree module taints kernel.
[    2.941368] ehci-platform 8000c300.usb: EHCI Host Controller
[    2.947150] ehci-platform 8000c300.usb: new USB bus registered, assigned bus number 1
[    2.955299] ehci-platform 8000c300.usb: irq 21, io mem 0x8000c300
[    2.981276] ehci-platform 8000c300.usb: USB 2.0 started, EHCI 1.00
[    2.987922] hub 1-0:1.0: USB hub found
[    2.991729] hub 1-0:1.0: 2 ports detected
[    2.998557] ohci-platform 8000c400.usb: Generic Platform OHCI controller
[    3.005431] ohci-platform 8000c400.usb: new USB bus registered, assigned bus number 2
[    3.013602] ohci-platform 8000c400.usb: irq 22, io mem 0x8000c400
[    3.075613] hub 2-0:1.0: USB hub found
[    3.079433] hub 2-0:1.0: 2 ports detected
[    3.091666] xhci-hcd 8000d000.usb: xHCI Host Controller
[    3.097008] xhci-hcd 8000d000.usb: new USB bus registered, assigned bus number 3
[    3.104774] xhci-hcd 8000d000.usb: USB2 root hub has no ports
[    3.110616] xhci-hcd 8000d000.usb: Host supports USB 3.0 SuperSpeed
[    3.117080] xhci-hcd 8000d000.usb: hcc params 0x0250f17c hci version 0x100 quirks 0x0000000000000010
[    3.126516] xhci-hcd 8000d000.usb: irq 23, io mem 0x8000d000
[    3.132555] usb usb3: We don't know the algorithms for LPM for this host, disabling LPM.
[    3.141166] hub 3-0:1.0: USB hub found
[    3.145066] hub 3-0:1.0: 2 ports detected
[    3.149977] kmodloader: done loading kernel modules from /etc/modules-boot.d/*
[    3.161656] init: - preinit -
[    3.459122] UBIFS (ubi0:0): read-only UBI device
[    3.464713] UBIFS (ubi0:0): Mounting in unauthenticated mode
[    3.501438] usb 3-2: new SuperSpeed USB device number 2 using xhci-hcd
[    3.520278] UBIFS (ubi0:0): recovery needed
[    3.565468] UBIFS (ubi0:0): recovery deferred
[    3.569912] UBIFS (ubi0:0): UBIFS: mounted UBI device 0, volume 0, name "tp_data", R/O mode
[    3.578481] UBIFS (ubi0:0): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
[    3.588693] UBIFS (ubi0:0): FS size: 5840896 bytes (5 MiB, 46 LEBs), max 56 LEBs, journal size 1015809 bytes (0 MiB, 6 LEBs)
[    3.600254] UBIFS (ubi0:0): reserved for root: 275879 bytes (269 KiB)
[    3.606886] UBIFS (ubi0:0): media format: w4/r0 (latest is w5/r0), UUID AA66D488-3C97-4FE1-A3D2-4D4FCA6681E3, small LPT model
[    3.805971] UBIFS (ubi0:0): un-mount UBI device 0
[    4.341263] random: crng init done
[    4.592229] brcm-sf2 80080000.ethernet-switch lan1: configuring for phy/internal link mode
[    6.681531] brcm-sf2 80080000.ethernet-switch lan1: Link is Up - 100Mbps/Full - flow control rx/tx
[    8.692521] UBIFS (ubi1:1): Mounting in unauthenticated mode
[    8.698364] UBIFS (ubi1:1): background thread "ubifs_bgt1_1" started, PID 621
[    8.805455] UBIFS (ubi1:1): UBIFS: mounted UBI device 1, volume 1, name "rootfs_data"
[    8.813450] UBIFS (ubi1:1): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
[    8.823664] UBIFS (ubi1:1): FS size: 38346752 bytes (36 MiB, 302 LEBs), max 312 LEBs, journal size 1904640 bytes (1 MiB, 15 LEBs)
[    8.835667] UBIFS (ubi1:1): reserved for root: 1811211 bytes (1768 KiB)
[    8.842485] UBIFS (ubi1:1): media format: w5/r0 (latest is w5/r0), UUID E1B8C9CA-6D9F-48AE-98B7-745BA9817DE0, small LPT model
[    8.855121] mount_root: overlay filesystem has not been fully initialized yet
[    8.862577] mount_root: switching to ubifs overlay
[    8.871203] overlayfs: null uuid detected in lower fs '/', falling back to xino=off,index=off,nfs_export=off.
[    9.027482] urandom-seed: Seed file not found (/etc/urandom.seed)
[    9.133128] brcm-sf2 80080000.ethernet-switch lan1: Link is Down
[    9.142364] procd: - early -
[    9.145309] procd: - watchdog -
[    9.680798] procd: - watchdog -
[    9.684154] procd: - ubus -
[    9.837044] procd: - init -
[   10.245210] urngd: v1.0.2 started.
[   10.249627] kmodloader: loading kernel modules from /etc/modules.d/*
[   10.400206] bcma-sprom bcm4360-sprom: patching SPROM with 27 fixups...
[   10.406918] bcma-sprom bcm4360-sprom: registered SPROM for [1:0]
[   10.413299] pci 0001:00:00.0: enabling device (0000 -> 0002)
[   10.419060] bcma-pci-bridge 0001:01:00.0: enabling device (0000 -> 0002)
[   10.426130] bcma-pci-bridge 0001:01:00.0: bus0: Found chip with id 0x4360, rev 0x03 and package 0x01
[   10.435494] bcma-pci-bridge 0001:01:00.0: bus0: Core 0 found: ChipCommon (manuf 0x4BF, id 0x800, rev 0x2B, class 0x0)
[   10.446452] bcma-pci-bridge 0001:01:00.0: bus0: Core 1 found: IEEE 802.11 (manuf 0x4BF, id 0x812, rev 0x2A, class 0x0)
[   10.457447] bcma-pci-bridge 0001:01:00.0: bus0: Core 2 found: ARM CR4 (manuf 0x4BF, id 0x83E, rev 0x02, class 0x0)
[   10.468113] bcma-pci-bridge 0001:01:00.0: bus0: Core 3 found: PCIe Gen2 (manuf 0x4BF, id 0x83C, rev 0x01, class 0x0)
[   10.478941] bcma-pci-bridge 0001:01:00.0: bus0: Core 4 found: USB 2.0 Device (manuf 0x4BF, id 0x81A, rev 0x11, class 0x0)
[   10.490269] bcma-pci-bridge 0001:01:00.0: bus0: Found rev 17 PMU (capabilities 0x10A22B11)
[   10.530240] bcma-pci-bridge 0001:01:00.0: bus0: Invalid SPROM read from the PCIe card, trying to use fallback SPROM
[   10.540940] bcma-pci-bridge 0001:01:00.0: bus0: PMU PLL pre-write: ctl2=0x00000c31 ctl3=0x0000100e
[   10.550165] bcma-pci-bridge 0001:01:00.0: bus0: PMU res mask pre-write: min=0x0000013b max=0x000001ff (writing min=0x00000000 max=0x000001ff)
[   10.565859] bcma-pci-bridge 0001:01:00.0: bus0: Bus registered
[   10.646105] Loading modules backported from Linux version v7.2-0-g8d3ae59288f1
[   10.653545] Backport generated by backports.git v5.15.58-1-198-g2580fa90cb79
[   10.772347] PPP generic driver version 2.4.2
[   10.777289] NET: Registered PF_PPPOX protocol family
[   10.815350] b43-phy0: Broadcom 4360 WLAN found (core revision 42)
[   10.821958] b43-phy0: Found PHY: Analog 12, Type 11 (AC), Revision 1
[   10.828425] b43-phy0: Found Radio: Manuf 0x17F, ID 0x2069, Revision 4, Version 0
[   10.836747] Broadcom 43xx driver loaded [ Features: PNL ]
[   10.848423] usbcore: registered new interface driver brcmfmac
[   10.854437] pci 0000:00:00.0: enabling device (0000 -> 0002)
[   10.860200] brcmfmac 0000:01:00.0: enabling device (0000 -> 0002)
[   10.893716] ieee80211 phy0: Selected rate control algorithm 'minstrel_ht'
[   10.971665] brcmfmac: brcmf_fw_alloc_request: using brcm/brcmfmac4366c-pcie for chip BCM43666/4
[   10.981783] b43_next bcma0:1: Led b43-phy0::radio renamed to b43-phy0::radio_1 due to name collision
[   10.996190] kmodloader: done loading kernel modules from /etc/modules.d/*
[   11.751641] brcmfmac: brcmf_c_process_clm_blob: no clm_blob available (err=-2), device may have limited channels available
[   11.763033] brcmfmac: brcmf_c_process_txcap_blob: no txcap_blob available (err=-2)
[   11.773054] brcmfmac: brcmf_c_preinit_dcmds: Firmware: BCM43666/4 wl0: Nov  5 2018 03:19:56 version 10.28.2 (r769115) FWID 01-d2cbb8fd
[   13.825345] br-lan: failed to start userspace STP (64512)
[   13.834601] brcm-sf2 80080000.ethernet-switch lan1: configuring for phy/internal link mode
[   13.844174] br-lan: port 1(lan1) entered blocking state
[   13.849497] br-lan: port 1(lan1) entered disabled state
[   13.855010] brcm-sf2 80080000.ethernet-switch lan1: entered allmulticast mode
[   13.862344] bcm4908_enet 80002000.ethernet eth0: entered allmulticast mode
[   13.869666] brcm-sf2 80080000.ethernet-switch lan1: entered promiscuous mode
[   13.880811] brcm-sf2 80080000.ethernet-switch lan2: configuring for phy/internal link mode
[   13.896979] br-lan: port 2(lan2) entered blocking state
[   13.902341] br-lan: port 2(lan2) entered disabled state
[   13.907717] brcm-sf2 80080000.ethernet-switch lan2: entered allmulticast mode
[   13.915390] brcm-sf2 80080000.ethernet-switch lan2: entered promiscuous mode
[   13.924016] brcm-sf2 80080000.ethernet-switch lan3: configuring for phy/internal link mode
[   13.933191] br-lan: port 3(lan3) entered blocking state
[   13.938530] br-lan: port 3(lan3) entered disabled state
[   13.943996] brcm-sf2 80080000.ethernet-switch lan3: entered allmulticast mode
[   13.951632] brcm-sf2 80080000.ethernet-switch lan3: entered promiscuous mode
[   13.960184] brcm-sf2 80080000.ethernet-switch lan4: configuring for phy/internal link mode
[   13.969485] br-lan: port 4(lan4) entered blocking state
[   13.974856] br-lan: port 4(lan4) entered disabled state
[   13.980232] brcm-sf2 80080000.ethernet-switch lan4: entered allmulticast mode
[   13.987993] brcm-sf2 80080000.ethernet-switch lan4: entered promiscuous mode
[   13.998289] brcm-sf2 80080000.ethernet-switch wan: configuring for phy/internal link mode
[   15.233748] brcmfmac 0000:01:00.0 phy1-ap0: renamed from wlan0
[   15.329896] br-lan: port 5(phy1-ap0) entered blocking state
[   15.335717] br-lan: port 5(phy1-ap0) entered disabled state
[   15.341473] brcmfmac 0000:01:00.0 phy1-ap0: entered allmulticast mode
[   15.348263] brcmfmac 0000:01:00.0 phy1-ap0: entered promiscuous mode
[   15.851279] b43-phy0: Loading firmware version 784.2 (2012-08-15 21:43:22)
[   15.878302] b43-phy0: phy-ac: set_channel ch1 (2412 MHz) start
[   15.901507] b43-phy0: phy-ac: set_channel ch1 (2412 MHz) start
[   15.962405] brcm-sf2 80080000.ethernet-switch lan1: Link is Up - 100Mbps/Full - flow control rx/tx
[   15.963496] br-lan: port 6(phy0-ap0) entered blocking state
[   15.977300] br-lan: port 6(phy0-ap0) entered disabled state
[   15.983063] b43_next bcma0:1 phy0-ap0: entered allmulticast mode
[   15.989343] b43_next bcma0:1 phy0-ap0: entered promiscuous mode
[   15.995646] br-lan: port 1(lan1) entered blocking state
[   16.008190] b43-phy0: phy-ac: set_channel ch1 (2412 MHz) start
[   16.078177] b43-phy0: beaconing: width 1, tuned 1, MACCTL 0xc4160402, HOSTF5 0x0088, PRMAXTIME 0, PRTLEN 71, PRSSIDLEN 0x000e
[   16.089778] b43-phy0: beaconing: beacon phyctl 01c4 0000 0000, TX cores 0001 0007 0007 0007 0007
[   16.098842] b43-phy0: beaconing: 1.0 Mb/s direct 0x04ee basic 0x04ee, block 00c0 040a 0070 013a 040a 0228 02f2 0000 01ca 016a
[   16.110488] b43-phy0: beaconing: 2.0 Mb/s direct 0x04fc basic 0x04ee, block 0060 0414 0038 0102 0414 0114 01de 0000 014a 011a
[   16.122139] b43-phy0: beaconing: 5.5 Mb/s direct 0x050a basic 0x04ee, block 0022 0437 0015 00df 0437 0065 012e 0000 00f9 00e8
[   16.133784] b43-phy0: beaconing: 11.0 Mb/s direct 0x0518 basic 0x04ee, block 0011 846e 000b 00d4 846e 0033 00fc 0000 00e1 00d8
[   16.145520] b43-phy0: beaconing: 6.0 Mb/s direct 0x049e basic 0x049e, block 0020 01cb 0000 003c 08ab 0000 0410 0000 0054 0044
[   16.157171] b43-phy0: beaconing: 9.0 Mb/s direct 0x04a8 basic 0x049e, block 0014 01cf 0002 0034 08af 0002 0064 0000 0044 003c
[   16.168817] b43-phy0: beaconing: 12.0 Mb/s direct 0x04b2 basic 0x04b2, block 0010 01ca 0002 0030 08aa 0002 0054 0000 003c 0034
[   16.180554] b43-phy0: beaconing: 18.0 Mb/s direct 0x04bc basic 0x04b2, block 0008 01ce 0000 002c 08ae 0000 0044 0000 0034 0030
[   16.192295] b43-phy0: beaconing: 24.0 Mb/s direct 0x04c6 basic 0x04c6, block 0008 01c9 0002 002c 08a9 0002 003c 0010 0030 002c
[   16.204030] b43-phy0: beaconing: 36.0 Mb/s direct 0x04d0 basic 0x04c6, block 0004 01cd 0000 0028 08ad 0000 0034 0020 002c 002c
[   16.215769] b43-phy0: beaconing: 48.0 Mb/s direct 0x04da basic 0x04c6, block 0004 01c8 0000 0028 08a8 0000 0030 0030 002c 0028
[   16.227504] b43-phy0: beaconing: 54.0 Mb/s direct 0x04e4 basic 0x04c6, block 0000 01cc 0002 0028 08ac 0002 0030 0040 002c 0028
[   16.239306] br-lan: port 6(phy0-ap0) entered blocking state
[   17.161633] brcm-sf2 80080000.ethernet-switch wan: Link is Up - 1Gbps/Full - flow control rx/tx
[   17.492846] IPv6: MLD: clamping QRV from 1 to 2!
[   17.781504] br-lan: port 5(phy1-ap0) entered blocking state
[   18.001107] br-lan: port 1(lan1) entered learning state
[   18.006499] br-lan: port 1(lan1) entered forwarding state
[   19.001505] br-lan: port 6(phy0-ap0) entered learning state
[   19.007269] br-lan: port 6(phy0-ap0) entered forwarding state
[   20.003240] br-lan: port 5(phy1-ap0) entered learning state
[   20.009012] br-lan: port 5(phy1-ap0) entered forwarding state
[   22.021900] IPv6: MLD: clamping QRV from 1 to 2!
[   28.025120] IPv6: MLD: clamping QRV from 1 to 2!
[   34.027213] IPv6: MLD: clamping QRV from 1 to 2!
[   40.029462] IPv6: MLD: clamping QRV from 1 to 2!
[   46.031870] IPv6: MLD: clamping QRV from 1 to 2!
[   52.034697] IPv6: MLD: clamping QRV from 1 to 2!
[   58.036922] IPv6: MLD: clamping QRV from 1 to 2!
[   64.040026] IPv6: MLD: clamping QRV from 1 to 2!
[   70.045514] IPv6: MLD: clamping QRV from 1 to 2!
[   76.048402] IPv6: MLD: clamping QRV from 1 to 2!
[   82.052264] IPv6: MLD: clamping QRV from 1 to 2!
[   88.055414] IPv6: MLD: clamping QRV from 1 to 2!
[   94.057806] IPv6: MLD: clamping QRV from 1 to 2!
[  100.060902] IPv6: MLD: clamping QRV from 1 to 2!
[  106.069441] IPv6: MLD: clamping QRV from 1 to 2!
[  112.072138] IPv6: MLD: clamping QRV from 1 to 2!
[  118.074086] IPv6: MLD: clamping QRV from 1 to 2!
[  124.077179] IPv6: MLD: clamping QRV from 1 to 2!
[  130.080318] IPv6: MLD: clamping QRV from 1 to 2!
[  136.082738] IPv6: MLD: clamping QRV from 1 to 2!
[  142.084836] IPv6: MLD: clamping QRV from 1 to 2!
[  148.087022] IPv6: MLD: clamping QRV from 1 to 2!
[  154.088860] IPv6: MLD: clamping QRV from 1 to 2!
[  160.092470] IPv6: MLD: clamping QRV from 1 to 2!
[  166.095417] IPv6: MLD: clamping QRV from 1 to 2!
[  172.097479] IPv6: MLD: clamping QRV from 1 to 2!
[  178.099677] IPv6: MLD: clamping QRV from 1 to 2!
[  184.101805] IPv6: MLD: clamping QRV from 1 to 2!
[  190.104775] IPv6: MLD: clamping QRV from 1 to 2!
[  196.108122] IPv6: MLD: clamping QRV from 1 to 2!
[  202.110979] IPv6: MLD: clamping QRV from 1 to 2!
[  208.113347] IPv6: MLD: clamping QRV from 1 to 2!
[  214.115519] IPv6: MLD: clamping QRV from 1 to 2!
[  220.117622] IPv6: MLD: clamping QRV from 1 to 2!
[  226.119723] IPv6: MLD: clamping QRV from 1 to 2!
[  232.122664] IPv6: MLD: clamping QRV from 1 to 2!
[  238.125385] IPv6: MLD: clamping QRV from 1 to 2!
[  244.128222] IPv6: MLD: clamping QRV from 1 to 2!
[  250.130341] IPv6: MLD: clamping QRV from 1 to 2!
[  256.132452] IPv6: MLD: clamping QRV from 1 to 2!
[  262.135330] IPv6: MLD: clamping QRV from 1 to 2!
[  268.138513] IPv6: MLD: clamping QRV from 1 to 2!
[  274.140865] IPv6: MLD: clamping QRV from 1 to 2!
[  280.143941] IPv6: MLD: clamping QRV from 1 to 2!
[  286.146109] IPv6: MLD: clamping QRV from 1 to 2!
[  292.148276] IPv6: MLD: clamping QRV from 1 to 2!
[  298.154290] IPv6: MLD: clamping QRV from 1 to 2!
[  304.156726] IPv6: MLD: clamping QRV from 1 to 2!
[  310.159864] IPv6: MLD: clamping QRV from 1 to 2!
[  316.163741] IPv6: MLD: clamping QRV from 1 to 2!
[  322.165998] IPv6: MLD: clamping QRV from 1 to 2!
[  328.168064] IPv6: MLD: clamping QRV from 1 to 2!
[  334.172734] IPv6: MLD: clamping QRV from 1 to 2!
[  340.176368] IPv6: MLD: clamping QRV from 1 to 2!
[  346.178520] IPv6: MLD: clamping QRV from 1 to 2!
[  352.180589] IPv6: MLD: clamping QRV from 1 to 2!
[  358.182858] IPv6: MLD: clamping QRV from 1 to 2!
[  364.185700] IPv6: MLD: clamping QRV from 1 to 2!
[  370.189285] IPv6: MLD: clamping QRV from 1 to 2!
[  376.192440] IPv6: MLD: clamping QRV from 1 to 2!
[  382.196180] IPv6: MLD: clamping QRV from 1 to 2!
[  388.199312] IPv6: MLD: clamping QRV from 1 to 2!
[  394.201640] IPv6: MLD: clamping QRV from 1 to 2!
[  400.203815] IPv6: MLD: clamping QRV from 1 to 2!
[  406.206036] IPv6: MLD: clamping QRV from 1 to 2!
[  412.209814] IPv6: MLD: clamping QRV from 1 to 2!
[  418.212188] IPv6: MLD: clamping QRV from 1 to 2!
[  424.214325] IPv6: MLD: clamping QRV from 1 to 2!
[  430.216733] IPv6: MLD: clamping QRV from 1 to 2!
[  436.220630] IPv6: MLD: clamping QRV from 1 to 2!
[  442.223539] IPv6: MLD: clamping QRV from 1 to 2!
[  448.226666] IPv6: MLD: clamping QRV from 1 to 2!
[  454.229975] IPv6: MLD: clamping QRV from 1 to 2!
[  460.241315] IPv6: MLD: clamping QRV from 1 to 2!
[  466.244666] IPv6: MLD: clamping QRV from 1 to 2!
[  472.248337] IPv6: MLD: clamping QRV from 1 to 2!
[  478.250574] IPv6: MLD: clamping QRV from 1 to 2!
[  484.253623] IPv6: MLD: clamping QRV from 1 to 2!
[  490.256943] IPv6: MLD: clamping QRV from 1 to 2!
[  496.260218] IPv6: MLD: clamping QRV from 1 to 2!
[  502.264111] IPv6: MLD: clamping QRV from 1 to 2!
[  508.267051] IPv6: MLD: clamping QRV from 1 to 2!
[  514.270592] IPv6: MLD: clamping QRV from 1 to 2!
[  520.274278] IPv6: MLD: clamping QRV from 1 to 2!
[  526.277639] IPv6: MLD: clamping QRV from 1 to 2!
[  532.280814] IPv6: MLD: clamping QRV from 1 to 2!
[  538.282933] IPv6: MLD: clamping QRV from 1 to 2!
[  544.285840] IPv6: MLD: clamping QRV from 1 to 2!
[  550.288997] IPv6: MLD: clamping QRV from 1 to 2!
[  556.296832] IPv6: MLD: clamping QRV from 1 to 2!
[  562.300278] IPv6: MLD: clamping QRV from 1 to 2!
[  568.302727] IPv6: MLD: clamping QRV from 1 to 2!
[  574.305793] IPv6: MLD: clamping QRV from 1 to 2!
[  580.308783] IPv6: MLD: clamping QRV from 1 to 2!
[  586.311135] IPv6: MLD: clamping QRV from 1 to 2!
[  592.314086] IPv6: MLD: clamping QRV from 1 to 2!
[  598.316318] IPv6: MLD: clamping QRV from 1 to 2!
[  604.319260] IPv6: MLD: clamping QRV from 1 to 2!
[  610.322659] IPv6: MLD: clamping QRV from 1 to 2!
[  616.324904] IPv6: MLD: clamping QRV from 1 to 2!
[  622.327916] IPv6: MLD: clamping QRV from 1 to 2!
[  628.329959] IPv6: MLD: clamping QRV from 1 to 2!
[  634.332149] IPv6: MLD: clamping QRV from 1 to 2!
[  640.334135] IPv6: MLD: clamping QRV from 1 to 2!
[  646.336244] IPv6: MLD: clamping QRV from 1 to 2!
[  652.338559] IPv6: MLD: clamping QRV from 1 to 2!
[  658.340754] IPv6: MLD: clamping QRV from 1 to 2!
[  664.342824] IPv6: MLD: clamping QRV from 1 to 2!
[  670.344976] IPv6: MLD: clamping QRV from 1 to 2!
[  676.348483] IPv6: MLD: clamping QRV from 1 to 2!
[  682.352057] IPv6: MLD: clamping QRV from 1 to 2!
[  688.354668] IPv6: MLD: clamping QRV from 1 to 2!
[  694.357526] IPv6: MLD: clamping QRV from 1 to 2!
[  700.360462] IPv6: MLD: clamping QRV from 1 to 2!
[  706.364262] IPv6: MLD: clamping QRV from 1 to 2!
[  712.367116] IPv6: MLD: clamping QRV from 1 to 2!
[  718.370043] IPv6: MLD: clamping QRV from 1 to 2!
[  724.372245] IPv6: MLD: clamping QRV from 1 to 2!
[  730.374184] IPv6: MLD: clamping QRV from 1 to 2!
[  736.377310] IPv6: MLD: clamping QRV from 1 to 2!
[  742.379602] IPv6: MLD: clamping QRV from 1 to 2!
[  748.382566] IPv6: MLD: clamping QRV from 1 to 2!
[  754.385714] IPv6: MLD: clamping QRV from 1 to 2!
[  760.388312] IPv6: MLD: clamping QRV from 1 to 2!
[  766.391205] IPv6: MLD: clamping QRV from 1 to 2!
[  772.393401] IPv6: MLD: clamping QRV from 1 to 2!
[  778.395342] IPv6: MLD: clamping QRV from 1 to 2!
[  784.397856] IPv6: MLD: clamping QRV from 1 to 2!
[  790.401100] IPv6: MLD: clamping QRV from 1 to 2!
[  796.403869] IPv6: MLD: clamping QRV from 1 to 2!
[  802.406070] IPv6: MLD: clamping QRV from 1 to 2!
[  808.408147] IPv6: MLD: clamping QRV from 1 to 2!
[  814.410347] IPv6: MLD: clamping QRV from 1 to 2!
[  820.412390] IPv6: MLD: clamping QRV from 1 to 2!
[  826.415382] IPv6: MLD: clamping QRV from 1 to 2!
[  832.418533] IPv6: MLD: clamping QRV from 1 to 2!
[  838.420932] IPv6: MLD: clamping QRV from 1 to 2!
[  844.422989] IPv6: MLD: clamping QRV from 1 to 2!
[  850.425998] IPv6: MLD: clamping QRV from 1 to 2!
[  856.428314] IPv6: MLD: clamping QRV from 1 to 2!
[  862.430722] IPv6: MLD: clamping QRV from 1 to 2!
[  868.433744] IPv6: MLD: clamping QRV from 1 to 2!
[  874.436959] IPv6: MLD: clamping QRV from 1 to 2!
[  880.439699] IPv6: MLD: clamping QRV from 1 to 2!
[  886.442232] IPv6: MLD: clamping QRV from 1 to 2!
[  892.445094] IPv6: MLD: clamping QRV from 1 to 2!
[  898.448030] IPv6: MLD: clamping QRV from 1 to 2!
[  904.451234] IPv6: MLD: clamping QRV from 1 to 2!
[  910.453494] IPv6: MLD: clamping QRV from 1 to 2!
[  916.455767] IPv6: MLD: clamping QRV from 1 to 2!
[  922.459575] IPv6: MLD: clamping QRV from 1 to 2!
[  928.461993] IPv6: MLD: clamping QRV from 1 to 2!
[  934.464929] IPv6: MLD: clamping QRV from 1 to 2!
[  940.467060] IPv6: MLD: clamping QRV from 1 to 2!
[  946.469173] IPv6: MLD: clamping QRV from 1 to 2!
[  952.471804] IPv6: MLD: clamping QRV from 1 to 2!
[  958.474596] IPv6: MLD: clamping QRV from 1 to 2!
[  964.476815] IPv6: MLD: clamping QRV from 1 to 2!
[  970.479732] IPv6: MLD: clamping QRV from 1 to 2!
[  976.481866] IPv6: MLD: clamping QRV from 1 to 2!
[  982.484946] IPv6: MLD: clamping QRV from 1 to 2!
[  988.488172] IPv6: MLD: clamping QRV from 1 to 2!
[  994.490364] IPv6: MLD: clamping QRV from 1 to 2!
[ 1000.493515] IPv6: MLD: clamping QRV from 1 to 2!
[ 1006.495731] IPv6: MLD: clamping QRV from 1 to 2!
[ 1012.497884] IPv6: MLD: clamping QRV from 1 to 2!
[ 1018.501188] IPv6: MLD: clamping QRV from 1 to 2!
[ 1024.504431] IPv6: MLD: clamping QRV from 1 to 2!
[ 1030.507271] IPv6: MLD: clamping QRV from 1 to 2!
[ 1036.509518] IPv6: MLD: clamping QRV from 1 to 2!
[ 1042.512549] IPv6: MLD: clamping QRV from 1 to 2!
[ 1048.516212] IPv6: MLD: clamping QRV from 1 to 2!
[ 1054.518821] IPv6: MLD: clamping QRV from 1 to 2!
[ 1060.521063] IPv6: MLD: clamping QRV from 1 to 2!
[ 1066.523142] IPv6: MLD: clamping QRV from 1 to 2!
[ 1072.526085] IPv6: MLD: clamping QRV from 1 to 2!
[ 1078.529303] IPv6: MLD: clamping QRV from 1 to 2!
[ 1084.532427] IPv6: MLD: clamping QRV from 1 to 2!
[ 1090.535628] IPv6: MLD: clamping QRV from 1 to 2!
[ 1096.537981] IPv6: MLD: clamping QRV from 1 to 2!
[ 1102.540991] IPv6: MLD: clamping QRV from 1 to 2!
[ 1108.542891] IPv6: MLD: clamping QRV from 1 to 2!
[ 1114.546080] IPv6: MLD: clamping QRV from 1 to 2!
[ 1120.549147] IPv6: MLD: clamping QRV from 1 to 2!
[ 1126.555286] IPv6: MLD: clamping QRV from 1 to 2!
[ 1132.557664] IPv6: MLD: clamping QRV from 1 to 2!
[ 1138.560579] IPv6: MLD: clamping QRV from 1 to 2!
[ 1144.563794] IPv6: MLD: clamping QRV from 1 to 2!
[ 1150.567540] IPv6: MLD: clamping QRV from 1 to 2!
[ 1156.571990] IPv6: MLD: clamping QRV from 1 to 2!
[ 1162.575534] IPv6: MLD: clamping QRV from 1 to 2!
[ 1168.578543] IPv6: MLD: clamping QRV from 1 to 2!
[ 1174.581043] IPv6: MLD: clamping QRV from 1 to 2!
[ 1180.584809] IPv6: MLD: clamping QRV from 1 to 2!
[ 1186.588796] IPv6: MLD: clamping QRV from 1 to 2!
[ 1192.591342] IPv6: MLD: clamping QRV from 1 to 2!
[ 1198.594326] IPv6: MLD: clamping QRV from 1 to 2!
[ 1204.597273] IPv6: MLD: clamping QRV from 1 to 2!
[ 1210.599601] IPv6: MLD: clamping QRV from 1 to 2!
[ 1216.602595] IPv6: MLD: clamping QRV from 1 to 2!
[ 1222.605544] IPv6: MLD: clamping QRV from 1 to 2!
[ 1228.607817] IPv6: MLD: clamping QRV from 1 to 2!
[ 1234.613654] IPv6: MLD: clamping QRV from 1 to 2!
[ 1240.616211] IPv6: MLD: clamping QRV from 1 to 2!
[ 1246.618538] IPv6: MLD: clamping QRV from 1 to 2!
[ 1252.622234] IPv6: MLD: clamping QRV from 1 to 2!
[ 1258.624610] IPv6: MLD: clamping QRV from 1 to 2!
[ 1264.627134] IPv6: MLD: clamping QRV from 1 to 2!
[ 1270.629832] IPv6: MLD: clamping QRV from 1 to 2!
[ 1276.633072] IPv6: MLD: clamping QRV from 1 to 2!
[ 1282.636110] IPv6: MLD: clamping QRV from 1 to 2!
[ 1288.638298] IPv6: MLD: clamping QRV from 1 to 2!
[ 1294.641252] IPv6: MLD: clamping QRV from 1 to 2!
[ 1300.643314] IPv6: MLD: clamping QRV from 1 to 2!
[ 1306.645721] IPv6: MLD: clamping QRV from 1 to 2!
[ 1312.648656] IPv6: MLD: clamping QRV from 1 to 2!
[ 1318.652022] IPv6: MLD: clamping QRV from 1 to 2!
[ 1324.654146] IPv6: MLD: clamping QRV from 1 to 2!
[ 1330.657109] IPv6: MLD: clamping QRV from 1 to 2!
[ 1336.659377] IPv6: MLD: clamping QRV from 1 to 2!
[ 1342.661475] IPv6: MLD: clamping QRV from 1 to 2!
[ 1348.664400] IPv6: MLD: clamping QRV from 1 to 2!
[ 1354.666788] IPv6: MLD: clamping QRV from 1 to 2!
[ 1360.668776] IPv6: MLD: clamping QRV from 1 to 2!
[ 1366.671351] IPv6: MLD: clamping QRV from 1 to 2!
[ 1372.673730] IPv6: MLD: clamping QRV from 1 to 2!
[ 1378.676364] IPv6: MLD: clamping QRV from 1 to 2!
[ 1384.678600] IPv6: MLD: clamping QRV from 1 to 2!
[ 1390.681730] IPv6: MLD: clamping QRV from 1 to 2!
[ 1396.683763] IPv6: MLD: clamping QRV from 1 to 2!
[ 1402.687039] IPv6: MLD: clamping QRV from 1 to 2!
[ 1408.690075] IPv6: MLD: clamping QRV from 1 to 2!
[ 1414.692195] IPv6: MLD: clamping QRV from 1 to 2!
[ 1420.694194] IPv6: MLD: clamping QRV from 1 to 2!
[ 1432.698636] IPv6: MLD: clamping QRV from 1 to 2!
[ 1438.701808] IPv6: MLD: clamping QRV from 1 to 2!
[ 1444.704862] IPv6: MLD: clamping QRV from 1 to 2!
[ 1450.709022] IPv6: MLD: clamping QRV from 1 to 2!
[ 1456.711181] IPv6: MLD: clamping QRV from 1 to 2!
[ 1462.714075] IPv6: MLD: clamping QRV from 1 to 2!
[ 1468.716424] IPv6: MLD: clamping QRV from 1 to 2!
[ 1474.719663] IPv6: MLD: clamping QRV from 1 to 2!
[ 1480.721718] IPv6: MLD: clamping QRV from 1 to 2!
[ 1486.723682] IPv6: MLD: clamping QRV from 1 to 2!
[ 1492.726047] IPv6: MLD: clamping QRV from 1 to 2!
[ 1498.728133] IPv6: MLD: clamping QRV from 1 to 2!
[ 1504.730438] IPv6: MLD: clamping QRV from 1 to 2!
[ 1510.733808] IPv6: MLD: clamping QRV from 1 to 2!
[ 1516.736887] IPv6: MLD: clamping QRV from 1 to 2!
[ 1522.739754] IPv6: MLD: clamping QRV from 1 to 2!
[ 1528.742073] IPv6: MLD: clamping QRV from 1 to 2!
[ 1534.746761] IPv6: MLD: clamping QRV from 1 to 2!
[ 1540.749084] IPv6: MLD: clamping QRV from 1 to 2!
[ 1546.751242] IPv6: MLD: clamping QRV from 1 to 2!
[ 1552.753233] IPv6: MLD: clamping QRV from 1 to 2!
[ 1558.755655] IPv6: MLD: clamping QRV from 1 to 2!
[ 1564.758707] IPv6: MLD: clamping QRV from 1 to 2!
[ 1570.761983] IPv6: MLD: clamping QRV from 1 to 2!
[ 1576.764912] IPv6: MLD: clamping QRV from 1 to 2!
[ 1582.767095] IPv6: MLD: clamping QRV from 1 to 2!
[ 1588.769447] IPv6: MLD: clamping QRV from 1 to 2!
[ 1594.773569] IPv6: MLD: clamping QRV from 1 to 2!
[ 1600.776485] IPv6: MLD: clamping QRV from 1 to 2!
[ 1606.779443] IPv6: MLD: clamping QRV from 1 to 2!
[ 1612.782970] IPv6: MLD: clamping QRV from 1 to 2!
[ 1618.786037] IPv6: MLD: clamping QRV from 1 to 2!
[ 1624.789087] IPv6: MLD: clamping QRV from 1 to 2!
[ 1630.791141] IPv6: MLD: clamping QRV from 1 to 2!
[ 1636.793355] IPv6: MLD: clamping QRV from 1 to 2!
[ 1642.795330] IPv6: MLD: clamping QRV from 1 to 2!
[ 1648.797660] IPv6: MLD: clamping QRV from 1 to 2!
[ 1654.799607] IPv6: MLD: clamping QRV from 1 to 2!
[ 1660.801754] IPv6: MLD: clamping QRV from 1 to 2!
[ 1666.804044] IPv6: MLD: clamping QRV from 1 to 2!
[ 1672.806215] IPv6: MLD: clamping QRV from 1 to 2!
[ 1678.810144] IPv6: MLD: clamping QRV from 1 to 2!
[ 1684.813280] IPv6: MLD: clamping QRV from 1 to 2!
[ 1690.816504] IPv6: MLD: clamping QRV from 1 to 2!
[ 1696.818972] IPv6: MLD: clamping QRV from 1 to 2!
[ 1702.821648] IPv6: MLD: clamping QRV from 1 to 2!
[ 1708.824862] IPv6: MLD: clamping QRV from 1 to 2!
[ 1714.827082] IPv6: MLD: clamping QRV from 1 to 2!
[ 1720.829286] IPv6: MLD: clamping QRV from 1 to 2!
[ 1726.831419] IPv6: MLD: clamping QRV from 1 to 2!
[ 1732.833524] IPv6: MLD: clamping QRV from 1 to 2!
[ 1738.836578] IPv6: MLD: clamping QRV from 1 to 2!
[ 1744.839117] IPv6: MLD: clamping QRV from 1 to 2!
[ 1750.841946] IPv6: MLD: clamping QRV from 1 to 2!
[ 1756.844118] IPv6: MLD: clamping QRV from 1 to 2!
[ 1762.847185] IPv6: MLD: clamping QRV from 1 to 2!
[ 1768.849749] IPv6: MLD: clamping QRV from 1 to 2!
[ 1774.852478] IPv6: MLD: clamping QRV from 1 to 2!
[ 1780.854659] IPv6: MLD: clamping QRV from 1 to 2!
[ 1786.856859] IPv6: MLD: clamping QRV from 1 to 2!
[ 1792.859305] IPv6: MLD: clamping QRV from 1 to 2!
[ 1798.862173] IPv6: MLD: clamping QRV from 1 to 2!
[ 1804.864197] IPv6: MLD: clamping QRV from 1 to 2!
[ 1810.867180] IPv6: MLD: clamping QRV from 1 to 2!
[ 1816.870077] IPv6: MLD: clamping QRV from 1 to 2!
[ 1822.872622] IPv6: MLD: clamping QRV from 1 to 2!
[ 1828.875676] IPv6: MLD: clamping QRV from 1 to 2!
[ 1834.878195] IPv6: MLD: clamping QRV from 1 to 2!
[ 1840.881107] IPv6: MLD: clamping QRV from 1 to 2!
[ 1846.883327] IPv6: MLD: clamping QRV from 1 to 2!
[ 1852.886334] IPv6: MLD: clamping QRV from 1 to 2!
[ 1858.890006] IPv6: MLD: clamping QRV from 1 to 2!
[ 1864.892607] IPv6: MLD: clamping QRV from 1 to 2!
[ 1870.895018] IPv6: MLD: clamping QRV from 1 to 2!
[ 1876.897944] IPv6: MLD: clamping QRV from 1 to 2!
[ 1882.900095] IPv6: MLD: clamping QRV from 1 to 2!
[ 1888.903026] IPv6: MLD: clamping QRV from 1 to 2!
[ 1894.905371] IPv6: MLD: clamping QRV from 1 to 2!
[ 1900.907828] IPv6: MLD: clamping QRV from 1 to 2!
[ 1906.910635] IPv6: MLD: clamping QRV from 1 to 2!
[ 1912.912908] IPv6: MLD: clamping QRV from 1 to 2!
[ 1918.915982] IPv6: MLD: clamping QRV from 1 to 2!
[ 1924.918985] IPv6: MLD: clamping QRV from 1 to 2!
[ 1930.922585] IPv6: MLD: clamping QRV from 1 to 2!
[ 1936.926103] IPv6: MLD: clamping QRV from 1 to 2!
[ 1942.928685] IPv6: MLD: clamping QRV from 1 to 2!
[ 1948.931892] IPv6: MLD: clamping QRV from 1 to 2!
[ 1954.934701] IPv6: MLD: clamping QRV from 1 to 2!
[ 1960.936870] IPv6: MLD: clamping QRV from 1 to 2!
[ 1966.939123] IPv6: MLD: clamping QRV from 1 to 2!
[ 1972.942063] IPv6: MLD: clamping QRV from 1 to 2!
[ 1978.944331] IPv6: MLD: clamping QRV from 1 to 2!
[ 1984.947675] IPv6: MLD: clamping QRV from 1 to 2!
[ 1990.951289] IPv6: MLD: clamping QRV from 1 to 2!
[ 1996.954470] IPv6: MLD: clamping QRV from 1 to 2!
[ 2002.959660] IPv6: MLD: clamping QRV from 1 to 2!
[ 2008.962040] IPv6: MLD: clamping QRV from 1 to 2!
[ 2014.964069] IPv6: MLD: clamping QRV from 1 to 2!
[ 2020.966228] IPv6: MLD: clamping QRV from 1 to 2!
[ 2026.968379] IPv6: MLD: clamping QRV from 1 to 2!
[ 2032.971269] IPv6: MLD: clamping QRV from 1 to 2!
[ 2038.973751] IPv6: MLD: clamping QRV from 1 to 2!
[ 2044.977002] IPv6: MLD: clamping QRV from 1 to 2!
[ 2050.984633] IPv6: MLD: clamping QRV from 1 to 2!
[ 2056.986898] IPv6: MLD: clamping QRV from 1 to 2!
[ 2062.990043] IPv6: MLD: clamping QRV from 1 to 2!
[ 2068.993670] IPv6: MLD: clamping QRV from 1 to 2!
[ 2074.996767] IPv6: MLD: clamping QRV from 1 to 2!
[ 2080.999729] IPv6: MLD: clamping QRV from 1 to 2!
[ 2087.002744] IPv6: MLD: clamping QRV from 1 to 2!
[ 2093.005726] IPv6: MLD: clamping QRV from 1 to 2!
[ 2099.007935] IPv6: MLD: clamping QRV from 1 to 2!
[ 2105.009945] IPv6: MLD: clamping QRV from 1 to 2!
[ 2111.012353] IPv6: MLD: clamping QRV from 1 to 2!
[ 2117.014428] IPv6: MLD: clamping QRV from 1 to 2!
[ 2123.016617] IPv6: MLD: clamping QRV from 1 to 2!
[ 2129.018863] IPv6: MLD: clamping QRV from 1 to 2!
[ 2135.023339] IPv6: MLD: clamping QRV from 1 to 2!
[ 2141.026892] IPv6: MLD: clamping QRV from 1 to 2!
[ 2147.029237] IPv6: MLD: clamping QRV from 1 to 2!
[ 2153.033202] IPv6: MLD: clamping QRV from 1 to 2!
[ 2159.035389] IPv6: MLD: clamping QRV from 1 to 2!
[ 2165.037355] IPv6: MLD: clamping QRV from 1 to 2!
[ 2171.039669] IPv6: MLD: clamping QRV from 1 to 2!
[ 2177.042681] IPv6: MLD: clamping QRV from 1 to 2!
[ 2183.045049] IPv6: MLD: clamping QRV from 1 to 2!
[ 2189.047958] IPv6: MLD: clamping QRV from 1 to 2!
[ 2195.050286] IPv6: MLD: clamping QRV from 1 to 2!
[ 2201.052743] IPv6: MLD: clamping QRV from 1 to 2!
[ 2207.057287] IPv6: MLD: clamping QRV from 1 to 2!
[ 2213.060508] IPv6: MLD: clamping QRV from 1 to 2!
[ 2219.062957] IPv6: MLD: clamping QRV from 1 to 2!
[ 2225.065947] IPv6: MLD: clamping QRV from 1 to 2!
[ 2231.068150] IPv6: MLD: clamping QRV from 1 to 2!
[ 2237.070268] IPv6: MLD: clamping QRV from 1 to 2!
[ 2243.072331] IPv6: MLD: clamping QRV from 1 to 2!
[ 2249.075287] IPv6: MLD: clamping QRV from 1 to 2!
[ 2255.077604] IPv6: MLD: clamping QRV from 1 to 2!
[ 2261.079827] IPv6: MLD: clamping QRV from 1 to 2!
[ 2267.081898] IPv6: MLD: clamping QRV from 1 to 2!
[ 2273.084435] IPv6: MLD: clamping QRV from 1 to 2!
[ 2279.087278] IPv6: MLD: clamping QRV from 1 to 2!
[ 2285.090455] IPv6: MLD: clamping QRV from 1 to 2!
[ 2291.093513] IPv6: MLD: clamping QRV from 1 to 2!
[ 2297.095858] IPv6: MLD: clamping QRV from 1 to 2!
[ 2303.099562] IPv6: MLD: clamping QRV from 1 to 2!
[ 2309.102099] IPv6: MLD: clamping QRV from 1 to 2!
[ 2315.105956] IPv6: MLD: clamping QRV from 1 to 2!
[ 2321.108258] IPv6: MLD: clamping QRV from 1 to 2!
[ 2327.110283] IPv6: MLD: clamping QRV from 1 to 2!
[ 2333.112311] IPv6: MLD: clamping QRV from 1 to 2!
[ 2339.114730] IPv6: MLD: clamping QRV from 1 to 2!
[ 2345.118101] IPv6: MLD: clamping QRV from 1 to 2!
[ 2351.122245] IPv6: MLD: clamping QRV from 1 to 2!
[ 2357.131768] IPv6: MLD: clamping QRV from 1 to 2!
[ 2363.134949] IPv6: MLD: clamping QRV from 1 to 2!
[ 2369.137249] IPv6: MLD: clamping QRV from 1 to 2!
[ 2375.139431] IPv6: MLD: clamping QRV from 1 to 2!
[ 2381.141492] IPv6: MLD: clamping QRV from 1 to 2!
[ 2387.143690] IPv6: MLD: clamping QRV from 1 to 2!
[ 2393.145767] IPv6: MLD: clamping QRV from 1 to 2!
[ 2399.147995] IPv6: MLD: clamping QRV from 1 to 2!
[ 2405.151439] IPv6: MLD: clamping QRV from 1 to 2!
[ 2411.154287] IPv6: MLD: clamping QRV from 1 to 2!
[ 2417.156574] IPv6: MLD: clamping QRV from 1 to 2!
[ 2423.160381] IPv6: MLD: clamping QRV from 1 to 2!
[ 2429.162764] IPv6: MLD: clamping QRV from 1 to 2!
[ 2435.164877] IPv6: MLD: clamping QRV from 1 to 2!
[ 2441.167838] IPv6: MLD: clamping QRV from 1 to 2!
[ 2447.170120] IPv6: MLD: clamping QRV from 1 to 2!
[ 2453.172438] IPv6: MLD: clamping QRV from 1 to 2!
[ 2459.176237] IPv6: MLD: clamping QRV from 1 to 2!
[ 2465.178765] IPv6: MLD: clamping QRV from 1 to 2!
[ 2471.181737] IPv6: MLD: clamping QRV from 1 to 2!
[ 2477.183880] IPv6: MLD: clamping QRV from 1 to 2!
[ 2483.186731] IPv6: MLD: clamping QRV from 1 to 2!
[ 2489.189278] IPv6: MLD: clamping QRV from 1 to 2!
[ 2495.193071] IPv6: MLD: clamping QRV from 1 to 2!
[ 2501.199765] IPv6: MLD: clamping QRV from 1 to 2!
[ 2507.202523] IPv6: MLD: clamping QRV from 1 to 2!
[ 2513.205559] IPv6: MLD: clamping QRV from 1 to 2!
[ 2519.207796] IPv6: MLD: clamping QRV from 1 to 2!
[ 2525.210723] IPv6: MLD: clamping QRV from 1 to 2!
[ 2531.213100] IPv6: MLD: clamping QRV from 1 to 2!
[ 2537.215355] IPv6: MLD: clamping QRV from 1 to 2!
[ 2543.218530] IPv6: MLD: clamping QRV from 1 to 2!
[ 2549.222619] IPv6: MLD: clamping QRV from 1 to 2!
[ 2555.225822] IPv6: MLD: clamping QRV from 1 to 2!
[ 2561.229753] IPv6: MLD: clamping QRV from 1 to 2!
[ 2567.232864] IPv6: MLD: clamping QRV from 1 to 2!
[ 2573.235087] IPv6: MLD: clamping QRV from 1 to 2!
[ 2579.237254] IPv6: MLD: clamping QRV from 1 to 2!
[ 2585.239510] IPv6: MLD: clamping QRV from 1 to 2!
[ 2591.243460] IPv6: MLD: clamping QRV from 1 to 2!
[ 2597.246424] IPv6: MLD: clamping QRV from 1 to 2!
[ 2603.249594] IPv6: MLD: clamping QRV from 1 to 2!
[ 2609.251896] IPv6: MLD: clamping QRV from 1 to 2!
[ 2615.254905] IPv6: MLD: clamping QRV from 1 to 2!
[ 2621.258092] IPv6: MLD: clamping QRV from 1 to 2!
[ 2627.274892] IPv6: MLD: clamping QRV from 1 to 2!
[ 2633.278338] IPv6: MLD: clamping QRV from 1 to 2!
[ 2639.281373] IPv6: MLD: clamping QRV from 1 to 2!
[ 2645.283690] IPv6: MLD: clamping QRV from 1 to 2!
[ 2651.286729] IPv6: MLD: clamping QRV from 1 to 2!
[ 2657.289073] IPv6: MLD: clamping QRV from 1 to 2!
[ 2663.292412] IPv6: MLD: clamping QRV from 1 to 2!
[ 2669.295304] IPv6: MLD: clamping QRV from 1 to 2!
[ 2675.297444] IPv6: MLD: clamping QRV from 1 to 2!
[ 2681.299633] IPv6: MLD: clamping QRV from 1 to 2!
[ 2687.302566] IPv6: MLD: clamping QRV from 1 to 2!
[ 2693.304810] IPv6: MLD: clamping QRV from 1 to 2!
[ 2699.307208] IPv6: MLD: clamping QRV from 1 to 2!
[ 2705.311096] IPv6: MLD: clamping QRV from 1 to 2!
[ 2711.313157] IPv6: MLD: clamping QRV from 1 to 2!
[ 2717.315358] IPv6: MLD: clamping QRV from 1 to 2!
[ 2723.318389] IPv6: MLD: clamping QRV from 1 to 2!
[ 2729.320823] IPv6: MLD: clamping QRV from 1 to 2!
[ 2735.323785] IPv6: MLD: clamping QRV from 1 to 2!
[ 2741.325995] IPv6: MLD: clamping QRV from 1 to 2!
[ 2747.328070] IPv6: MLD: clamping QRV from 1 to 2!
[ 2753.330273] IPv6: MLD: clamping QRV from 1 to 2!
[ 2759.333196] IPv6: MLD: clamping QRV from 1 to 2!
[ 2765.335293] IPv6: MLD: clamping QRV from 1 to 2!
[ 2771.337648] IPv6: MLD: clamping QRV from 1 to 2!
[ 2777.339942] IPv6: MLD: clamping QRV from 1 to 2!
[ 2783.343189] IPv6: MLD: clamping QRV from 1 to 2!
[ 2789.346086] IPv6: MLD: clamping QRV from 1 to 2!
[ 2795.348486] IPv6: MLD: clamping QRV from 1 to 2!
[ 2801.351470] IPv6: MLD: clamping QRV from 1 to 2!
[ 2807.354506] IPv6: MLD: clamping QRV from 1 to 2!
[ 2813.358160] IPv6: MLD: clamping QRV from 1 to 2!
[ 2819.361056] IPv6: MLD: clamping QRV from 1 to 2!
[ 2825.371900] IPv6: MLD: clamping QRV from 1 to 2!
[ 2831.374023] IPv6: MLD: clamping QRV from 1 to 2!
[ 2837.376181] IPv6: MLD: clamping QRV from 1 to 2!
[ 2843.379106] IPv6: MLD: clamping QRV from 1 to 2!
[ 2849.381449] IPv6: MLD: clamping QRV from 1 to 2!
[ 2855.383960] IPv6: MLD: clamping QRV from 1 to 2!
[ 2861.386718] IPv6: MLD: clamping QRV from 1 to 2!
[ 2867.389609] IPv6: MLD: clamping QRV from 1 to 2!
[ 2873.393272] IPv6: MLD: clamping QRV from 1 to 2!
[ 2879.396972] IPv6: MLD: clamping QRV from 1 to 2!
[ 2885.405705] IPv6: MLD: clamping QRV from 1 to 2!
[ 2891.408470] IPv6: MLD: clamping QRV from 1 to 2!
[ 2897.410598] IPv6: MLD: clamping QRV from 1 to 2!
[ 2903.414954] IPv6: MLD: clamping QRV from 1 to 2!
[ 2909.417837] IPv6: MLD: clamping QRV from 1 to 2!
[ 2915.419973] IPv6: MLD: clamping QRV from 1 to 2!
[ 2921.423018] IPv6: MLD: clamping QRV from 1 to 2!
[ 2927.425331] IPv6: MLD: clamping QRV from 1 to 2!
[ 2933.427421] IPv6: MLD: clamping QRV from 1 to 2!
[ 2939.430350] IPv6: MLD: clamping QRV from 1 to 2!
[ 2945.432737] IPv6: MLD: clamping QRV from 1 to 2!
[ 2951.434887] IPv6: MLD: clamping QRV from 1 to 2!
[ 2957.437013] IPv6: MLD: clamping QRV from 1 to 2!
[ 2963.439109] IPv6: MLD: clamping QRV from 1 to 2!
[ 2969.442052] IPv6: MLD: clamping QRV from 1 to 2!
[ 2975.444385] IPv6: MLD: clamping QRV from 1 to 2!
[ 2981.446376] IPv6: MLD: clamping QRV from 1 to 2!
[ 2987.448850] IPv6: MLD: clamping QRV from 1 to 2!
[ 2993.452590] IPv6: MLD: clamping QRV from 1 to 2!
[ 2999.455094] IPv6: MLD: clamping QRV from 1 to 2!
[ 3005.458033] IPv6: MLD: clamping QRV from 1 to 2!
[ 3011.460205] IPv6: MLD: clamping QRV from 1 to 2!
[ 3017.462345] IPv6: MLD: clamping QRV from 1 to 2!
[ 3023.464493] IPv6: MLD: clamping QRV from 1 to 2!
[ 3029.466819] IPv6: MLD: clamping QRV from 1 to 2!
[ 3035.469766] IPv6: MLD: clamping QRV from 1 to 2!
[ 3041.474753] IPv6: MLD: clamping QRV from 1 to 2!
[ 3047.478316] IPv6: MLD: clamping QRV from 1 to 2!
[ 3053.481940] IPv6: MLD: clamping QRV from 1 to 2!
[ 3059.484675] IPv6: MLD: clamping QRV from 1 to 2!
[ 3065.487434] IPv6: MLD: clamping QRV from 1 to 2!
[ 3077.491741] IPv6: MLD: clamping QRV from 1 to 2!
[ 3083.494923] IPv6: MLD: clamping QRV from 1 to 2!
[ 3089.496982] IPv6: MLD: clamping QRV from 1 to 2!
[ 3095.498974] IPv6: MLD: clamping QRV from 1 to 2!
[ 3101.510107] IPv6: MLD: clamping QRV from 1 to 2!
[ 3107.512419] IPv6: MLD: clamping QRV from 1 to 2!
[ 3113.514544] IPv6: MLD: clamping QRV from 1 to 2!
[ 3119.517503] IPv6: MLD: clamping QRV from 1 to 2!
[ 3125.519718] IPv6: MLD: clamping QRV from 1 to 2!
[ 3131.522145] IPv6: MLD: clamping QRV from 1 to 2!
[ 3137.525118] IPv6: MLD: clamping QRV from 1 to 2!
[ 3143.528033] IPv6: MLD: clamping QRV from 1 to 2!
[ 3149.531298] IPv6: MLD: clamping QRV from 1 to 2!
[ 3155.533566] IPv6: MLD: clamping QRV from 1 to 2!
[ 3161.536452] IPv6: MLD: clamping QRV from 1 to 2!
[ 3167.538842] IPv6: MLD: clamping QRV from 1 to 2!
[ 3173.541041] IPv6: MLD: clamping QRV from 1 to 2!
[ 3179.543085] IPv6: MLD: clamping QRV from 1 to 2!
[ 3185.546025] IPv6: MLD: clamping QRV from 1 to 2!
[ 3191.548490] IPv6: MLD: clamping QRV from 1 to 2!
[ 3197.551788] IPv6: MLD: clamping QRV from 1 to 2!
[ 3203.554742] IPv6: MLD: clamping QRV from 1 to 2!
[ 3209.556835] IPv6: MLD: clamping QRV from 1 to 2!
[ 3215.558908] IPv6: MLD: clamping QRV from 1 to 2!
[ 3221.561543] IPv6: MLD: clamping QRV from 1 to 2!
[ 3227.563988] IPv6: MLD: clamping QRV from 1 to 2!
[ 3233.566384] IPv6: MLD: clamping QRV from 1 to 2!
[ 3239.568457] IPv6: MLD: clamping QRV from 1 to 2!
[ 3245.571447] IPv6: MLD: clamping QRV from 1 to 2!
[ 3251.573853] IPv6: MLD: clamping QRV from 1 to 2!
[ 3257.576825] IPv6: MLD: clamping QRV from 1 to 2!
[ 3263.579065] IPv6: MLD: clamping QRV from 1 to 2!
[ 3269.581023] IPv6: MLD: clamping QRV from 1 to 2!
[ 3275.584254] IPv6: MLD: clamping QRV from 1 to 2!
[ 3281.586576] IPv6: MLD: clamping QRV from 1 to 2!
[ 3287.589641] IPv6: MLD: clamping QRV from 1 to 2!
[ 3293.592585] IPv6: MLD: clamping QRV from 1 to 2!
[ 3299.595658] IPv6: MLD: clamping QRV from 1 to 2!
[ 3305.598763] IPv6: MLD: clamping QRV from 1 to 2!
[ 3311.601155] IPv6: MLD: clamping QRV from 1 to 2!
[ 3317.603595] IPv6: MLD: clamping QRV from 1 to 2!
[ 3323.606385] IPv6: MLD: clamping QRV from 1 to 2!
[ 3329.608654] IPv6: MLD: clamping QRV from 1 to 2!
[ 3335.610735] IPv6: MLD: clamping QRV from 1 to 2!
[ 3341.613625] IPv6: MLD: clamping QRV from 1 to 2!
[ 3347.616014] IPv6: MLD: clamping QRV from 1 to 2!
[ 3353.619052] IPv6: MLD: clamping QRV from 1 to 2!
[ 3359.621232] IPv6: MLD: clamping QRV from 1 to 2!
[ 3365.624469] IPv6: MLD: clamping QRV from 1 to 2!
[ 3371.626503] IPv6: MLD: clamping QRV from 1 to 2!
[ 3377.629529] IPv6: MLD: clamping QRV from 1 to 2!
[ 3383.631724] IPv6: MLD: clamping QRV from 1 to 2!
[ 3389.633960] IPv6: MLD: clamping QRV from 1 to 2!
[ 3395.636083] IPv6: MLD: clamping QRV from 1 to 2!
[ 3401.638329] IPv6: MLD: clamping QRV from 1 to 2!
[ 3407.641330] IPv6: MLD: clamping QRV from 1 to 2!
[ 3413.644326] IPv6: MLD: clamping QRV from 1 to 2!
[ 3419.646481] IPv6: MLD: clamping QRV from 1 to 2!
[ 3425.648701] IPv6: MLD: clamping QRV from 1 to 2!
[ 3431.651679] IPv6: MLD: clamping QRV from 1 to 2!
[ 3437.654066] IPv6: MLD: clamping QRV from 1 to 2!
[ 3443.656447] IPv6: MLD: clamping QRV from 1 to 2!
[ 3449.660086] IPv6: MLD: clamping QRV from 1 to 2!
[ 3455.662210] IPv6: MLD: clamping QRV from 1 to 2!
[ 3461.664633] IPv6: MLD: clamping QRV from 1 to 2!
[ 3467.666815] IPv6: MLD: clamping QRV from 1 to 2!
[ 3473.668912] IPv6: MLD: clamping QRV from 1 to 2!
[ 3479.671749] IPv6: MLD: clamping QRV from 1 to 2!
[ 3485.674917] IPv6: MLD: clamping QRV from 1 to 2!
[ 3491.677465] IPv6: MLD: clamping QRV from 1 to 2!
[ 3497.680440] IPv6: MLD: clamping QRV from 1 to 2!
[ 3503.682861] IPv6: MLD: clamping QRV from 1 to 2!
[ 3509.686507] IPv6: MLD: clamping QRV from 1 to 2!
[ 3515.688877] IPv6: MLD: clamping QRV from 1 to 2!
[ 3521.690948] IPv6: MLD: clamping QRV from 1 to 2!
[ 3527.693091] IPv6: MLD: clamping QRV from 1 to 2!
[ 3533.696047] IPv6: MLD: clamping QRV from 1 to 2!
[ 3539.698455] IPv6: MLD: clamping QRV from 1 to 2!
[ 3545.701283] IPv6: MLD: clamping QRV from 1 to 2!
[ 3551.703593] IPv6: MLD: clamping QRV from 1 to 2!
[ 3557.705810] IPv6: MLD: clamping QRV from 1 to 2!
[ 3563.708236] IPv6: MLD: clamping QRV from 1 to 2!
[ 3569.711080] IPv6: MLD: clamping QRV from 1 to 2!
[ 3575.713928] IPv6: MLD: clamping QRV from 1 to 2!
[ 3581.716480] IPv6: MLD: clamping QRV from 1 to 2!
[ 3587.719488] IPv6: MLD: clamping QRV from 1 to 2!
[ 3593.721665] IPv6: MLD: clamping QRV from 1 to 2!
[ 3599.723768] IPv6: MLD: clamping QRV from 1 to 2!
[ 3605.726948] IPv6: MLD: clamping QRV from 1 to 2!
[ 3611.729051] IPv6: MLD: clamping QRV from 1 to 2!
[ 3617.731014] IPv6: MLD: clamping QRV from 1 to 2!
[ 3623.733705] IPv6: MLD: clamping QRV from 1 to 2!
[ 3629.736530] IPv6: MLD: clamping QRV from 1 to 2!
[ 3635.738612] IPv6: MLD: clamping QRV from 1 to 2!
[ 3641.740838] IPv6: MLD: clamping QRV from 1 to 2!
[ 3647.743861] IPv6: MLD: clamping QRV from 1 to 2!
[ 3653.746006] IPv6: MLD: clamping QRV from 1 to 2!
[ 3659.748231] IPv6: MLD: clamping QRV from 1 to 2!
[ 3665.752148] IPv6: MLD: clamping QRV from 1 to 2!
[ 3671.754570] IPv6: MLD: clamping QRV from 1 to 2!
[ 3677.757524] IPv6: MLD: clamping QRV from 1 to 2!
[ 3683.760479] IPv6: MLD: clamping QRV from 1 to 2!
[ 3689.762625] IPv6: MLD: clamping QRV from 1 to 2!
[ 3695.765846] IPv6: MLD: clamping QRV from 1 to 2!
[ 3701.768278] IPv6: MLD: clamping QRV from 1 to 2!
[ 3707.771247] IPv6: MLD: clamping QRV from 1 to 2!
[ 3713.773194] IPv6: MLD: clamping QRV from 1 to 2!
[ 3719.776314] IPv6: MLD: clamping QRV from 1 to 2!
[ 3725.778638] IPv6: MLD: clamping QRV from 1 to 2!
[ 3731.781515] IPv6: MLD: clamping QRV from 1 to 2!
[ 3737.784147] IPv6: MLD: clamping QRV from 1 to 2!
[ 3743.787147] IPv6: MLD: clamping QRV from 1 to 2!
[ 3749.789189] IPv6: MLD: clamping QRV from 1 to 2!
[ 3755.791346] IPv6: MLD: clamping QRV from 1 to 2!
[ 3761.793541] IPv6: MLD: clamping QRV from 1 to 2!
[ 3767.795668] IPv6: MLD: clamping QRV from 1 to 2!
[ 3773.797785] IPv6: MLD: clamping QRV from 1 to 2!
[ 3779.799874] IPv6: MLD: clamping QRV from 1 to 2!
[ 3785.803359] IPv6: MLD: clamping QRV from 1 to 2!
[ 3791.806255] IPv6: MLD: clamping QRV from 1 to 2!
[ 3797.809665] IPv6: MLD: clamping QRV from 1 to 2!
[ 3803.812419] IPv6: MLD: clamping QRV from 1 to 2!
[ 3809.814658] IPv6: MLD: clamping QRV from 1 to 2!
[ 3815.817691] IPv6: MLD: clamping QRV from 1 to 2!
[ 3821.819796] IPv6: MLD: clamping QRV from 1 to 2!
[ 3827.821963] IPv6: MLD: clamping QRV from 1 to 2!
[ 3833.824344] IPv6: MLD: clamping QRV from 1 to 2!
[ 3839.828014] IPv6: MLD: clamping QRV from 1 to 2!
[ 3845.830408] IPv6: MLD: clamping QRV from 1 to 2!
[ 3851.832638] IPv6: MLD: clamping QRV from 1 to 2!
[ 3857.835726] IPv6: MLD: clamping QRV from 1 to 2!
[ 3863.837810] IPv6: MLD: clamping QRV from 1 to 2!
[ 3869.839981] IPv6: MLD: clamping QRV from 1 to 2!
[ 3875.842913] IPv6: MLD: clamping QRV from 1 to 2!
[ 3881.846014] IPv6: MLD: clamping QRV from 1 to 2!
[ 3887.848373] IPv6: MLD: clamping QRV from 1 to 2!
[ 3893.850473] IPv6: MLD: clamping QRV from 1 to 2!
[ 3899.852858] IPv6: MLD: clamping QRV from 1 to 2!
[ 3905.855748] IPv6: MLD: clamping QRV from 1 to 2!
[ 3911.858285] IPv6: MLD: clamping QRV from 1 to 2!
[ 3917.861818] IPv6: MLD: clamping QRV from 1 to 2!
[ 3923.864553] IPv6: MLD: clamping QRV from 1 to 2!
[ 3929.867391] IPv6: MLD: clamping QRV from 1 to 2!
[ 3935.869442] IPv6: MLD: clamping QRV from 1 to 2!
[ 3941.871481] IPv6: MLD: clamping QRV from 1 to 2!
[ 3947.874597] IPv6: MLD: clamping QRV from 1 to 2!
[ 3953.876862] IPv6: MLD: clamping QRV from 1 to 2!
[ 3959.880033] IPv6: MLD: clamping QRV from 1 to 2!
[ 3965.882418] IPv6: MLD: clamping QRV from 1 to 2!
[ 3971.885220] IPv6: MLD: clamping QRV from 1 to 2!
[ 3977.887394] IPv6: MLD: clamping QRV from 1 to 2!
[ 3983.889873] IPv6: MLD: clamping QRV from 1 to 2!
[ 3989.892741] IPv6: MLD: clamping QRV from 1 to 2!
[ 3995.895873] IPv6: MLD: clamping QRV from 1 to 2!
[ 4001.898119] IPv6: MLD: clamping QRV from 1 to 2!
[ 4007.900945] IPv6: MLD: clamping QRV from 1 to 2!
[ 4013.904230] IPv6: MLD: clamping QRV from 1 to 2!
[ 4019.906347] IPv6: MLD: clamping QRV from 1 to 2!
[ 4025.909284] IPv6: MLD: clamping QRV from 1 to 2!
[ 4031.911771] IPv6: MLD: clamping QRV from 1 to 2!
[ 4037.914892] IPv6: MLD: clamping QRV from 1 to 2!
[ 4043.918002] IPv6: MLD: clamping QRV from 1 to 2!
[ 4049.920001] IPv6: MLD: clamping QRV from 1 to 2!
[ 4055.922984] IPv6: MLD: clamping QRV from 1 to 2!
[ 4061.926101] IPv6: MLD: clamping QRV from 1 to 2!
[ 4067.928476] IPv6: MLD: clamping QRV from 1 to 2!
[ 4073.932054] IPv6: MLD: clamping QRV from 1 to 2!
[ 4079.935532] IPv6: MLD: clamping QRV from 1 to 2!
[ 4085.938643] IPv6: MLD: clamping QRV from 1 to 2!
[ 4091.941219] IPv6: MLD: clamping QRV from 1 to 2!
[ 4097.944127] IPv6: MLD: clamping QRV from 1 to 2!
[ 4103.946294] IPv6: MLD: clamping QRV from 1 to 2!
[ 4109.948421] IPv6: MLD: clamping QRV from 1 to 2!
[ 4115.950649] IPv6: MLD: clamping QRV from 1 to 2!
[ 4121.952817] IPv6: MLD: clamping QRV from 1 to 2!
[ 4127.955964] IPv6: MLD: clamping QRV from 1 to 2!
[ 4133.958788] IPv6: MLD: clamping QRV from 1 to 2!
[ 4139.962239] IPv6: MLD: clamping QRV from 1 to 2!
[ 4145.965322] IPv6: MLD: clamping QRV from 1 to 2!
[ 4151.968391] IPv6: MLD: clamping QRV from 1 to 2!
[ 4157.970516] IPv6: MLD: clamping QRV from 1 to 2!
[ 4163.973077] IPv6: MLD: clamping QRV from 1 to 2!
[ 4169.976073] IPv6: MLD: clamping QRV from 1 to 2!
[ 4175.978945] IPv6: MLD: clamping QRV from 1 to 2!
[ 4181.981201] IPv6: MLD: clamping QRV from 1 to 2!
[ 4187.984013] IPv6: MLD: clamping QRV from 1 to 2!
[ 4193.986370] IPv6: MLD: clamping QRV from 1 to 2!
[ 4199.988689] IPv6: MLD: clamping QRV from 1 to 2!
[ 4205.991612] IPv6: MLD: clamping QRV from 1 to 2!
[ 4211.993870] IPv6: MLD: clamping QRV from 1 to 2!
[ 4217.996893] IPv6: MLD: clamping QRV from 1 to 2!
[ 4223.999822] IPv6: MLD: clamping QRV from 1 to 2!
[ 4230.003085] IPv6: MLD: clamping QRV from 1 to 2!
[ 4236.005106] IPv6: MLD: clamping QRV from 1 to 2!
[ 4242.008342] IPv6: MLD: clamping QRV from 1 to 2!
[ 4248.011356] IPv6: MLD: clamping QRV from 1 to 2!
[ 4254.013760] IPv6: MLD: clamping QRV from 1 to 2!
[ 4260.016635] IPv6: MLD: clamping QRV from 1 to 2!
[ 4266.020130] IPv6: MLD: clamping QRV from 1 to 2!
[ 4272.023374] IPv6: MLD: clamping QRV from 1 to 2!
[ 4278.027101] IPv6: MLD: clamping QRV from 1 to 2!
[ 4284.029440] IPv6: MLD: clamping QRV from 1 to 2!
[ 4290.031724] IPv6: MLD: clamping QRV from 1 to 2!
[ 4296.034551] IPv6: MLD: clamping QRV from 1 to 2!
[ 4302.037133] IPv6: MLD: clamping QRV from 1 to 2!
[ 4308.040003] IPv6: MLD: clamping QRV from 1 to 2!
[ 4314.042148] IPv6: MLD: clamping QRV from 1 to 2!
[ 4320.044245] IPv6: MLD: clamping QRV from 1 to 2!
[ 4326.046590] IPv6: MLD: clamping QRV from 1 to 2!
[ 4332.049768] IPv6: MLD: clamping QRV from 1 to 2!
[ 4338.052668] IPv6: MLD: clamping QRV from 1 to 2!
[ 4344.054717] IPv6: MLD: clamping QRV from 1 to 2!
[ 4350.057003] IPv6: MLD: clamping QRV from 1 to 2!
[ 4356.060485] IPv6: MLD: clamping QRV from 1 to 2!
[ 4362.064171] IPv6: MLD: clamping QRV from 1 to 2!
[ 4368.066354] IPv6: MLD: clamping QRV from 1 to 2!
[ 4374.069283] IPv6: MLD: clamping QRV from 1 to 2!
[ 4380.071656] IPv6: MLD: clamping QRV from 1 to 2!
[ 4386.073719] IPv6: MLD: clamping QRV from 1 to 2!
[ 4392.075865] IPv6: MLD: clamping QRV from 1 to 2!
[ 4398.078256] IPv6: MLD: clamping QRV from 1 to 2!
[ 4404.081157] IPv6: MLD: clamping QRV from 1 to 2!
[ 4410.083314] IPv6: MLD: clamping QRV from 1 to 2!
[ 4416.085538] IPv6: MLD: clamping QRV from 1 to 2!
[ 4422.088751] IPv6: MLD: clamping QRV from 1 to 2!
[ 4428.091904] IPv6: MLD: clamping QRV from 1 to 2!
[ 4434.094783] IPv6: MLD: clamping QRV from 1 to 2!
[ 4440.097772] IPv6: MLD: clamping QRV from 1 to 2!
[ 4446.100028] IPv6: MLD: clamping QRV from 1 to 2!
[ 4452.102212] IPv6: MLD: clamping QRV from 1 to 2!
[ 4458.104421] IPv6: MLD: clamping QRV from 1 to 2!
[ 4464.106662] IPv6: MLD: clamping QRV from 1 to 2!
[ 4470.109728] IPv6: MLD: clamping QRV from 1 to 2!
[ 4476.111809] IPv6: MLD: clamping QRV from 1 to 2!
[ 4482.113829] IPv6: MLD: clamping QRV from 1 to 2!
[ 4488.116327] IPv6: MLD: clamping QRV from 1 to 2!
[ 4494.119330] IPv6: MLD: clamping QRV from 1 to 2!
[ 4500.122378] IPv6: MLD: clamping QRV from 1 to 2!
[ 4506.124483] IPv6: MLD: clamping QRV from 1 to 2!
[ 4512.126812] IPv6: MLD: clamping QRV from 1 to 2!
[ 4518.130633] IPv6: MLD: clamping QRV from 1 to 2!
[ 4524.132901] IPv6: MLD: clamping QRV from 1 to 2!
[ 4530.134999] IPv6: MLD: clamping QRV from 1 to 2!
[ 4536.137142] IPv6: MLD: clamping QRV from 1 to 2!
[ 4542.139430] IPv6: MLD: clamping QRV from 1 to 2!
[ 4548.142367] IPv6: MLD: clamping QRV from 1 to 2!
[ 4554.144583] IPv6: MLD: clamping QRV from 1 to 2!
[ 4560.146734] IPv6: MLD: clamping QRV from 1 to 2!
[ 4566.148999] IPv6: MLD: clamping QRV from 1 to 2!
[ 4572.152202] IPv6: MLD: clamping QRV from 1 to 2!
[ 4578.155396] IPv6: MLD: clamping QRV from 1 to 2!
[ 4584.158308] IPv6: MLD: clamping QRV from 1 to 2!
[ 4590.160309] IPv6: MLD: clamping QRV from 1 to 2!
[ 4596.163381] IPv6: MLD: clamping QRV from 1 to 2!
[ 4602.165959] IPv6: MLD: clamping QRV from 1 to 2!
[ 4608.169912] IPv6: MLD: clamping QRV from 1 to 2!
[ 4614.173754] IPv6: MLD: clamping QRV from 1 to 2!
[ 4620.176070] IPv6: MLD: clamping QRV from 1 to 2!
[ 4626.179132] IPv6: MLD: clamping QRV from 1 to 2!
[ 4632.181479] IPv6: MLD: clamping QRV from 1 to 2!
[ 4638.185442] IPv6: MLD: clamping QRV from 1 to 2!
[ 4644.187658] IPv6: MLD: clamping QRV from 1 to 2!
[ 4650.189768] IPv6: MLD: clamping QRV from 1 to 2!
[ 4656.191888] IPv6: MLD: clamping QRV from 1 to 2!
[ 4662.194128] IPv6: MLD: clamping QRV from 1 to 2!
[ 4668.197017] IPv6: MLD: clamping QRV from 1 to 2!
[ 4674.199320] IPv6: MLD: clamping QRV from 1 to 2!
[ 4680.201425] IPv6: MLD: clamping QRV from 1 to 2!
[ 4686.203398] IPv6: MLD: clamping QRV from 1 to 2!
[ 4692.205695] IPv6: MLD: clamping QRV from 1 to 2!
[ 4704.211914] IPv6: MLD: clamping QRV from 1 to 2!
[ 4710.214106] IPv6: MLD: clamping QRV from 1 to 2!
[ 4716.216292] IPv6: MLD: clamping QRV from 1 to 2!
[ 4722.218626] IPv6: MLD: clamping QRV from 1 to 2!
[ 4728.221544] IPv6: MLD: clamping QRV from 1 to 2!
[ 4734.224758] IPv6: MLD: clamping QRV from 1 to 2!
[ 4740.226703] IPv6: MLD: clamping QRV from 1 to 2!
[ 4746.229261] IPv6: MLD: clamping QRV from 1 to 2!
[ 4752.232107] IPv6: MLD: clamping QRV from 1 to 2!
[ 4758.234263] IPv6: MLD: clamping QRV from 1 to 2!
[ 4764.236509] IPv6: MLD: clamping QRV from 1 to 2!
[ 4770.239497] IPv6: MLD: clamping QRV from 1 to 2!
[ 4776.241912] IPv6: MLD: clamping QRV from 1 to 2!
[ 4782.244926] IPv6: MLD: clamping QRV from 1 to 2!
[ 4788.247983] IPv6: MLD: clamping QRV from 1 to 2!
[ 4794.250440] IPv6: MLD: clamping QRV from 1 to 2!
[ 4800.253181] IPv6: MLD: clamping QRV from 1 to 2!
[ 4806.255347] IPv6: MLD: clamping QRV from 1 to 2!
[ 4812.258434] IPv6: MLD: clamping QRV from 1 to 2!
[ 4818.260691] IPv6: MLD: clamping QRV from 1 to 2!
[ 4824.263657] IPv6: MLD: clamping QRV from 1 to 2!
[ 4830.265893] IPv6: MLD: clamping QRV from 1 to 2!
[ 4836.268094] IPv6: MLD: clamping QRV from 1 to 2!
[ 4842.271254] IPv6: MLD: clamping QRV from 1 to 2!
[ 4848.273299] IPv6: MLD: clamping QRV from 1 to 2!
[ 4854.275406] IPv6: MLD: clamping QRV from 1 to 2!
[ 4860.277549] IPv6: MLD: clamping QRV from 1 to 2!
[ 4866.280728] IPv6: MLD: clamping QRV from 1 to 2!
[ 4872.283000] IPv6: MLD: clamping QRV from 1 to 2!
[ 4878.285959] IPv6: MLD: clamping QRV from 1 to 2!
[ 4884.288417] IPv6: MLD: clamping QRV from 1 to 2!
[ 4890.292085] IPv6: MLD: clamping QRV from 1 to 2!
[ 4896.295208] IPv6: MLD: clamping QRV from 1 to 2!
[ 4902.297594] IPv6: MLD: clamping QRV from 1 to 2!
[ 4908.299672] IPv6: MLD: clamping QRV from 1 to 2!
[ 4914.301808] IPv6: MLD: clamping QRV from 1 to 2!
[ 4920.303768] IPv6: MLD: clamping QRV from 1 to 2!
[ 4926.306099] IPv6: MLD: clamping QRV from 1 to 2!
[ 4932.309625] IPv6: MLD: clamping QRV from 1 to 2!
[ 4938.312374] IPv6: MLD: clamping QRV from 1 to 2!
[ 4944.314481] IPv6: MLD: clamping QRV from 1 to 2!
[ 4950.317465] IPv6: MLD: clamping QRV from 1 to 2!
[ 4956.319791] IPv6: MLD: clamping QRV from 1 to 2!
[ 4962.321719] IPv6: MLD: clamping QRV from 1 to 2!
[ 4968.324307] IPv6: MLD: clamping QRV from 1 to 2!
[ 4974.327152] IPv6: MLD: clamping QRV from 1 to 2!
[ 4980.330149] IPv6: MLD: clamping QRV from 1 to 2!
[ 4986.333192] IPv6: MLD: clamping QRV from 1 to 2!
[ 4992.335720] IPv6: MLD: clamping QRV from 1 to 2!
[ 4998.338744] IPv6: MLD: clamping QRV from 1 to 2!
[ 5004.341648] IPv6: MLD: clamping QRV from 1 to 2!
[ 5010.344036] IPv6: MLD: clamping QRV from 1 to 2!
[ 5016.346176] IPv6: MLD: clamping QRV from 1 to 2!
[ 5022.348067] IPv6: MLD: clamping QRV from 1 to 2!
[ 5028.350699] IPv6: MLD: clamping QRV from 1 to 2!
[ 5034.353368] IPv6: MLD: clamping QRV from 1 to 2!
[ 5040.355673] IPv6: MLD: clamping QRV from 1 to 2!
[ 5046.357879] IPv6: MLD: clamping QRV from 1 to 2!
[ 5052.359955] IPv6: MLD: clamping QRV from 1 to 2!
[ 5058.361992] IPv6: MLD: clamping QRV from 1 to 2!
[ 5064.364267] IPv6: MLD: clamping QRV from 1 to 2!
[ 5070.366345] IPv6: MLD: clamping QRV from 1 to 2!
[ 5076.369380] IPv6: MLD: clamping QRV from 1 to 2!
[ 5082.372559] IPv6: MLD: clamping QRV from 1 to 2!
[ 5088.374568] IPv6: MLD: clamping QRV from 1 to 2!
[ 5094.377731] IPv6: MLD: clamping QRV from 1 to 2!
[ 5100.380106] IPv6: MLD: clamping QRV from 1 to 2!
[ 5106.382226] IPv6: MLD: clamping QRV from 1 to 2!
[ 5112.384705] IPv6: MLD: clamping QRV from 1 to 2!
[ 5118.387640] IPv6: MLD: clamping QRV from 1 to 2!
[ 5124.390812] IPv6: MLD: clamping QRV from 1 to 2!
[ 5130.393731] IPv6: MLD: clamping QRV from 1 to 2!
[ 5136.397027] IPv6: MLD: clamping QRV from 1 to 2!
[ 5148.403222] IPv6: MLD: clamping QRV from 1 to 2!
[ 5154.406233] IPv6: MLD: clamping QRV from 1 to 2!
[ 5160.408256] IPv6: MLD: clamping QRV from 1 to 2!
[ 5166.410782] IPv6: MLD: clamping QRV from 1 to 2!
[ 5172.414509] IPv6: MLD: clamping QRV from 1 to 2!
[ 5178.416932] IPv6: MLD: clamping QRV from 1 to 2!
[ 5184.419911] IPv6: MLD: clamping QRV from 1 to 2!
[ 5190.422388] IPv6: MLD: clamping QRV from 1 to 2!
[ 5196.425276] IPv6: MLD: clamping QRV from 1 to 2!
[ 5202.427329] IPv6: MLD: clamping QRV from 1 to 2!
[ 5208.429378] IPv6: MLD: clamping QRV from 1 to 2!
[ 5214.432584] IPv6: MLD: clamping QRV from 1 to 2!
[ 5220.434925] IPv6: MLD: clamping QRV from 1 to 2!
[ 5226.437853] IPv6: MLD: clamping QRV from 1 to 2!
[ 5232.441209] IPv6: MLD: clamping QRV from 1 to 2!
[ 5238.445076] IPv6: MLD: clamping QRV from 1 to 2!
[ 5244.448162] IPv6: MLD: clamping QRV from 1 to 2!
[ 5250.450596] IPv6: MLD: clamping QRV from 1 to 2!
[ 5256.452668] IPv6: MLD: clamping QRV from 1 to 2!
[ 5262.454860] IPv6: MLD: clamping QRV from 1 to 2!
[ 5268.457844] IPv6: MLD: clamping QRV from 1 to 2!
[ 5274.460283] IPv6: MLD: clamping QRV from 1 to 2!
[ 5280.463234] IPv6: MLD: clamping QRV from 1 to 2!
[ 5286.465280] IPv6: MLD: clamping QRV from 1 to 2!
[ 5292.467522] IPv6: MLD: clamping QRV from 1 to 2!
[ 5298.469655] IPv6: MLD: clamping QRV from 1 to 2!
[ 5304.471871] IPv6: MLD: clamping QRV from 1 to 2!
[ 5310.475027] IPv6: MLD: clamping QRV from 1 to 2!
[ 5316.477983] IPv6: MLD: clamping QRV from 1 to 2!
[ 5322.480099] IPv6: MLD: clamping QRV from 1 to 2!
[ 5328.482330] IPv6: MLD: clamping QRV from 1 to 2!
[ 5334.484457] IPv6: MLD: clamping QRV from 1 to 2!
[ 5340.486537] IPv6: MLD: clamping QRV from 1 to 2!
[ 5346.488718] IPv6: MLD: clamping QRV from 1 to 2!
[ 5352.490771] IPv6: MLD: clamping QRV from 1 to 2!
[ 5358.492978] IPv6: MLD: clamping QRV from 1 to 2!
[ 5364.495190] IPv6: MLD: clamping QRV from 1 to 2!
[ 5370.498039] IPv6: MLD: clamping QRV from 1 to 2!
[ 5376.501247] IPv6: MLD: clamping QRV from 1 to 2!
[ 5382.503509] IPv6: MLD: clamping QRV from 1 to 2!
[ 5388.505454] IPv6: MLD: clamping QRV from 1 to 2!
[ 5394.507784] IPv6: MLD: clamping QRV from 1 to 2!
[ 5400.510128] IPv6: MLD: clamping QRV from 1 to 2!
[ 5406.513068] IPv6: MLD: clamping QRV from 1 to 2!
[ 5412.515257] IPv6: MLD: clamping QRV from 1 to 2!
[ 5418.517316] IPv6: MLD: clamping QRV from 1 to 2!
[ 5424.520294] IPv6: MLD: clamping QRV from 1 to 2!
[ 5430.522454] IPv6: MLD: clamping QRV from 1 to 2!
[ 5436.525923] IPv6: MLD: clamping QRV from 1 to 2!
[ 5442.529088] IPv6: MLD: clamping QRV from 1 to 2!
[ 5448.532113] IPv6: MLD: clamping QRV from 1 to 2!
[ 5454.534118] IPv6: MLD: clamping QRV from 1 to 2!
[ 5460.536428] IPv6: MLD: clamping QRV from 1 to 2!
[ 5466.539600] IPv6: MLD: clamping QRV from 1 to 2!
[ 5472.542661] IPv6: MLD: clamping QRV from 1 to 2!
[ 5478.544978] IPv6: MLD: clamping QRV from 1 to 2!
[ 5484.547902] IPv6: MLD: clamping QRV from 1 to 2!
[ 5490.550822] IPv6: MLD: clamping QRV from 1 to 2!
[ 5496.553357] IPv6: MLD: clamping QRV from 1 to 2!
[ 5502.556376] IPv6: MLD: clamping QRV from 1 to 2!
[ 5508.559234] IPv6: MLD: clamping QRV from 1 to 2!
[ 5514.561448] IPv6: MLD: clamping QRV from 1 to 2!
[ 5520.563825] IPv6: MLD: clamping QRV from 1 to 2!
[ 5526.566798] IPv6: MLD: clamping QRV from 1 to 2!
[ 5532.569000] IPv6: MLD: clamping QRV from 1 to 2!
[ 5538.571088] IPv6: MLD: clamping QRV from 1 to 2!
[ 5544.573072] IPv6: MLD: clamping QRV from 1 to 2!
[ 5550.575368] IPv6: MLD: clamping QRV from 1 to 2!
[ 5556.577523] IPv6: MLD: clamping QRV from 1 to 2!
[ 5562.580712] IPv6: MLD: clamping QRV from 1 to 2!
[ 5568.582777] IPv6: MLD: clamping QRV from 1 to 2!
[ 5574.586005] IPv6: MLD: clamping QRV from 1 to 2!
[ 5580.589127] IPv6: MLD: clamping QRV from 1 to 2!
[ 5586.592159] IPv6: MLD: clamping QRV from 1 to 2!
[ 5592.594476] IPv6: MLD: clamping QRV from 1 to 2!
[ 5598.597401] IPv6: MLD: clamping QRV from 1 to 2!
[ 5604.600383] IPv6: MLD: clamping QRV from 1 to 2!
[ 5610.602740] IPv6: MLD: clamping QRV from 1 to 2!
[ 5616.605706] IPv6: MLD: clamping QRV from 1 to 2!
[ 5622.608005] IPv6: MLD: clamping QRV from 1 to 2!
[ 5628.610250] IPv6: MLD: clamping QRV from 1 to 2!
[ 5634.612329] IPv6: MLD: clamping QRV from 1 to 2!
[ 5640.614457] IPv6: MLD: clamping QRV from 1 to 2!
[ 5646.616589] IPv6: MLD: clamping QRV from 1 to 2!
[ 5652.618782] IPv6: MLD: clamping QRV from 1 to 2!
[ 5658.620855] IPv6: MLD: clamping QRV from 1 to 2!
[ 5664.622893] IPv6: MLD: clamping QRV from 1 to 2!
[ 5670.626206] IPv6: MLD: clamping QRV from 1 to 2!
[ 5676.628217] IPv6: MLD: clamping QRV from 1 to 2!
[ 5682.630387] IPv6: MLD: clamping QRV from 1 to 2!
[ 5688.632600] IPv6: MLD: clamping QRV from 1 to 2!
[ 5694.634927] IPv6: MLD: clamping QRV from 1 to 2!
[ 5700.638758] IPv6: MLD: clamping QRV from 1 to 2!
[ 5706.641229] IPv6: MLD: clamping QRV from 1 to 2!
[ 5712.644910] IPv6: MLD: clamping QRV from 1 to 2!
[ 5718.647308] IPv6: MLD: clamping QRV from 1 to 2!
[ 5724.650387] IPv6: MLD: clamping QRV from 1 to 2!
[ 5730.652654] IPv6: MLD: clamping QRV from 1 to 2!
[ 5736.655613] IPv6: MLD: clamping QRV from 1 to 2!
[ 5742.658060] IPv6: MLD: clamping QRV from 1 to 2!
[ 5748.660890] IPv6: MLD: clamping QRV from 1 to 2!
[ 5754.663026] IPv6: MLD: clamping QRV from 1 to 2!
[ 5760.665168] IPv6: MLD: clamping QRV from 1 to 2!
[ 5766.667399] IPv6: MLD: clamping QRV from 1 to 2!
[ 5772.669489] IPv6: MLD: clamping QRV from 1 to 2!
[ 5778.671574] IPv6: MLD: clamping QRV from 1 to 2!
[ 5784.673704] IPv6: MLD: clamping QRV from 1 to 2!
[ 5790.676690] IPv6: MLD: clamping QRV from 1 to 2!
[ 5796.679874] IPv6: MLD: clamping QRV from 1 to 2!
[ 5802.682330] IPv6: MLD: clamping QRV from 1 to 2!
[ 5808.685369] IPv6: MLD: clamping QRV from 1 to 2!
[ 5814.687275] IPv6: MLD: clamping QRV from 1 to 2!
[ 5820.689593] IPv6: MLD: clamping QRV from 1 to 2!
[ 5826.691584] IPv6: MLD: clamping QRV from 1 to 2!
[ 5832.693859] IPv6: MLD: clamping QRV from 1 to 2!
[ 5838.696103] IPv6: MLD: clamping QRV from 1 to 2!
[ 5844.699131] IPv6: MLD: clamping QRV from 1 to 2!
[ 5850.701247] IPv6: MLD: clamping QRV from 1 to 2!
[ 5856.703430] IPv6: MLD: clamping QRV from 1 to 2!
[ 5862.706340] IPv6: MLD: clamping QRV from 1 to 2!
[ 5868.709461] IPv6: MLD: clamping QRV from 1 to 2!
[ 5874.712084] IPv6: MLD: clamping QRV from 1 to 2!
[ 5880.715024] IPv6: MLD: clamping QRV from 1 to 2!
[ 5886.717076] IPv6: MLD: clamping QRV from 1 to 2!
[ 5892.719182] IPv6: MLD: clamping QRV from 1 to 2!
[ 5898.721348] IPv6: MLD: clamping QRV from 1 to 2!
[ 5904.724758] IPv6: MLD: clamping QRV from 1 to 2!
[ 5910.728609] IPv6: MLD: clamping QRV from 1 to 2!
[ 5916.730823] IPv6: MLD: clamping QRV from 1 to 2!
[ 5922.733954] IPv6: MLD: clamping QRV from 1 to 2!
[ 5928.736235] IPv6: MLD: clamping QRV from 1 to 2!
[ 5934.740110] IPv6: MLD: clamping QRV from 1 to 2!
[ 5940.742172] IPv6: MLD: clamping QRV from 1 to 2!
[ 5946.744293] IPv6: MLD: clamping QRV from 1 to 2!
[ 5952.746784] IPv6: MLD: clamping QRV from 1 to 2!
[ 5958.749738] IPv6: MLD: clamping QRV from 1 to 2!
[ 5964.752669] IPv6: MLD: clamping QRV from 1 to 2!
[ 5970.755862] IPv6: MLD: clamping QRV from 1 to 2!
[ 5976.758123] IPv6: MLD: clamping QRV from 1 to 2!
[ 5982.760407] IPv6: MLD: clamping QRV from 1 to 2!
[ 5988.763464] IPv6: MLD: clamping QRV from 1 to 2!
[ 5994.765559] IPv6: MLD: clamping QRV from 1 to 2!
[ 6000.767614] IPv6: MLD: clamping QRV from 1 to 2!
[ 6006.769841] IPv6: MLD: clamping QRV from 1 to 2!
[ 6012.772006] IPv6: MLD: clamping QRV from 1 to 2!
[ 6018.774311] IPv6: MLD: clamping QRV from 1 to 2!
[ 6024.777526] IPv6: MLD: clamping QRV from 1 to 2!
[ 6030.780275] IPv6: MLD: clamping QRV from 1 to 2!
[ 6036.783351] IPv6: MLD: clamping QRV from 1 to 2!
[ 6042.785701] IPv6: MLD: clamping QRV from 1 to 2!
[ 6048.788775] IPv6: MLD: clamping QRV from 1 to 2!
[ 6054.790964] IPv6: MLD: clamping QRV from 1 to 2!
[ 6060.792973] IPv6: MLD: clamping QRV from 1 to 2!
[ 6066.795467] IPv6: MLD: clamping QRV from 1 to 2!
[ 6072.798419] IPv6: MLD: clamping QRV from 1 to 2!
[ 6078.801296] IPv6: MLD: clamping QRV from 1 to 2!
[ 6084.803761] IPv6: MLD: clamping QRV from 1 to 2!
[ 6090.806670] IPv6: MLD: clamping QRV from 1 to 2!
[ 6096.808911] IPv6: MLD: clamping QRV from 1 to 2!
[ 6102.811271] IPv6: MLD: clamping QRV from 1 to 2!
[ 6108.814435] IPv6: MLD: clamping QRV from 1 to 2!
[ 6114.817341] IPv6: MLD: clamping QRV from 1 to 2!
[ 6120.819558] IPv6: MLD: clamping QRV from 1 to 2!
[ 6126.822673] IPv6: MLD: clamping QRV from 1 to 2!
[ 6132.824714] IPv6: MLD: clamping QRV from 1 to 2!
[ 6138.826886] IPv6: MLD: clamping QRV from 1 to 2!
[ 6144.828812] IPv6: MLD: clamping QRV from 1 to 2!
[ 6150.831369] IPv6: MLD: clamping QRV from 1 to 2!
[ 6156.834272] IPv6: MLD: clamping QRV from 1 to 2!
[ 6162.836472] IPv6: MLD: clamping QRV from 1 to 2!
[ 6168.838681] IPv6: MLD: clamping QRV from 1 to 2!
[ 6174.841740] IPv6: MLD: clamping QRV from 1 to 2!
[ 6180.844930] IPv6: MLD: clamping QRV from 1 to 2!
[ 6186.848772] IPv6: MLD: clamping QRV from 1 to 2!
[ 6192.851926] IPv6: MLD: clamping QRV from 1 to 2!
[ 6198.854370] IPv6: MLD: clamping QRV from 1 to 2!
[ 6204.857693] IPv6: MLD: clamping QRV from 1 to 2!
[ 6210.860804] IPv6: MLD: clamping QRV from 1 to 2!
[ 6216.863633] IPv6: MLD: clamping QRV from 1 to 2!
[ 6222.865780] IPv6: MLD: clamping QRV from 1 to 2!
[ 6228.868175] IPv6: MLD: clamping QRV from 1 to 2!
[ 6234.871324] IPv6: MLD: clamping QRV from 1 to 2!
[ 6240.874177] IPv6: MLD: clamping QRV from 1 to 2!
[ 6246.876387] IPv6: MLD: clamping QRV from 1 to 2!
[ 6252.878503] IPv6: MLD: clamping QRV from 1 to 2!
[ 6258.880771] IPv6: MLD: clamping QRV from 1 to 2!
[ 6264.883976] IPv6: MLD: clamping QRV from 1 to 2!
[ 6270.887986] IPv6: MLD: clamping QRV from 1 to 2!
[ 6276.891844] IPv6: MLD: clamping QRV from 1 to 2!
[ 6282.895152] IPv6: MLD: clamping QRV from 1 to 2!
[ 6288.897350] IPv6: MLD: clamping QRV from 1 to 2!
[ 6294.900388] IPv6: MLD: clamping QRV from 1 to 2!
[ 6300.902637] IPv6: MLD: clamping QRV from 1 to 2!
[ 6306.904701] IPv6: MLD: clamping QRV from 1 to 2!
[ 6312.906857] IPv6: MLD: clamping QRV from 1 to 2!
[ 6318.909100] IPv6: MLD: clamping QRV from 1 to 2!
[ 6324.913186] IPv6: MLD: clamping QRV from 1 to 2!
[ 6330.915468] IPv6: MLD: clamping QRV from 1 to 2!
[ 6336.918377] IPv6: MLD: clamping QRV from 1 to 2!
[ 6342.920736] IPv6: MLD: clamping QRV from 1 to 2!
[ 6348.924585] IPv6: MLD: clamping QRV from 1 to 2!
[ 6354.926982] IPv6: MLD: clamping QRV from 1 to 2!
[ 6360.929947] IPv6: MLD: clamping QRV from 1 to 2!
[ 6366.933364] IPv6: MLD: clamping QRV from 1 to 2!
[ 6372.936237] IPv6: MLD: clamping QRV from 1 to 2!
[ 6378.938524] IPv6: MLD: clamping QRV from 1 to 2!
[ 6384.941710] IPv6: MLD: clamping QRV from 1 to 2!
[ 6390.944716] IPv6: MLD: clamping QRV from 1 to 2!
[ 6396.946851] IPv6: MLD: clamping QRV from 1 to 2!
[ 6402.948891] IPv6: MLD: clamping QRV from 1 to 2!
[ 6408.951134] IPv6: MLD: clamping QRV from 1 to 2!
[ 6414.954272] IPv6: MLD: clamping QRV from 1 to 2!
[ 6420.956325] IPv6: MLD: clamping QRV from 1 to 2!
[ 6426.959268] IPv6: MLD: clamping QRV from 1 to 2!
[ 6432.961591] IPv6: MLD: clamping QRV from 1 to 2!
[ 6438.963830] IPv6: MLD: clamping QRV from 1 to 2!
[ 6444.965962] IPv6: MLD: clamping QRV from 1 to 2!
[ 6450.968020] IPv6: MLD: clamping QRV from 1 to 2!
[ 6456.970416] IPv6: MLD: clamping QRV from 1 to 2!
[ 6462.973278] IPv6: MLD: clamping QRV from 1 to 2!
[ 6468.975538] IPv6: MLD: clamping QRV from 1 to 2!
[ 6474.978792] IPv6: MLD: clamping QRV from 1 to 2!
[ 6480.982464] IPv6: MLD: clamping QRV from 1 to 2!
[ 6486.984828] IPv6: MLD: clamping QRV from 1 to 2!
[ 6492.986783] IPv6: MLD: clamping QRV from 1 to 2!
[ 6498.989199] IPv6: MLD: clamping QRV from 1 to 2!
[ 6504.992070] IPv6: MLD: clamping QRV from 1 to 2!
[ 6510.994542] IPv6: MLD: clamping QRV from 1 to 2!
[ 6516.997701] IPv6: MLD: clamping QRV from 1 to 2!
[ 6523.000640] IPv6: MLD: clamping QRV from 1 to 2!
[ 6529.002785] IPv6: MLD: clamping QRV from 1 to 2!
[ 6535.005254] IPv6: MLD: clamping QRV from 1 to 2!
[ 6541.008102] IPv6: MLD: clamping QRV from 1 to 2!
[ 6547.010176] IPv6: MLD: clamping QRV from 1 to 2!
[ 6553.012397] IPv6: MLD: clamping QRV from 1 to 2!
[ 6559.014442] IPv6: MLD: clamping QRV from 1 to 2!
[ 6565.017425] IPv6: MLD: clamping QRV from 1 to 2!
[ 6571.019862] IPv6: MLD: clamping QRV from 1 to 2!
[ 6577.023046] IPv6: MLD: clamping QRV from 1 to 2!
[ 6583.026011] IPv6: MLD: clamping QRV from 1 to 2!
[ 6589.028273] IPv6: MLD: clamping QRV from 1 to 2!
[ 6595.031280] IPv6: MLD: clamping QRV from 1 to 2!
[ 6601.033504] IPv6: MLD: clamping QRV from 1 to 2!
[ 6607.035627] IPv6: MLD: clamping QRV from 1 to 2!
[ 6613.037745] IPv6: MLD: clamping QRV from 1 to 2!
[ 6619.039860] IPv6: MLD: clamping QRV from 1 to 2!
[ 6625.042187] IPv6: MLD: clamping QRV from 1 to 2!
[ 6626.316086] brcm-sf2 80080000.ethernet-switch lan1: Link is Down
[ 6626.322316] br-lan: port 1(lan1) entered disabled state
[ 6628.396219] brcm-sf2 80080000.ethernet-switch lan1: Link is Up - 100Mbps/Full - flow control off
[ 6628.405284] br-lan: port 1(lan1) entered blocking state
[ 6630.724754] br-lan: port 1(lan1) entered learning state
[ 6630.730209] br-lan: port 1(lan1) entered forwarding state
[ 6631.045140] IPv6: MLD: clamping QRV from 1 to 2!
[ 6637.047262] IPv6: MLD: clamping QRV from 1 to 2!
[ 6643.049620] IPv6: MLD: clamping QRV from 1 to 2!
[ 6649.052613] IPv6: MLD: clamping QRV from 1 to 2!
[ 6655.055574] IPv6: MLD: clamping QRV from 1 to 2!
[ 6661.057977] IPv6: MLD: clamping QRV from 1 to 2!
[ 6667.060796] IPv6: MLD: clamping QRV from 1 to 2!
[ 6672.076889] brcm-sf2 80080000.ethernet-switch lan1: Link is Down
[ 6672.083079] br-lan: port 1(lan1) entered disabled state
[ 6673.063911] IPv6: MLD: clamping QRV from 1 to 2!
[ 6676.237048] brcm-sf2 80080000.ethernet-switch lan1: Link is Up - 100Mbps/Full - flow control rx/tx
[ 6676.246251] br-lan: port 1(lan1) entered blocking state
[ 6678.772007] br-lan: port 1(lan1) entered learning state
[ 6678.777459] br-lan: port 1(lan1) entered forwarding state
[ 6679.066249] IPv6: MLD: clamping QRV from 1 to 2!
[ 6685.068520] IPv6: MLD: clamping QRV from 1 to 2!
[ 6691.072295] IPv6: MLD: clamping QRV from 1 to 2!
[ 6697.075461] IPv6: MLD: clamping QRV from 1 to 2!
[ 6703.077839] IPv6: MLD: clamping QRV from 1 to 2!
[ 6709.081740] IPv6: MLD: clamping QRV from 1 to 2!
[ 6715.084314] IPv6: MLD: clamping QRV from 1 to 2!
[ 6721.087279] IPv6: MLD: clamping QRV from 1 to 2!
[ 6727.090330] IPv6: MLD: clamping QRV from 1 to 2!
[ 6733.093488] IPv6: MLD: clamping QRV from 1 to 2!
[ 6739.095576] IPv6: MLD: clamping QRV from 1 to 2!
[ 6745.097947] IPv6: MLD: clamping QRV from 1 to 2!
[ 6751.100816] IPv6: MLD: clamping QRV from 1 to 2!
[ 6757.103826] IPv6: MLD: clamping QRV from 1 to 2!
[ 6763.106372] IPv6: MLD: clamping QRV from 1 to 2!
[ 6769.109315] IPv6: MLD: clamping QRV from 1 to 2!
[ 6775.112341] IPv6: MLD: clamping QRV from 1 to 2!
[ 6781.114597] IPv6: MLD: clamping QRV from 1 to 2!
[ 6787.116812] IPv6: MLD: clamping QRV from 1 to 2!
[ 6793.120584] IPv6: MLD: clamping QRV from 1 to 2!
[ 6799.123026] IPv6: MLD: clamping QRV from 1 to 2!
[ 6805.125185] IPv6: MLD: clamping QRV from 1 to 2!
[ 6817.129617] IPv6: MLD: clamping QRV from 1 to 2!
[ 6823.132764] IPv6: MLD: clamping QRV from 1 to 2!
[ 6829.136451] IPv6: MLD: clamping QRV from 1 to 2!
[ 6835.138804] IPv6: MLD: clamping QRV from 1 to 2!
[ 6841.140918] IPv6: MLD: clamping QRV from 1 to 2!
[ 6847.143052] IPv6: MLD: clamping QRV from 1 to 2!
[ 6853.145006] IPv6: MLD: clamping QRV from 1 to 2!
[ 6859.148106] IPv6: MLD: clamping QRV from 1 to 2!
[ 6865.151277] IPv6: MLD: clamping QRV from 1 to 2!
[ 6871.153631] IPv6: MLD: clamping QRV from 1 to 2!
[ 6877.157528] IPv6: MLD: clamping QRV from 1 to 2!
[ 6883.159830] IPv6: MLD: clamping QRV from 1 to 2!
[ 6889.162340] IPv6: MLD: clamping QRV from 1 to 2!
[ 6895.165188] IPv6: MLD: clamping QRV from 1 to 2!
[ 6901.167291] IPv6: MLD: clamping QRV from 1 to 2!
[ 6907.169400] IPv6: MLD: clamping QRV from 1 to 2!
[ 6913.171575] IPv6: MLD: clamping QRV from 1 to 2!
[ 6919.173710] IPv6: MLD: clamping QRV from 1 to 2!
[ 6925.175882] IPv6: MLD: clamping QRV from 1 to 2!
[ 6931.178038] IPv6: MLD: clamping QRV from 1 to 2!
[ 6937.179940] IPv6: MLD: clamping QRV from 1 to 2!
[ 6943.182265] IPv6: MLD: clamping QRV from 1 to 2!
[ 6949.184399] IPv6: MLD: clamping QRV from 1 to 2!
[ 6955.186506] IPv6: MLD: clamping QRV from 1 to 2!
[ 6961.189557] IPv6: MLD: clamping QRV from 1 to 2!
[ 6967.191999] IPv6: MLD: clamping QRV from 1 to 2!
[ 6973.194916] IPv6: MLD: clamping QRV from 1 to 2!
[ 6979.197165] IPv6: MLD: clamping QRV from 1 to 2!
[ 6985.200165] IPv6: MLD: clamping QRV from 1 to 2!
[ 6991.203120] IPv6: MLD: clamping QRV from 1 to 2!
[ 6997.205467] IPv6: MLD: clamping QRV from 1 to 2!
[ 7003.207588] IPv6: MLD: clamping QRV from 1 to 2!
[ 7009.210552] IPv6: MLD: clamping QRV from 1 to 2!
[ 7015.212929] IPv6: MLD: clamping QRV from 1 to 2!
[ 7021.215253] IPv6: MLD: clamping QRV from 1 to 2!
[ 7027.218336] IPv6: MLD: clamping QRV from 1 to 2!
[ 7033.221324] IPv6: MLD: clamping QRV from 1 to 2!
[ 7039.223409] IPv6: MLD: clamping QRV from 1 to 2!
[ 7045.225550] IPv6: MLD: clamping QRV from 1 to 2!
[ 7051.227739] IPv6: MLD: clamping QRV from 1 to 2!
[ 7057.230624] IPv6: MLD: clamping QRV from 1 to 2!
[ 7063.233849] IPv6: MLD: clamping QRV from 1 to 2!
[ 7069.236204] IPv6: MLD: clamping QRV from 1 to 2!
[ 7075.239355] IPv6: MLD: clamping QRV from 1 to 2!
[ 7081.243344] IPv6: MLD: clamping QRV from 1 to 2!
[ 7087.245562] IPv6: MLD: clamping QRV from 1 to 2!
[ 7093.247674] IPv6: MLD: clamping QRV from 1 to 2!
[ 7099.249794] IPv6: MLD: clamping QRV from 1 to 2!
[ 7105.252735] IPv6: MLD: clamping QRV from 1 to 2!
[ 7111.255119] IPv6: MLD: clamping QRV from 1 to 2!
[ 7117.257173] IPv6: MLD: clamping QRV from 1 to 2!
[ 7123.260212] IPv6: MLD: clamping QRV from 1 to 2!
[ 7129.262519] IPv6: MLD: clamping QRV from 1 to 2!
[ 7135.264638] IPv6: MLD: clamping QRV from 1 to 2!
[ 7141.266742] IPv6: MLD: clamping QRV from 1 to 2!
[ 7147.269045] IPv6: MLD: clamping QRV from 1 to 2!
[ 7153.272041] IPv6: MLD: clamping QRV from 1 to 2!
[ 7159.274189] IPv6: MLD: clamping QRV from 1 to 2!
[ 7165.277153] IPv6: MLD: clamping QRV from 1 to 2!
[ 7171.279423] IPv6: MLD: clamping QRV from 1 to 2!
[ 7177.281636] IPv6: MLD: clamping QRV from 1 to 2!
[ 7189.287605] IPv6: MLD: clamping QRV from 1 to 2!
[ 7195.291152] IPv6: MLD: clamping QRV from 1 to 2!
[ 7201.294141] IPv6: MLD: clamping QRV from 1 to 2!
[ 7207.296608] IPv6: MLD: clamping QRV from 1 to 2!
[ 7213.299593] IPv6: MLD: clamping QRV from 1 to 2!
[ 7219.302637] IPv6: MLD: clamping QRV from 1 to 2!
[ 7225.305676] IPv6: MLD: clamping QRV from 1 to 2!
[ 7231.308584] IPv6: MLD: clamping QRV from 1 to 2!
[ 7237.310940] IPv6: MLD: clamping QRV from 1 to 2!
[ 7243.313061] IPv6: MLD: clamping QRV from 1 to 2!
[ 7249.315203] IPv6: MLD: clamping QRV from 1 to 2!
[ 7255.318095] IPv6: MLD: clamping QRV from 1 to 2!
[ 7261.320462] IPv6: MLD: clamping QRV from 1 to 2!
[ 7267.322984] IPv6: MLD: clamping QRV from 1 to 2!
[ 7273.325762] IPv6: MLD: clamping QRV from 1 to 2!
[ 7279.327875] IPv6: MLD: clamping QRV from 1 to 2!
[ 7285.330793] IPv6: MLD: clamping QRV from 1 to 2!
[ 7291.333358] IPv6: MLD: clamping QRV from 1 to 2!
[ 7297.336338] IPv6: MLD: clamping QRV from 1 to 2!
[ 7303.338466] IPv6: MLD: clamping QRV from 1 to 2!
[ 7309.340720] IPv6: MLD: clamping QRV from 1 to 2!
[ 7315.343721] IPv6: MLD: clamping QRV from 1 to 2!
[ 7321.345728] IPv6: MLD: clamping QRV from 1 to 2!
[ 7327.348363] IPv6: MLD: clamping QRV from 1 to 2!
[ 7333.352114] IPv6: MLD: clamping QRV from 1 to 2!
[ 7339.354249] IPv6: MLD: clamping QRV from 1 to 2!
[ 7345.356390] IPv6: MLD: clamping QRV from 1 to 2!
[ 7351.358523] IPv6: MLD: clamping QRV from 1 to 2!
[ 7357.360609] IPv6: MLD: clamping QRV from 1 to 2!
[ 7363.362746] IPv6: MLD: clamping QRV from 1 to 2!
[ 7369.366080] IPv6: MLD: clamping QRV from 1 to 2!
[ 7375.369843] IPv6: MLD: clamping QRV from 1 to 2!
[ 7381.372478] IPv6: MLD: clamping QRV from 1 to 2!
[ 7387.376366] IPv6: MLD: clamping QRV from 1 to 2!
[ 7393.378465] IPv6: MLD: clamping QRV from 1 to 2!
[ 7399.380720] IPv6: MLD: clamping QRV from 1 to 2!
[ 7405.382638] IPv6: MLD: clamping QRV from 1 to 2!
[ 7411.384929] IPv6: MLD: clamping QRV from 1 to 2!
[ 7417.387043] IPv6: MLD: clamping QRV from 1 to 2!
[ 7423.389168] IPv6: MLD: clamping QRV from 1 to 2!
[ 7429.391307] IPv6: MLD: clamping QRV from 1 to 2!
[ 7435.394326] IPv6: MLD: clamping QRV from 1 to 2!
[ 7441.396690] IPv6: MLD: clamping QRV from 1 to 2!
[ 7447.398950] IPv6: MLD: clamping QRV from 1 to 2!
[ 7453.402846] IPv6: MLD: clamping QRV from 1 to 2!
[ 7459.404975] IPv6: MLD: clamping QRV from 1 to 2!
[ 7465.407160] IPv6: MLD: clamping QRV from 1 to 2!
[ 7471.409105] IPv6: MLD: clamping QRV from 1 to 2!
[ 7477.411516] IPv6: MLD: clamping QRV from 1 to 2!
[ 7483.413545] IPv6: MLD: clamping QRV from 1 to 2!
[ 7489.415680] IPv6: MLD: clamping QRV from 1 to 2!
[ 7495.417767] IPv6: MLD: clamping QRV from 1 to 2!
[ 7501.419813] IPv6: MLD: clamping QRV from 1 to 2!
[ 7507.422031] IPv6: MLD: clamping QRV from 1 to 2!
[ 7513.424442] IPv6: MLD: clamping QRV from 1 to 2!
[ 7519.427458] IPv6: MLD: clamping QRV from 1 to 2!
[ 7525.431273] IPv6: MLD: clamping QRV from 1 to 2!
[ 7531.433462] IPv6: MLD: clamping QRV from 1 to 2!
[ 7537.435786] IPv6: MLD: clamping QRV from 1 to 2!
[ 7543.438708] IPv6: MLD: clamping QRV from 1 to 2!
[ 7549.441516] IPv6: MLD: clamping QRV from 1 to 2!
[ 7555.444928] IPv6: MLD: clamping QRV from 1 to 2!
[ 7561.448646] IPv6: MLD: clamping QRV from 1 to 2!
[ 7567.451497] IPv6: MLD: clamping QRV from 1 to 2!
[ 7573.454733] IPv6: MLD: clamping QRV from 1 to 2!
[ 7579.457965] IPv6: MLD: clamping QRV from 1 to 2!
[ 7585.460893] IPv6: MLD: clamping QRV from 1 to 2!
[ 7591.462982] IPv6: MLD: clamping QRV from 1 to 2!
[ 7597.465085] IPv6: MLD: clamping QRV from 1 to 2!
[ 7603.467431] IPv6: MLD: clamping QRV from 1 to 2!
[ 7609.470433] IPv6: MLD: clamping QRV from 1 to 2!
[ 7615.472361] IPv6: MLD: clamping QRV from 1 to 2!
[ 7621.475642] IPv6: MLD: clamping QRV from 1 to 2!
[ 7627.476992] IPv6: MLD: clamping QRV from 1 to 2!
[ 7633.480739] IPv6: MLD: clamping QRV from 1 to 2!
[ 7639.483885] IPv6: MLD: clamping QRV from 1 to 2!
[ 7645.486171] IPv6: MLD: clamping QRV from 1 to 2!
[ 7651.488355] IPv6: MLD: clamping QRV from 1 to 2!
[ 7657.491535] IPv6: MLD: clamping QRV from 1 to 2!
[ 7663.493502] IPv6: MLD: clamping QRV from 1 to 2!
[ 7669.496019] IPv6: MLD: clamping QRV from 1 to 2!
[ 7675.499291] IPv6: MLD: clamping QRV from 1 to 2!
[ 7681.501991] IPv6: MLD: clamping QRV from 1 to 2!
[ 7687.505679] IPv6: MLD: clamping QRV from 1 to 2!
[ 7693.508364] IPv6: MLD: clamping QRV from 1 to 2!
[ 7699.510330] IPv6: MLD: clamping QRV from 1 to 2!
[ 7705.512626] IPv6: MLD: clamping QRV from 1 to 2!
[ 7711.514634] IPv6: MLD: clamping QRV from 1 to 2!
[ 7717.517670] IPv6: MLD: clamping QRV from 1 to 2!
[ 7723.519996] IPv6: MLD: clamping QRV from 1 to 2!
[ 7729.522129] IPv6: MLD: clamping QRV from 1 to 2!
[ 7735.525379] IPv6: MLD: clamping QRV from 1 to 2!
[ 7741.527418] IPv6: MLD: clamping QRV from 1 to 2!
[ 7747.529921] IPv6: MLD: clamping QRV from 1 to 2!
[ 7753.532754] IPv6: MLD: clamping QRV from 1 to 2!
[ 7759.534841] IPv6: MLD: clamping QRV from 1 to 2!
[ 7765.537066] IPv6: MLD: clamping QRV from 1 to 2!
[ 7771.539089] IPv6: MLD: clamping QRV from 1 to 2!
[ 7777.541229] IPv6: MLD: clamping QRV from 1 to 2!
[ 7783.544149] IPv6: MLD: clamping QRV from 1 to 2!
[ 7789.547680] IPv6: MLD: clamping QRV from 1 to 2!
[ 7795.550618] IPv6: MLD: clamping QRV from 1 to 2!
[ 7801.553572] IPv6: MLD: clamping QRV from 1 to 2!
[ 7807.556044] IPv6: MLD: clamping QRV from 1 to 2!
[ 7813.559881] IPv6: MLD: clamping QRV from 1 to 2!
[ 7819.562002] IPv6: MLD: clamping QRV from 1 to 2!
[ 7825.564403] IPv6: MLD: clamping QRV from 1 to 2!
[ 7831.567393] IPv6: MLD: clamping QRV from 1 to 2!
[ 7837.569578] IPv6: MLD: clamping QRV from 1 to 2!
[ 7843.571796] IPv6: MLD: clamping QRV from 1 to 2!
[ 7849.574106] IPv6: MLD: clamping QRV from 1 to 2!
[ 7855.577794] IPv6: MLD: clamping QRV from 1 to 2!
[ 7861.580977] IPv6: MLD: clamping QRV from 1 to 2!
[ 7867.583496] IPv6: MLD: clamping QRV from 1 to 2!
[ 7873.587377] IPv6: MLD: clamping QRV from 1 to 2!
[ 7879.589432] IPv6: MLD: clamping QRV from 1 to 2!
[ 7885.592015] IPv6: MLD: clamping QRV from 1 to 2!
[ 7891.594861] IPv6: MLD: clamping QRV from 1 to 2!
[ 7897.597024] IPv6: MLD: clamping QRV from 1 to 2!
[ 7903.600349] IPv6: MLD: clamping QRV from 1 to 2!
[ 7909.603290] IPv6: MLD: clamping QRV from 1 to 2!
[ 7915.605408] IPv6: MLD: clamping QRV from 1 to 2!
[ 7921.608323] IPv6: MLD: clamping QRV from 1 to 2!
[ 7927.610736] IPv6: MLD: clamping QRV from 1 to 2!
[ 7933.613787] IPv6: MLD: clamping QRV from 1 to 2!
[ 7939.617151] IPv6: MLD: clamping QRV from 1 to 2!
[ 7945.620020] IPv6: MLD: clamping QRV from 1 to 2!
[ 7951.623071] IPv6: MLD: clamping QRV from 1 to 2!
[ 7957.625512] IPv6: MLD: clamping QRV from 1 to 2!
[ 7963.628491] IPv6: MLD: clamping QRV from 1 to 2!
[ 7969.630632] IPv6: MLD: clamping QRV from 1 to 2!
[ 7975.633990] IPv6: MLD: clamping QRV from 1 to 2!
[ 7981.638069] IPv6: MLD: clamping QRV from 1 to 2!
[ 7987.640881] IPv6: MLD: clamping QRV from 1 to 2!
[ 7993.644246] IPv6: MLD: clamping QRV from 1 to 2!
[ 7999.646425] IPv6: MLD: clamping QRV from 1 to 2!
[ 8005.648513] IPv6: MLD: clamping QRV from 1 to 2!
[ 8011.651377] IPv6: MLD: clamping QRV from 1 to 2!
[ 8017.653988] IPv6: MLD: clamping QRV from 1 to 2!
[ 8023.656844] IPv6: MLD: clamping QRV from 1 to 2!
[ 8029.659230] IPv6: MLD: clamping QRV from 1 to 2!
[ 8035.661972] IPv6: MLD: clamping QRV from 1 to 2!
[ 8041.664266] IPv6: MLD: clamping QRV from 1 to 2!
[ 8047.666395] IPv6: MLD: clamping QRV from 1 to 2!
[ 8053.668555] IPv6: MLD: clamping QRV from 1 to 2!
[ 8059.671551] IPv6: MLD: clamping QRV from 1 to 2!
[ 8065.673893] IPv6: MLD: clamping QRV from 1 to 2!
[ 8071.676712] IPv6: MLD: clamping QRV from 1 to 2!
[ 8077.679086] IPv6: MLD: clamping QRV from 1 to 2!
[ 8083.681252] IPv6: MLD: clamping QRV from 1 to 2!
[ 8089.684163] IPv6: MLD: clamping QRV from 1 to 2!
[ 8095.686486] IPv6: MLD: clamping QRV from 1 to 2!
[ 8101.689406] IPv6: MLD: clamping QRV from 1 to 2!
[ 8107.691953] IPv6: MLD: clamping QRV from 1 to 2!
[ 8113.694979] IPv6: MLD: clamping QRV from 1 to 2!
[ 8119.697839] IPv6: MLD: clamping QRV from 1 to 2!
[ 8125.700322] IPv6: MLD: clamping QRV from 1 to 2!
[ 8131.703620] IPv6: MLD: clamping QRV from 1 to 2!
[ 8137.706451] IPv6: MLD: clamping QRV from 1 to 2!
[ 8143.709422] IPv6: MLD: clamping QRV from 1 to 2!
[ 8149.712708] IPv6: MLD: clamping QRV from 1 to 2!
[ 8155.714769] IPv6: MLD: clamping QRV from 1 to 2!
[ 8161.717823] IPv6: MLD: clamping QRV from 1 to 2!
[ 8167.720317] IPv6: MLD: clamping QRV from 1 to 2!
[ 8173.724104] IPv6: MLD: clamping QRV from 1 to 2!
[ 8179.727205] IPv6: MLD: clamping QRV from 1 to 2!
[ 8185.729549] IPv6: MLD: clamping QRV from 1 to 2!
[ 8191.732038] IPv6: MLD: clamping QRV from 1 to 2!
[ 8197.734888] IPv6: MLD: clamping QRV from 1 to 2!
[ 8203.737014] IPv6: MLD: clamping QRV from 1 to 2!
[ 8209.739893] IPv6: MLD: clamping QRV from 1 to 2!
[ 8215.743031] IPv6: MLD: clamping QRV from 1 to 2!
[ 8221.745440] IPv6: MLD: clamping QRV from 1 to 2!
[ 8227.747746] IPv6: MLD: clamping QRV from 1 to 2!
[ 8233.750641] IPv6: MLD: clamping QRV from 1 to 2!
[ 8239.752759] IPv6: MLD: clamping QRV from 1 to 2!
[ 8245.755070] IPv6: MLD: clamping QRV from 1 to 2!
[ 8251.758233] IPv6: MLD: clamping QRV from 1 to 2!
[ 8257.761230] IPv6: MLD: clamping QRV from 1 to 2!
[ 8263.763214] IPv6: MLD: clamping QRV from 1 to 2!
[ 8269.766317] IPv6: MLD: clamping QRV from 1 to 2!
[ 8275.768562] IPv6: MLD: clamping QRV from 1 to 2!
[ 8281.771109] IPv6: MLD: clamping QRV from 1 to 2!
[ 8287.773630] IPv6: MLD: clamping QRV from 1 to 2!
[ 8293.775752] IPv6: MLD: clamping QRV from 1 to 2!
[ 8299.778003] IPv6: MLD: clamping QRV from 1 to 2!
[ 8305.781016] IPv6: MLD: clamping QRV from 1 to 2!
[ 8311.784348] IPv6: MLD: clamping QRV from 1 to 2!
[ 8317.786664] IPv6: MLD: clamping QRV from 1 to 2!
[ 8323.789689] IPv6: MLD: clamping QRV from 1 to 2!
[ 8329.791959] IPv6: MLD: clamping QRV from 1 to 2!
[ 8335.795818] IPv6: MLD: clamping QRV from 1 to 2!
[ 8341.798313] IPv6: MLD: clamping QRV from 1 to 2!
[ 8347.802065] IPv6: MLD: clamping QRV from 1 to 2!
[ 8353.805169] IPv6: MLD: clamping QRV from 1 to 2!
[ 8359.807465] IPv6: MLD: clamping QRV from 1 to 2!
[ 8365.809510] IPv6: MLD: clamping QRV from 1 to 2!
[ 8371.811811] IPv6: MLD: clamping QRV from 1 to 2!
[ 8377.813960] IPv6: MLD: clamping QRV from 1 to 2!
[ 8383.816862] IPv6: MLD: clamping QRV from 1 to 2!
[ 8389.819311] IPv6: MLD: clamping QRV from 1 to 2!
[ 8395.822291] IPv6: MLD: clamping QRV from 1 to 2!
[ 8401.824697] IPv6: MLD: clamping QRV from 1 to 2!
[ 8407.827617] IPv6: MLD: clamping QRV from 1 to 2!
[ 8413.829765] IPv6: MLD: clamping QRV from 1 to 2!
[ 8419.831923] IPv6: MLD: clamping QRV from 1 to 2!
[ 8425.834123] IPv6: MLD: clamping QRV from 1 to 2!
[ 8431.836172] IPv6: MLD: clamping QRV from 1 to 2!
[ 8437.838263] IPv6: MLD: clamping QRV from 1 to 2!
[ 8443.841235] IPv6: MLD: clamping QRV from 1 to 2!
[ 8449.843576] IPv6: MLD: clamping QRV from 1 to 2!
[ 8455.846533] IPv6: MLD: clamping QRV from 1 to 2!
[ 8461.849108] IPv6: MLD: clamping QRV from 1 to 2!
[ 8467.852082] IPv6: MLD: clamping QRV from 1 to 2!
[ 8473.854895] IPv6: MLD: clamping QRV from 1 to 2!
[ 8479.857253] IPv6: MLD: clamping QRV from 1 to 2!
[ 8485.859554] IPv6: MLD: clamping QRV from 1 to 2!
[ 8491.862581] IPv6: MLD: clamping QRV from 1 to 2!
[ 8497.865648] IPv6: MLD: clamping QRV from 1 to 2!
[ 8503.868578] IPv6: MLD: clamping QRV from 1 to 2!
[ 8509.870997] IPv6: MLD: clamping QRV from 1 to 2!
[ 8515.874982] IPv6: MLD: clamping QRV from 1 to 2!
[ 8521.877234] IPv6: MLD: clamping QRV from 1 to 2!
[ 8527.879528] IPv6: MLD: clamping QRV from 1 to 2!
[ 8533.883406] IPv6: MLD: clamping QRV from 1 to 2!
[ 8539.885649] IPv6: MLD: clamping QRV from 1 to 2!
[ 8545.887781] IPv6: MLD: clamping QRV from 1 to 2!
[ 8551.889935] IPv6: MLD: clamping QRV from 1 to 2!
[ 8557.891949] IPv6: MLD: clamping QRV from 1 to 2!
[ 8563.895003] IPv6: MLD: clamping QRV from 1 to 2!
[ 8569.897291] IPv6: MLD: clamping QRV from 1 to 2!
[ 8575.899388] IPv6: MLD: clamping QRV from 1 to 2!
[ 8581.901592] IPv6: MLD: clamping QRV from 1 to 2!
[ 8587.903971] IPv6: MLD: clamping QRV from 1 to 2!
[ 8593.906864] IPv6: MLD: clamping QRV from 1 to 2!
[ 8599.909799] IPv6: MLD: clamping QRV from 1 to 2!
[ 8605.912980] IPv6: MLD: clamping QRV from 1 to 2!
[ 8610.674636] brcm-sf2 80080000.ethernet-switch lan1: Link is Down
[ 8610.680875] br-lan: port 1(lan1) entered disabled state
[ 8611.915308] IPv6: MLD: clamping QRV from 1 to 2!
[ 8615.874845] brcm-sf2 80080000.ethernet-switch lan1: Link is Up - 100Mbps/Full - flow control off
[ 8615.883873] br-lan: port 1(lan1) entered blocking state
[ 8617.917399] IPv6: MLD: clamping QRV from 1 to 2!
[ 8618.748123] br-lan: port 1(lan1) entered learning state
[ 8618.753663] br-lan: port 1(lan1) entered forwarding state
[ 8623.919547] IPv6: MLD: clamping QRV from 1 to 2!
[ 8629.922462] IPv6: MLD: clamping QRV from 1 to 2!
[ 8635.924879] IPv6: MLD: clamping QRV from 1 to 2!
[ 8641.928351] IPv6: MLD: clamping QRV from 1 to 2!
[ 8647.932103] IPv6: MLD: clamping QRV from 1 to 2!
[ 8653.934030] IPv6: MLD: clamping QRV from 1 to 2!
[ 8656.435556] brcm-sf2 80080000.ethernet-switch lan1: Link is Down
[ 8656.441728] br-lan: port 1(lan1) entered disabled state
[ 8659.936200] IPv6: MLD: clamping QRV from 1 to 2!
[ 8661.635767] brcm-sf2 80080000.ethernet-switch lan1: Link is Up - 100Mbps/Full - flow control rx/tx
[ 8661.644986] br-lan: port 1(lan1) entered blocking state
[ 8663.790235] br-lan: port 1(lan1) entered learning state
[ 8663.796114] br-lan: port 1(lan1) entered forwarding state
[ 8665.938477] IPv6: MLD: clamping QRV from 1 to 2!
[ 8671.940897] IPv6: MLD: clamping QRV from 1 to 2!
[ 8677.943753] IPv6: MLD: clamping QRV from 1 to 2!
[ 8683.945994] IPv6: MLD: clamping QRV from 1 to 2!
[ 8689.948104] IPv6: MLD: clamping QRV from 1 to 2!
[ 8695.950189] IPv6: MLD: clamping QRV from 1 to 2!
[ 8701.952468] IPv6: MLD: clamping QRV from 1 to 2!
[ 8707.955474] IPv6: MLD: clamping QRV from 1 to 2!
[ 8713.958410] IPv6: MLD: clamping QRV from 1 to 2!
[ 8719.960812] IPv6: MLD: clamping QRV from 1 to 2!
[ 8725.962881] IPv6: MLD: clamping QRV from 1 to 2!
[ 8731.964971] IPv6: MLD: clamping QRV from 1 to 2!
[ 8737.967275] IPv6: MLD: clamping QRV from 1 to 2!
[ 8743.970488] IPv6: MLD: clamping QRV from 1 to 2!
[ 8749.973421] IPv6: MLD: clamping QRV from 1 to 2!
[ 8755.975553] IPv6: MLD: clamping QRV from 1 to 2!
[ 8761.977756] IPv6: MLD: clamping QRV from 1 to 2!
[ 8767.980074] IPv6: MLD: clamping QRV from 1 to 2!
[ 8773.982956] IPv6: MLD: clamping QRV from 1 to 2!
[ 8779.985106] IPv6: MLD: clamping QRV from 1 to 2!
[ 8785.988046] IPv6: MLD: clamping QRV from 1 to 2!
[ 8791.991178] IPv6: MLD: clamping QRV from 1 to 2!
[ 8797.993553] IPv6: MLD: clamping QRV from 1 to 2!
[ 8803.995658] IPv6: MLD: clamping QRV from 1 to 2!
[ 8809.997760] IPv6: MLD: clamping QRV from 1 to 2!
[ 8816.001324] IPv6: MLD: clamping QRV from 1 to 2!
[ 8822.003999] IPv6: MLD: clamping QRV from 1 to 2!
[ 8828.006263] IPv6: MLD: clamping QRV from 1 to 2!
[ 8834.008318] IPv6: MLD: clamping QRV from 1 to 2!
[ 8840.011259] IPv6: MLD: clamping QRV from 1 to 2!
[ 8846.014401] IPv6: MLD: clamping QRV from 1 to 2!
[ 8852.016824] IPv6: MLD: clamping QRV from 1 to 2!
[ 8858.018784] IPv6: MLD: clamping QRV from 1 to 2!
[ 8864.020808] IPv6: MLD: clamping QRV from 1 to 2!
[ 8870.023441] IPv6: MLD: clamping QRV from 1 to 2!
[ 8876.026247] IPv6: MLD: clamping QRV from 1 to 2!
[ 8882.028568] IPv6: MLD: clamping QRV from 1 to 2!
[ 8888.032526] IPv6: MLD: clamping QRV from 1 to 2!
[ 8894.035532] IPv6: MLD: clamping QRV from 1 to 2!
[ 8900.037871] IPv6: MLD: clamping QRV from 1 to 2!
[ 8906.040875] IPv6: MLD: clamping QRV from 1 to 2!
[ 8912.043137] IPv6: MLD: clamping QRV from 1 to 2!
[ 8918.045225] IPv6: MLD: clamping QRV from 1 to 2!
[ 8924.047526] IPv6: MLD: clamping QRV from 1 to 2!
[ 8930.050750] IPv6: MLD: clamping QRV from 1 to 2!
[ 8936.053703] IPv6: MLD: clamping QRV from 1 to 2!
[ 8942.056648] IPv6: MLD: clamping QRV from 1 to 2!
[ 8948.059717] IPv6: MLD: clamping QRV from 1 to 2!
[ 8954.062138] IPv6: MLD: clamping QRV from 1 to 2!
[ 8960.064248] IPv6: MLD: clamping QRV from 1 to 2!
[ 8966.067123] IPv6: MLD: clamping QRV from 1 to 2!
[ 8972.070286] IPv6: MLD: clamping QRV from 1 to 2!
[ 8978.073036] IPv6: MLD: clamping QRV from 1 to 2!
[ 8984.075753] IPv6: MLD: clamping QRV from 1 to 2!
[ 8990.078065] IPv6: MLD: clamping QRV from 1 to 2!
[ 8996.081071] IPv6: MLD: clamping QRV from 1 to 2!
[ 9002.083228] IPv6: MLD: clamping QRV from 1 to 2!
[ 9008.085278] IPv6: MLD: clamping QRV from 1 to 2!
[ 9014.087403] IPv6: MLD: clamping QRV from 1 to 2!
[ 9020.089602] IPv6: MLD: clamping QRV from 1 to 2!
[ 9026.092078] IPv6: MLD: clamping QRV from 1 to 2!
[ 9032.094992] IPv6: MLD: clamping QRV from 1 to 2!
[ 9038.097995] IPv6: MLD: clamping QRV from 1 to 2!
[ 9044.100274] IPv6: MLD: clamping QRV from 1 to 2!
[ 9050.103295] IPv6: MLD: clamping QRV from 1 to 2!
[ 9056.107234] IPv6: MLD: clamping QRV from 1 to 2!
[ 9062.110314] IPv6: MLD: clamping QRV from 1 to 2!
[ 9068.112823] IPv6: MLD: clamping QRV from 1 to 2!
[ 9074.116549] IPv6: MLD: clamping QRV from 1 to 2!
[ 9080.118949] IPv6: MLD: clamping QRV from 1 to 2!
[ 9086.121218] IPv6: MLD: clamping QRV from 1 to 2!
[ 9092.124254] IPv6: MLD: clamping QRV from 1 to 2!
[ 9098.126610] IPv6: MLD: clamping QRV from 1 to 2!
[ 9104.129502] IPv6: MLD: clamping QRV from 1 to 2!
[ 9110.131827] IPv6: MLD: clamping QRV from 1 to 2!
[ 9116.134683] IPv6: MLD: clamping QRV from 1 to 2!
[ 9122.137889] IPv6: MLD: clamping QRV from 1 to 2!
[ 9128.140322] IPv6: MLD: clamping QRV from 1 to 2!
[ 9134.143262] IPv6: MLD: clamping QRV from 1 to 2!
[ 9140.146369] IPv6: MLD: clamping QRV from 1 to 2!
[ 9146.149226] IPv6: MLD: clamping QRV from 1 to 2!
[ 9152.151696] IPv6: MLD: clamping QRV from 1 to 2!
[ 9158.154707] IPv6: MLD: clamping QRV from 1 to 2!
[ 9164.156926] IPv6: MLD: clamping QRV from 1 to 2!
[ 9170.158984] IPv6: MLD: clamping QRV from 1 to 2!
[ 9176.162237] IPv6: MLD: clamping QRV from 1 to 2!
[ 9182.166320] IPv6: MLD: clamping QRV from 1 to 2!
[ 9188.168171] IPv6: MLD: clamping QRV from 1 to 2!
[ 9194.170554] IPv6: MLD: clamping QRV from 1 to 2!
[ 9200.172961] IPv6: MLD: clamping QRV from 1 to 2!
[ 9206.176807] IPv6: MLD: clamping QRV from 1 to 2!
[ 9212.178948] IPv6: MLD: clamping QRV from 1 to 2!
[ 9218.181055] IPv6: MLD: clamping QRV from 1 to 2!
[ 9224.183231] IPv6: MLD: clamping QRV from 1 to 2!
[ 9230.185374] IPv6: MLD: clamping QRV from 1 to 2!
[ 9236.188313] IPv6: MLD: clamping QRV from 1 to 2!
[ 9242.191527] IPv6: MLD: clamping QRV from 1 to 2!
[ 9248.193786] IPv6: MLD: clamping QRV from 1 to 2!
[ 9254.196063] IPv6: MLD: clamping QRV from 1 to 2!
[ 9260.199851] IPv6: MLD: clamping QRV from 1 to 2!
[ 9266.202140] IPv6: MLD: clamping QRV from 1 to 2!
[ 9272.205086] IPv6: MLD: clamping QRV from 1 to 2!
[ 9278.207440] IPv6: MLD: clamping QRV from 1 to 2!
[ 9284.209667] IPv6: MLD: clamping QRV from 1 to 2!
[ 9290.211749] IPv6: MLD: clamping QRV from 1 to 2!
[ 9296.213826] IPv6: MLD: clamping QRV from 1 to 2!
[ 9302.215962] IPv6: MLD: clamping QRV from 1 to 2!
[ 9308.218172] IPv6: MLD: clamping QRV from 1 to 2!
[ 9314.221323] IPv6: MLD: clamping QRV from 1 to 2!
[ 9320.224682] IPv6: MLD: clamping QRV from 1 to 2!
[ 9326.227563] IPv6: MLD: clamping QRV from 1 to 2!
[ 9332.230500] IPv6: MLD: clamping QRV from 1 to 2!
[ 9338.232760] IPv6: MLD: clamping QRV from 1 to 2!
[ 9344.234934] IPv6: MLD: clamping QRV from 1 to 2!
[ 9350.237120] IPv6: MLD: clamping QRV from 1 to 2!
[ 9356.239240] IPv6: MLD: clamping QRV from 1 to 2!
[ 9362.242360] IPv6: MLD: clamping QRV from 1 to 2!
[ 9368.244533] IPv6: MLD: clamping QRV from 1 to 2!
[ 9374.246625] IPv6: MLD: clamping QRV from 1 to 2!
[ 9380.248746] IPv6: MLD: clamping QRV from 1 to 2!
[ 9386.251760] IPv6: MLD: clamping QRV from 1 to 2!
[ 9392.254824] IPv6: MLD: clamping QRV from 1 to 2!
[ 9398.256975] IPv6: MLD: clamping QRV from 1 to 2!
[ 9404.260114] IPv6: MLD: clamping QRV from 1 to 2!
[ 9410.263381] IPv6: MLD: clamping QRV from 1 to 2!
[ 9416.266361] IPv6: MLD: clamping QRV from 1 to 2!
[ 9422.269508] IPv6: MLD: clamping QRV from 1 to 2!
[ 9428.272040] IPv6: MLD: clamping QRV from 1 to 2!
[ 9434.275172] IPv6: MLD: clamping QRV from 1 to 2!
[ 9440.278903] IPv6: MLD: clamping QRV from 1 to 2!
[ 9446.282277] IPv6: MLD: clamping QRV from 1 to 2!
[ 9452.284231] IPv6: MLD: clamping QRV from 1 to 2!
[ 9458.286557] IPv6: MLD: clamping QRV from 1 to 2!
[ 9464.288753] IPv6: MLD: clamping QRV from 1 to 2!
[ 9470.291673] IPv6: MLD: clamping QRV from 1 to 2!
[ 9476.294786] IPv6: MLD: clamping QRV from 1 to 2!
[ 9482.297105] IPv6: MLD: clamping QRV from 1 to 2!
[ 9488.299222] IPv6: MLD: clamping QRV from 1 to 2!
[ 9494.301336] IPv6: MLD: clamping QRV from 1 to 2!
[ 9500.303755] IPv6: MLD: clamping QRV from 1 to 2!
[ 9506.307802] IPv6: MLD: clamping QRV from 1 to 2!
[ 9512.310951] IPv6: MLD: clamping QRV from 1 to 2!
[ 9518.313869] IPv6: MLD: clamping QRV from 1 to 2!
[ 9524.316096] IPv6: MLD: clamping QRV from 1 to 2!
[ 9530.318970] IPv6: MLD: clamping QRV from 1 to 2!
[ 9536.322121] IPv6: MLD: clamping QRV from 1 to 2!
[ 9542.325242] IPv6: MLD: clamping QRV from 1 to 2!
[ 9548.327573] IPv6: MLD: clamping QRV from 1 to 2!
[ 9554.329766] IPv6: MLD: clamping QRV from 1 to 2!
[ 9560.332121] IPv6: MLD: clamping QRV from 1 to 2!
[ 9566.335037] IPv6: MLD: clamping QRV from 1 to 2!
[ 9572.337626] IPv6: MLD: clamping QRV from 1 to 2!
[ 9578.340068] IPv6: MLD: clamping QRV from 1 to 2!
[ 9584.342540] IPv6: MLD: clamping QRV from 1 to 2!
[ 9590.346372] IPv6: MLD: clamping QRV from 1 to 2!
[ 9596.349482] IPv6: MLD: clamping QRV from 1 to 2!
[ 9602.351904] IPv6: MLD: clamping QRV from 1 to 2!
[ 9608.353928] IPv6: MLD: clamping QRV from 1 to 2!
[ 9614.356085] IPv6: MLD: clamping QRV from 1 to 2!
[ 9620.358179] IPv6: MLD: clamping QRV from 1 to 2!
[ 9626.360383] IPv6: MLD: clamping QRV from 1 to 2!
[ 9632.363282] IPv6: MLD: clamping QRV from 1 to 2!
[ 9638.365652] IPv6: MLD: clamping QRV from 1 to 2!
[ 9644.368138] IPv6: MLD: clamping QRV from 1 to 2!
[ 9650.371810] IPv6: MLD: clamping QRV from 1 to 2!
[ 9656.374038] IPv6: MLD: clamping QRV from 1 to 2!
[ 9662.376340] IPv6: MLD: clamping QRV from 1 to 2!
[ 9668.379599] IPv6: MLD: clamping QRV from 1 to 2!
[ 9674.382417] IPv6: MLD: clamping QRV from 1 to 2!
[ 9680.384598] IPv6: MLD: clamping QRV from 1 to 2!
[ 9686.386858] IPv6: MLD: clamping QRV from 1 to 2!
[ 9692.390078] IPv6: MLD: clamping QRV from 1 to 2!
[ 9698.393419] IPv6: MLD: clamping QRV from 1 to 2!
[ 9704.397146] IPv6: MLD: clamping QRV from 1 to 2!
[ 9710.399374] IPv6: MLD: clamping QRV from 1 to 2!
[ 9716.402197] IPv6: MLD: clamping QRV from 1 to 2!
[ 9722.405328] IPv6: MLD: clamping QRV from 1 to 2!
[ 9728.407740] IPv6: MLD: clamping QRV from 1 to 2!
[ 9734.409881] IPv6: MLD: clamping QRV from 1 to 2!
[ 9740.411959] IPv6: MLD: clamping QRV from 1 to 2!
[ 9746.414353] IPv6: MLD: clamping QRV from 1 to 2!
[ 9752.417253] IPv6: MLD: clamping QRV from 1 to 2!
[ 9758.419395] IPv6: MLD: clamping QRV from 1 to 2!
[ 9764.421558] IPv6: MLD: clamping QRV from 1 to 2!
[ 9770.423678] IPv6: MLD: clamping QRV from 1 to 2!
[ 9776.425839] IPv6: MLD: clamping QRV from 1 to 2!
[ 9782.427896] IPv6: MLD: clamping QRV from 1 to 2!
[ 9788.429951] IPv6: MLD: clamping QRV from 1 to 2!
[ 9794.432438] IPv6: MLD: clamping QRV from 1 to 2!
[ 9800.436113] IPv6: MLD: clamping QRV from 1 to 2!
[ 9806.438746] IPv6: MLD: clamping QRV from 1 to 2!
[ 9812.442659] IPv6: MLD: clamping QRV from 1 to 2!
[ 9818.445514] IPv6: MLD: clamping QRV from 1 to 2!
[ 9824.447887] IPv6: MLD: clamping QRV from 1 to 2!
[ 9830.449956] IPv6: MLD: clamping QRV from 1 to 2!
[ 9836.452986] IPv6: MLD: clamping QRV from 1 to 2!
[ 9842.456105] IPv6: MLD: clamping QRV from 1 to 2!
[ 9848.458382] IPv6: MLD: clamping QRV from 1 to 2!
[ 9854.460617] IPv6: MLD: clamping QRV from 1 to 2!
[ 9860.462708] IPv6: MLD: clamping QRV from 1 to 2!
[ 9866.465770] IPv6: MLD: clamping QRV from 1 to 2!
[ 9872.468754] IPv6: MLD: clamping QRV from 1 to 2!
[ 9878.471108] IPv6: MLD: clamping QRV from 1 to 2!
[ 9884.473250] IPv6: MLD: clamping QRV from 1 to 2!
[ 9890.475244] IPv6: MLD: clamping QRV from 1 to 2!
[ 9896.477802] IPv6: MLD: clamping QRV from 1 to 2!
[ 9902.480665] IPv6: MLD: clamping QRV from 1 to 2!
[ 9908.482804] IPv6: MLD: clamping QRV from 1 to 2!
[ 9914.484996] IPv6: MLD: clamping QRV from 1 to 2!
[ 9920.487064] IPv6: MLD: clamping QRV from 1 to 2!
[ 9926.489296] IPv6: MLD: clamping QRV from 1 to 2!
[ 9932.493138] IPv6: MLD: clamping QRV from 1 to 2!
[ 9938.496207] IPv6: MLD: clamping QRV from 1 to 2!
[ 9944.498653] IPv6: MLD: clamping QRV from 1 to 2!
[ 9950.500785] IPv6: MLD: clamping QRV from 1 to 2!
[ 9956.502953] IPv6: MLD: clamping QRV from 1 to 2!
[ 9962.505832] IPv6: MLD: clamping QRV from 1 to 2!
[ 9968.508146] IPv6: MLD: clamping QRV from 1 to 2!
[ 9974.511094] IPv6: MLD: clamping QRV from 1 to 2!
[ 9980.514333] IPv6: MLD: clamping QRV from 1 to 2!
[ 9986.516760] IPv6: MLD: clamping QRV from 1 to 2!
[ 9992.519870] IPv6: MLD: clamping QRV from 1 to 2!
[ 9998.522806] IPv6: MLD: clamping QRV from 1 to 2!
[10004.525783] IPv6: MLD: clamping QRV from 1 to 2!
[10010.528134] IPv6: MLD: clamping QRV from 1 to 2!
[10016.530321] IPv6: MLD: clamping QRV from 1 to 2!
[10022.533185] IPv6: MLD: clamping QRV from 1 to 2!
[10028.536286] IPv6: MLD: clamping QRV from 1 to 2!
[10034.539464] IPv6: MLD: clamping QRV from 1 to 2!
[10040.542722] IPv6: MLD: clamping QRV from 1 to 2!
[10046.545001] IPv6: MLD: clamping QRV from 1 to 2!
[10052.548056] IPv6: MLD: clamping QRV from 1 to 2!
[10058.550174] IPv6: MLD: clamping QRV from 1 to 2!
[10064.552396] IPv6: MLD: clamping QRV from 1 to 2!
[10070.554453] IPv6: MLD: clamping QRV from 1 to 2!
[10076.557405] IPv6: MLD: clamping QRV from 1 to 2!
[10082.559823] IPv6: MLD: clamping QRV from 1 to 2!
[10088.561940] IPv6: MLD: clamping QRV from 1 to 2!
[10094.564979] IPv6: MLD: clamping QRV from 1 to 2!
[10100.567109] IPv6: MLD: clamping QRV from 1 to 2!
[10106.569580] IPv6: MLD: clamping QRV from 1 to 2!
[10112.572764] IPv6: MLD: clamping QRV from 1 to 2!
[10118.575526] IPv6: MLD: clamping QRV from 1 to 2!
[10124.577691] IPv6: MLD: clamping QRV from 1 to 2!
[10130.579898] IPv6: MLD: clamping QRV from 1 to 2!
[10136.581800] IPv6: MLD: clamping QRV from 1 to 2!
[10142.585162] IPv6: MLD: clamping QRV from 1 to 2!
[10148.587250] IPv6: MLD: clamping QRV from 1 to 2!
[10154.589669] IPv6: MLD: clamping QRV from 1 to 2!
[10160.593331] IPv6: MLD: clamping QRV from 1 to 2!
[10166.595738] IPv6: MLD: clamping QRV from 1 to 2!
[10172.598642] IPv6: MLD: clamping QRV from 1 to 2!
[10178.600774] IPv6: MLD: clamping QRV from 1 to 2!
[10184.602949] IPv6: MLD: clamping QRV from 1 to 2!
[10190.605244] IPv6: MLD: clamping QRV from 1 to 2!
[10196.607368] IPv6: MLD: clamping QRV from 1 to 2!
[10202.609483] IPv6: MLD: clamping QRV from 1 to 2!
[10208.612379] IPv6: MLD: clamping QRV from 1 to 2!
[10214.614735] IPv6: MLD: clamping QRV from 1 to 2!
[10220.617724] IPv6: MLD: clamping QRV from 1 to 2!
[10226.620225] IPv6: MLD: clamping QRV from 1 to 2!
[10232.624069] IPv6: MLD: clamping QRV from 1 to 2!
[10238.626277] IPv6: MLD: clamping QRV from 1 to 2!
[10244.628436] IPv6: MLD: clamping QRV from 1 to 2!
[10250.631406] IPv6: MLD: clamping QRV from 1 to 2!
[10256.633677] IPv6: MLD: clamping QRV from 1 to 2!
[10262.635907] IPv6: MLD: clamping QRV from 1 to 2!
[10268.638035] IPv6: MLD: clamping QRV from 1 to 2!
[10274.641239] IPv6: MLD: clamping QRV from 1 to 2!
[10280.644239] IPv6: MLD: clamping QRV from 1 to 2!
[10286.647397] IPv6: MLD: clamping QRV from 1 to 2!
[10292.650800] IPv6: MLD: clamping QRV from 1 to 2!
[10298.654566] IPv6: MLD: clamping QRV from 1 to 2!
[10304.656783] IPv6: MLD: clamping QRV from 1 to 2!
[10310.659739] IPv6: MLD: clamping QRV from 1 to 2!
[10316.662081] IPv6: MLD: clamping QRV from 1 to 2!
[10322.664297] IPv6: MLD: clamping QRV from 1 to 2!
[10328.668139] IPv6: MLD: clamping QRV from 1 to 2!
[10334.670591] IPv6: MLD: clamping QRV from 1 to 2!
[10340.673706] IPv6: MLD: clamping QRV from 1 to 2!
[10346.676723] IPv6: MLD: clamping QRV from 1 to 2!
[10352.678873] IPv6: MLD: clamping QRV from 1 to 2!
[10358.680998] IPv6: MLD: clamping QRV from 1 to 2!
[10364.684005] IPv6: MLD: clamping QRV from 1 to 2!
[10370.686404] IPv6: MLD: clamping QRV from 1 to 2!
[10376.689488] IPv6: MLD: clamping QRV from 1 to 2!
[10382.691769] IPv6: MLD: clamping QRV from 1 to 2!
[10388.694811] IPv6: MLD: clamping QRV from 1 to 2!
[10394.697928] IPv6: MLD: clamping QRV from 1 to 2!
[10400.700781] IPv6: MLD: clamping QRV from 1 to 2!
[10406.703156] IPv6: MLD: clamping QRV from 1 to 2!
[10412.705700] IPv6: MLD: clamping QRV from 1 to 2!
[10418.708189] IPv6: MLD: clamping QRV from 1 to 2!
[10424.711523] IPv6: MLD: clamping QRV from 1 to 2!
[10430.713690] IPv6: MLD: clamping QRV from 1 to 2!
[10436.716723] IPv6: MLD: clamping QRV from 1 to 2!
[10442.718971] IPv6: MLD: clamping QRV from 1 to 2!
[10448.722228] IPv6: MLD: clamping QRV from 1 to 2!
[10454.725237] IPv6: MLD: clamping QRV from 1 to 2!
[10460.728143] IPv6: MLD: clamping QRV from 1 to 2!
[10466.730482] IPv6: MLD: clamping QRV from 1 to 2!
[10472.732874] IPv6: MLD: clamping QRV from 1 to 2!
[10478.735761] IPv6: MLD: clamping QRV from 1 to 2!
[10484.737727] IPv6: MLD: clamping QRV from 1 to 2!
[10490.740035] IPv6: MLD: clamping QRV from 1 to 2!
[10496.743381] IPv6: MLD: clamping QRV from 1 to 2!
[10502.746375] IPv6: MLD: clamping QRV from 1 to 2!
[10508.748293] IPv6: MLD: clamping QRV from 1 to 2!
[10514.750633] IPv6: MLD: clamping QRV from 1 to 2!
[10520.761519] IPv6: MLD: clamping QRV from 1 to 2!
[10526.754916] IPv6: MLD: clamping QRV from 1 to 2!
[10532.758189] IPv6: MLD: clamping QRV from 1 to 2!
[10538.760969] IPv6: MLD: clamping QRV from 1 to 2!
[10544.763419] IPv6: MLD: clamping QRV from 1 to 2!
[10550.766455] IPv6: MLD: clamping QRV from 1 to 2!
[10556.768640] IPv6: MLD: clamping QRV from 1 to 2!
[10562.771532] IPv6: MLD: clamping QRV from 1 to 2!
[10568.773972] IPv6: MLD: clamping QRV from 1 to 2!
[10574.776969] IPv6: MLD: clamping QRV from 1 to 2!
[10580.779479] IPv6: MLD: clamping QRV from 1 to 2!
[10586.782205] IPv6: MLD: clamping QRV from 1 to 2!
[10592.784743] IPv6: MLD: clamping QRV from 1 to 2!
[10598.787599] IPv6: MLD: clamping QRV from 1 to 2!
[10604.790514] IPv6: MLD: clamping QRV from 1 to 2!
root@OpenWrt:~# 
