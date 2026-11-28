---
layout: post
title: Tektronix TDS3000(B) Cordyceps Expansion Board
date:   2026-11-26 00:00:00 -1000
categories:
---

* TOC
{:toc}

# Introduction

Test equipment from the eighties, nineties and even early 2000 often use battery powered 
non-volatile SRAM (NVSRAM) and real-time clock (RTC) devices from Dallas Semiconductor. 

![Dallas DW1742W on TDS3000 motherboard](/assets/tds3052/cordyceps/dallas_dw1742w.jpg)


They're a scrouge of the industry, because when the battery fails, as it inevitably will, 
the test equipment usually goes down with it. And if you expected the software to deal with 
these failure gracefully, you'd be badly mistaken.

Fixing these battery failures usually requires 2 steps:

* Fixing the NVSRAM hardware

  Since most of these Dallas chips have been end-of-lifed many years ago, there are no
  exact replacements anymore, so a common fix is to use destructive force: use a Dremel
  tool to remove the failed battery from the chip package, and solder in a CR2032 battery
  holder in place.

* Filling the NVSRAM with valid contents

  Replacing the battery itself is often not enough: in many cases, an NVSRAM with blank
  or random contents won't revive the instrument and you need to reprogram it before it 
  works again.

The TDS3000(B) series is no different. It uses a Dallas DS-1724W with almost 2 KB
of SRAM[^2kb] and an RTC. Unlike some other Tektronix oscilloscopes like the TDS420 the
TDS3000 doesn't store crucial calibration data in NVSRAM, but random data can still prevent
the scope from booting in a workable state.

[^2kb]: *almost* 2KB, because of the 2048 addresses, 8 are used for the RTC registers.

There are other ways of fixing TDS3000 NVSRAM issues. User sicco on the EEVBlog forum designed
an expansion board that has a Dallas DS1744W on it. To divert access from the DS1742W on the
motherboard, he first cut chip-select nCS2 on the motherboard and rerouted it so a chip-select
on the expansion connector. Since that's too distructive, he later modified the memory map
configuration code of the the boot initialization phase so create the same effect.

It's a valid approach that works, but it still has some downsides:

* the Dallas DS1744W is expensive: [$63 on Digikey](https://www.digikey.com/en/products/detail/analog-devices-inc-maxim-integrated/DS1744W-120/1197135_).

  You can find them for less than half on eBay, but there are fakes going around.

* you need to flash the firmware or make a physical modification on the motherboard.

In this blog post, I introduce the TDS3K Cordyceps expansion board. It replaces the DS1742W 
NVSRAM, add a 3.125 Mbps serial port for SCPI remote control, makes the VxWorks debug console
output available over USB and more.

All of that is done without making a single modification to the scope itself: you plug
in the board and it just works. Remove the board and the scope goes back how it used to 
be... but why would you?

# What's in a Name? 

Cordyceps are ascomycyte fungi that act as entomopathogenic endoparasitoids, or so
Google told me at some point. The key part is that they are parasite fungi that
infect their host to change the host's behavior. 

This is exactly what my board does: it has a Raspberry RP2350B that can influence
the behavior of the host PowerPC CPU that resides in the MPC860 PowerQuicc SOC of
the oscilloscopes.

# The Magic of Background Debug Mode 

The Cordyceps does its magic thanks to the Background Debug Mode (BDM) on-chip debugging 
interface that resides on the expansion connector. BDM is similar to the on-chip debug
infrastructure that modern CPUs offer through JTAG.

BDM offers the following features:

* halt and restart the CPU
* make the CPU execute any instruction
* read/write data to a special debug register
* set a breakpoint
* set a watchpoint

Features like this are normally used to implement the backend of an on-chip debugging 
system, like those used by GDB, but nothing prevents one to have another CPU abuse it
to temporarily over control and infect the host system.

On Cordyceps, the RP2350B uses all these features to:

* it sets watchpoints to observe configuration register reads, modify the result,
  and continue.
* it sets breakpoints to intercept execution after firmware is loaded.
* it reprograms memory map configuration register to reroute traffic from one chip
  to a different one.
* it applies patches to the firmware to change behavior.
* it loads small auxiliary code to create fast parallel bypass data paths between
  the RP2350 and the main CPU.

While using the BDM port to make this happen is definitely a hack, I also find it
an incredibly elegant way to achieve outcomes that wouldn't otherwise be possible.

# The TDS3K Cordyceps PCB

The Cordycpes board is not complicated; most of the functionality resides the
RP2350B. It has the following components:

* 100-pin connector into the TDS3000(B) expansion slot

  Instead of a real connector that costs $10, I'm using etched metal fingers of the
  PCB instead: a 1.6mm thick PCB fits right in.

  The PCB routes the following interfaces to the RP2350:

  * BDM debug signals
  * MPC860 CPU bus
  * SCPI serial port
  * VxWorks console serial port
  * Ethernet Serial Network Interface (SNI)

  On TDS3000 non-B scopes, the Ethernet SNI pins add the option to capture 10 Mbps 
  Ethernet traffic by the RP2350B and bridge them to the USB port. Since I have a
  3.125 Mbps serial port to USB SCPI channel, the incremental benefit of this is minor
  and hasn't been implemented yet.

* Waveshare Core2350B module

  I chose a module instead of a raw RP2350B because it makes soldering the board possible
  by those who don't have a lot of experience with fine-pitch pins. The Core2350B
  provides access to all 48 GPIOs, has a 16 MB serial flash, and an optional serial
  PSRAM, though that's currently unused.

  The basic module lacks a USB connector, though one can be attached over a flex cable
  and a small USB daughterboard. 

  The module is cheap too, just $7 for the version without PSRAM.


* Real-Time Clock

  An NXP PCF8563 chip keeps track of date and time, powered by a replacable CR2032
  battery.

* USB-C connector

  Connects to the USB pins of the Core2350B module.

* SDcard slot

  The footprint for an SDcard slot is present, but that's currently unpopulated and
  untested: plugging in a USB cable is easier.

* BOOTSEL and RUN buttons

  Every once in a while, these are needed to reprogram the RP2350B.

* External BDM connector

  Unused and unpopulated. This was added in case RP2350 BDM control didn't work.

* RP2350 SWD interface

  Unused and unpopulated. So far, I haven't had a need to control the ARM CPUs with
  a debugger.

# Future PCB Modifications?

The board works perfectly fine as-is, but there are a few things that I'd change if I 
had to respin the board:

* the Core2350B only powers up when the board is plugged into the scope and the scope
  is powered on.

  This was a design decision to prevent driving the CPU bus when scope is powered off,
  but it's a hassle during bringup: you need to solder a patch wire to work around it.

* the multiplexer that selects between the BDM and the SDcard signals that go to the
  RP2350B has pins with a 0.65mm pitch. It requires very careful soldering and even
  then it's easy to short them. (It took me 3 tries!)

  A 1mm pitch would have been better, there's plenty of empty space on the board.

# AI-free Firmware

The current version of Cordyceps is free of AI generated assets:

* the KiCAD PCB is manually designed.
* the RP2350B firmware is hand-programmed.
* the addresses of the code and registers and their meaning are derived from the
  MPC860 manual.
* key TDS3000(B) behavior, such as how enable the VxWorks console and SCPI serial port 
  on a TDS3000-non-B version, was gathered from the EEVblog forum or by using Ghidra.
* I also learned a lot from the sicco's BDM control firmware.

The feature set that is described here doesn't requires hardcore reverse engineering
work: watchpoints and step-by-step debugging get you there quickly, and the firmware
patches are just a handful of instructions. One of the goals of this project was to
learn to write USB device code and PIO assembler. AI is *excellent* at slopping this,
but it would have been less fun and defeated the point.

That said, I have a separate project, TDS3Kplus which adds extensive new TSD3000(B)
features that required reverse-engineering hundreds of functions, which was AI assisted. 
Cordyceps works with standard Tektronix firwmare v3.41 and does not rely on TDS3Kplus, 
though it could use TDS3Kplus firmware.

# Current Cordyceps Software Features

The feature set of Cordyceps is in flux and really a matter of imagination. Right now,
it has the following features:

* 3.125 Mbps USB serial port
* Extended VxWorks console USB serial port
* Dallas DS1742W emulation
* Software option enablement

The following features are coming:

* GDB debug backend
* v3.41 firwmware installation without reflashing
* Backup and restore of calibration data and old NVSRAM content

# What is Stored in a TDS3000(B) NVSRAM?

Let's first discuss exactly what is stored in the NVSRAM:

* Record 0x14 header and payload: Startup parameters
* Record 0x15 header and payload: GPIB curve data
* Record 0x16 header and payload: GPIB status
* Ethernet MAC address
* 32-bit counters
* VxWorks boot-line
* Firmware-update handoff marker
* Startup-status byte
* RTC registers

The record number needs explanation: the scope has a bunch of different data types that 
must be stored in non-volatile data. Each of those data types has a type number and a fixed 
destination: either NVSRAM or flash. Only types 0x14 to 0x16 go to NVSRAM.

# Record 0x14 Header and Payload: Startup Parameters

The startup parameters datatype is stored at address range 0x000-0x62F.  Startup parameters 
are primarily UI settings such as which channels are enabled, voltage scaling, time base 
and so forth.

It's not a fixed length data payload though and the actual data is compressed. Herein
lies a major problem of the official firmware: it allocates 4KB in DRAM to uncompress
the payload, but it doesn't check whether or not the decompressed payload exceeds
4KB. When the payload is corrupt due to a depeted battery and the decompressed
payload will overwrite data beyond the 4KB buffer and corrupt completely different
data. This is the prime failure mode that prevent the scope from booting up when the
battery is dead.

The TDS3Kplus firmware fixes this by first checking if the decompressed payload
within 4KB. If not, it marks the payload as corrupt and fills the 4KB buffer with
zeros.

# Records 0x15 and 0x15 Header and Payload: GPIB Parameters

XXX. Need more info.

# VxWorks boot-line buffer

TDS3000(B) scopes run on the VxWorks operating system. A boot time, the bootloader
can provide an ASCII configuration string to the VxWorks kernel. The bootline 
is stored at 3ddress range 0x700-0x7F0. On 4 scopes that I have tested, the
value was always:

```
```

I have played with different values, but didn't notice any difference in behavior.

XXXX How how is this handled when corrupt?


# The Ethernet MAC address

Address range 0x6F0 - 0x6F5 is used to store a 6-byte Ethernet MAC address. A
unique MAC address is assigned to all Ethernet connected devices and used to steer
Ethernet traffic to the right place.

The first 3 bytes of an Ethernet MAC address is an *Organizationally Unique
Identifier* (OUI), assigned by IEEE to a specific hardware vendor or manufacturer. The
remaining 3 bytes area *Device Identifier*. Tektronix has 08:00:11 as OUI.

Only TDS3000B series oscilloscopes are using these bytes, because they have a built-in
Ethernet port. On a TDS3000 scope, the 6 bytes are not used, even when a TDS3EM expansion
card is used: those have as small EEPROM on the expansion card PCB that contains the MAC
address. 

When the NVSRAM battery is depleted, it is common for the Ethernet functionality of 
TDS3000B scopes to scope working. I consider this a major braindead mistake of the 
TDS3000B design, because it is so easy to fix: like the calibration data, the MAC
address could have been stored in the flash instead of the NVSRAM, making it entirely
resistant against a battery failure.

The TDS3Kplus firmware does exaclty that: it reserves a sector in the application section
of the flash to store the MAC address. When the software first runs, it check if the
NVSRAM OUI value is 08:00:11, and copies the value to flash so that a future
battery failure doesn't result in the loss of the MAC address. If the MAC address is already
incorrect, it chooses a random new MAC address that starts with 08:00:11.

# Firmware-Update Completion Handoff Marker

After installing a new firmware with the floppy drive, the scope reboots. After the first
reboot, a dialog box appears on screen that informs the user about a sucessfull firmware
installation. A byte at address 0x7F0 is the flag that tell the software whether or not
to show this dialog box.

# Startup-Status 



# References

* [Eevblog Forum - Reverse engineer Dallas DS1742W?](https://www.eevblog.com/forum/repair/reverse-engineer-dallas-ds1742w/)
* [Eevblog Forum - Repair of Tek TDS3014B - need a source for a DS1742W NVRAM](https://www.eevblog.com/forum/repair/repair-of-tek-tds3014b-need-a-source-for-a-ds1742w-nvram/msg2644260/#msg2644260)

