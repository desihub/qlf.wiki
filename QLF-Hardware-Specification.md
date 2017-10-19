We have to evaluate QLF performance on different machines to have a better understanding of the hardware needs. It is likely that we'll not have a 32 cores machine in production (The ICS team is looking at machines similar to DELL's PowerEdge R640 (or 740) with the latest generation of Intel SkyLake processors. With 2 sockets the core count will be around 16 - 24 (depending on the processor chip)).

At LIneA we have a variety of machines that can be used to execute some tests, for example:

- DELL PowerEdge R720 with 24 cores (w/ hyperthreading) and 64G of memory (srvdatatransfer)
- DELL PowerEdge R620 (despgpool 3, 4)
- SGI IS5600 with 24 cores (w/ hyperthreading) and 64G of memory (ms04)
- Another server with 40 cores (w/ hyperthreading) and 126GB (desdb6)

Machine that we use at LBNL (`desidev.lbnl.gov`), here we process 30 cameras in 8 min (QLF v0.5)

CPU
```
> lscpu
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                48
On-line CPU(s) list:   0-47
Thread(s) per core:    1
Core(s) per socket:    12
Socket(s):             4
NUMA node(s):          8
Vendor ID:             AuthenticAMD
CPU family:            16
Model:                 9
Model name:            AMD Opteron(tm) Processor 6172
Stepping:              1
CPU MHz:               2100.030
```

Disk
```
> lsblk
NAME                   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda                      8:0    0  1.8T  0 disk
├─sda1                   8:1    0  487M  0 part /boot
├─sda2                   8:2    0    1K  0 part
└─sda5                   8:5    0  1.8T  0 part
  ├─desidev--vg-root   252:0    0  1.7T  0 lvm  /
  └─desidev--vg-swap_1 252:1    0  128G  0 lvm  [SWAP]
sr0                     11:0    1 1024M  0 rom

>  hdparm -I /dev/sda5

/dev/sda5:

ATA device, with non-removable media
	Model Number:       ST2000NX0253
	Serial Number:      S460MT1F
	Firmware Revision:  SN02
	Transport:          Serial, ATA8-AST, SATA 1.0a, SATA II Extensions, SATA Rev 2.5, SATA Rev 2.6, SATA Rev 3.0
Standards:
	Supported: 10 9 8 7 6 5
	Likely used: 10
Configuration:
	Logical		max	current
	cylinders	16383	16383
	heads		16	16
	sectors/track	63	63
	--
	CHS current addressable sectors:   16514064
	LBA    user addressable sectors:  268435455
	LBA48  user addressable sectors: 3907029168
	Logical  Sector size:                   512 bytes
	Physical Sector size:                  4096 bytes
	Logical Sector-0 offset:                  0 bytes
	device size with M = 1024*1024:     1907729 MBytes
	device size with M = 1000*1000:     2000398 MBytes (2000 GB)
	cache/buffer size  = unknown
	Form Factor: 2.5 inch
	Nominal Media Rotation Rate: 7200
Capabilities:
	LBA, IORDY(can be disabled)
	Queue depth: 32
	Standby timer values: spec'd by Standard, no device specific minimum
	R/W multiple sector transfer: Max = 16	Current = ?
	Recommended acoustic management value: 254, current value: 0
	DMA: mdma0 mdma1 mdma2 udma0 udma1 udma2 udma3 udma4 udma5 *udma6
	     Cycle time: min=120ns recommended=120ns
	PIO: pio0 pio1 pio2 pio3 pio4
	     Cycle time: no flow control=120ns  IORDY flow control=120ns
```

Memory

```
> free -h
              total        used        free      shared  buff/cache   available
Mem:           125G        382M         15G         36M        109G        124G
Swap:          127G          4K        127G
```