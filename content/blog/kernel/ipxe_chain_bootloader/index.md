+++
title = "iPXE chains bootloader"
date = "2026-01-10"
+++

# iPXE chains bootloader


## Embedded iPXE on NIC

* iPXE binary is burn into ROM inside Network card.
* Computer's BIOS can fetchs iPXE from NIC and execute the binary.

    ![](images/embedded_ipxe.drawio.svg)


## Chainload procedure

* BIOS fetchs iPXE from NIC.
* BIOS handover control and run iPXE.
* iPXE must fetch either an OS image or another bootloader.
    1. Fetch an OS          -> start this OS.
    2. Fetch a bootloader   -> this is called chain load.

    ![](images/chainload_ipxe.drawio.svg)
