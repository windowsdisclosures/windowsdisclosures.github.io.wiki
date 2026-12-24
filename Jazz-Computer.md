The Jazz computer architecture is a motherboard and chipset design originally developed by [Microsoft](https://en.wikipedia.org/wiki/Microsoft) for use in developing [Windows NT](https://en.wikipedia.org/wiki/Windows_NT). The design was eventually used as the basis for most [MIPS](https://en.wikipedia.org/wiki/MIPS_architecture)-based Windows NT systems.[[citation needed ](https://en.wikipedia.org/wiki/Wikipedia:Citation_needed)]

Microsoft intended NT to be portable between various [microprocessor](https://en.wikipedia.org/wiki/Microprocessor) architectures so the MIPS [RISC](https://en.wikipedia.org/wiki/RISC) architecture was chosen for one of the first development platforms for the NT project in the late 1980s/early 1990s.[[specify](https://en.wikipedia.org/wiki/Wikipedia:Citing_sources)] However, around 1990, the existing MIPS-based systems (such as the [TURBOchannel](https://en.wikipedia.org/wiki/TURBOchannel)-equipped [DECstation](https://en.wikipedia.org/wiki/DECstation) or the [SGI Indigo](https://en.wikipedia.org/wiki/SGI_Indigo)) varied drastically from standard [Intel](https://en.wikipedia.org/wiki/Intel) [personal computers](https://en.wikipedia.org/wiki/Personal_computer) such as the [IBM AT](https://en.wikipedia.org/wiki/IBM_AT)—for example, neither used the [ISA](https://en.wikipedia.org/wiki/Industry_Standard_Architecture) bus so common in [Intel 386](https://en.wikipedia.org/wiki/Intel_80386)-class machines.

Microsoft decided to design their own MIPS-based hardware platform on which to develop NT, which resulted in the Jazz architecture. Later,[[when?](https://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style/Dates_and_numbers#Chronological_items)] Microsoft sold this architecture design to [MIPS Computer Systems, Inc.](https://en.wikipedia.org/wiki/MIPS_Technologies) where it became the [MIPS Magnum](https://en.wikipedia.org/wiki/MIPS_Magnum).
Architecture

The Jazz systems were designed to partially comply with the [Advanced RISC Computing](https://en.wikipedia.org/wiki/Advanced_RISC_Computing) (ARC) standard, and each used the [ARC firmware](https://en.wikipedia.org/wiki/ARC_firmware) to [boot](https://en.wikipedia.org/wiki/Booting) Windows NT.[[1]](https://en.wikipedia.org/wiki/Jazz_(computer)?fbclid=IwY2xjawWZqwNleHRuA2FlbQIxMQBwZG9mBXNydGMGYXBwX2lkEDIyMjAzOTE3ODgyMDA4OTIAAR_ECKICRUtO5nIcHm_zsPoSi06TaidmGgN6rdobtwc68ao4GF0cG5uP0mFK_A_aem_Fc8zEZ-M5iaqgHvYRrq55Q#cite_note-f124-1) Other [operating systems](https://en.wikipedia.org/wiki/Operating_system) were also ported to various Jazz implementations, such as [RISC/os](https://en.wikipedia.org/wiki/RISC/os) to the MIPS Magnum.

The Jazz architecture includes:[[citation needed ](https://en.wikipedia.org/wiki/Wikipedia:Citation_needed)]

    a MIPS [R4000](https://en.wikipedia.org/wiki/R4000)/[R4400](https://en.wikipedia.org/wiki/R4400) or compatible microprocessor
    an [EISA](https://en.wikipedia.org/wiki/Extended_Industry_Standard_Architecture) bus
    a [framebuffer](https://en.wikipedia.org/wiki/Framebuffer) for video output (the [G364 framebuffer](https://en.wikipedia.org/wiki/G364_framebuffer))
    [PS/2 connectors](https://en.wikipedia.org/wiki/PS/2_connector) for mouse and keyboard
    a floppy-disk controller
    onboard 16-bit sound system
    onboard [National Semiconductor](https://en.wikipedia.org/wiki/National_Semiconductor) [SONIC](https://en.wikipedia.org/wiki/SONIC_(Ethernet_controller)) Ethernet
    onboard [NCR 53C9x](https://en.wikipedia.org/wiki/NCR_53C9x) SCSI chipset for [hard disk](https://en.wikipedia.org/wiki/Hard_disk) and [CD-ROM](https://en.wikipedia.org/wiki/CD-ROM) interface
    standard IBM AT [serial](https://en.wikipedia.org/wiki/Serial_port) and [parallel ports](https://en.wikipedia.org/wiki/Parallel_port)
    IBM AT-style time-of-year clock

Systems

This design was simple enough and powerful enough that a majority of Windows NT-capable MIPS systems were based on modified versions of the Jazz architecture. Systems which were based on Jazz include the MIPS Magnum (R4000 PC-50 and SC-50 versions); [Acer PICA](https://en.wikipedia.org/wiki/Acer_PICA), which uses [S3](https://en.wikipedia.org/wiki/S3_Graphics) videocard; [Olivetti](https://en.wikipedia.org/wiki/Olivetti) M700, which has different video and sound system; and the [NEC RISCstation](https://en.wikipedia.org/wiki/NEC_RISCstation), which is Jazz with [PCI](https://en.wikipedia.org/wiki/Peripheral_Component_Interconnect).[[citation needed ](https://en.wikipedia.org/wiki/Wikipedia:Citation_needed)]

There were also some MIPS systems designed to run Windows NT and comply with the ARC standard, but nevertheless were not based on the Jazz platform, such as the [DeskStation Tyne](https://en.wikipedia.org/wiki/DeskStation_Tyne), NeTpower FASTseries Falcon, [ShaBLAMM! NiTro-VLB](https://en.wikipedia.org/wiki/ShaBLAMM!_NiTro-VLB), as well as the [Siemens-Nixdorf](https://en.wikipedia.org/wiki/Siemens-Nixdorf) RM-200, RM-300 and RM-400