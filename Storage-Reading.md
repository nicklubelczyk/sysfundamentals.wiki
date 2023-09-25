Hard drives are popular devices for storing data.

Hard drives come in different physical sizes (form factors). For desktop and small server models, 5.25-inch (not very popular) and 3.5-inch drives are available.

Traditional mechanical hard drives are magnetic hard drives

Data is written by using electromagnetism

Magnetic hard drives typically have two motors—one to turn the platters and one to move the read/write heads.

The faster the drive RPM, the faster the transfer rate and generally an increased cost.

If a read/write head touches the platter, a head crash occurs. 

MTBF - the average number of hours before a drive is likely to fail.

The magnetic hard drive surface is metallic and has concentric circles, each of which is called a track.

A track is a single circle on one platter.

Each track is separated into sectors, with the circle divided into smaller pieces.

SSDs are storage devices that use DRAM (older ones) or nonvolatile flash memory (newer ones) technologies instead of hard drive technologies.

SSDs typically use flash memory and can therefore be low heat producing, reliable, quiet, secure, long-lasting, and fast.

Write amplification is the minimum amount of memory storage space affected by a write request.

Wear leveling is a technique used to erase and write data using all of the memory blocks instead of the same memory blocks repeatedly.

NAND flash memory retains data even when the device is powered off.

SLCs store 1 bit in each memory cell and last longer than MLCs, but they are more expensive.

MLCs store more than 1 bit in each memory cell and are cheaper to manufacture, but they have slower transfer speeds.

As with flash drives, each memory block of an SSD has a finite number of reads and writes.

A hybrid SSD or solid state hybrid drive (SSHD) provides a combination of mechanical and flash technologies.

The flash memory in an SSHD typically contains the most frequently used data that would be sent to the host interface.

A hard drive system must have a set of rules to operate

IDE (Integrated Drive Electronics) - An interface that evolved into the ATA (now PATA) standard that supports internal storage devices.

EIDE (Enhanced Integrated Drive Electronics) - Signifies two IDE connectors (four devices) and support of the ATAPI standard.

IDE is the most common in home and office computers. SCSI is more commonly found in network servers.

When multiple devices share the same bus, they have to wait their turn to access the bus and there are configuration issues with which to contend.

A serial architecture is a point-to-point bus where each device has a single connection back to the controller.

IDE is not only for traditional mechanical hard drives but for other internal devices, such as tape, Zip, and optical drives.

SATA is a point-to-point interface, each device connects to the host through a dedicated link (unlike the traditional parallel IDE where two devices share the host link), and each device has the entire interface bandwidth. SATA uses a smaller, 7-pin cable that is more like a network cable than the traditional IDE ribbon cable.

eSATA provides external device connectivity using the SATA standard.

A PATA cable allows two storage devices to connect to a single motherboard connector.

A hard drive is configured through the system BIOS/UEFI Setup program.

Partitioning a hard drive allows a drive letter to be assigned to one or more parts of the hard drive.

NTFS supports disk quotas, which means that individual users can be limited on the amount of hard drive space.

The primary partition on the first detected hard drive is assigned the drive letter C:.

An extended partition allows a drive to be further divided into logical drives

The first hard drive in a computer system must have a primary partition, but it does not require an extended partition.

If the drive has an extended partition, it can be further subdivided or split into logical drives that appear as separate hard drives to the computer system.

The partition table is part of the master boot record (MBR) that contains a program that reads the partition table, looks for the primary partition marked as active, and goes to that partition to boot the system.

system partition is the partition on the hard drive that holds the hardware-specific files needed to load the operating system.

boot partition is the partition on the hard drive that contains the operating system.

The Host Protected Area (HPA) is a hidden area of the hard drive used to hold a copy of the operating system; sometimes installed applications use the HPA when the operating system becomes so corrupt that a re-installation is necessary.

A drive array is the use of two or more hard drives configured for speed, redundancy, or both
