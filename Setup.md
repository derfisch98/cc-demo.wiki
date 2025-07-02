# AMD SEV Setup

## Prerequesites

- Some general Knowledge about Linux systems, especially QEMU/KVM
- A relatively modern CPU from the AMD EPYC family

> Note the processor generation on the model name:  
> "AMD EPYC 9004" => This is a 4th gen EPYC CPU  
> "AMD EPYC 7401p => This is a 1st gen EPYC CPU  
> Older generations support less of the SEV featureset, however for this experiment any CPU from at least gen1 should suffice  
> A CPU from the Ryzen Family or other do not have SEV support and will not work for this experiment.

## Firmware Setup

> Enter the Setup of your Server and enable the following flags  

- Advanced > AMD CBS > CPU Common Options > SMEE (Auto enabled on EPYC 1 and 2)
- Advanced >  AMD CBS > UMC Common Options > DDR Security > TSME (This one is optional and independent from SEV)
- Advanced > AMD CBS > CPU Common Options > SEV Control
- Advanced > AMD CBS > CPU Common Options > SEV-ES ASID Space Limit Control (Set this to manual)
- Advanced > AMD CBS > CPU Common Options > SEV-ES ASID Space Limit (Set this to auto)

## OS Setup

### Requirements

> We suggest using any relatively modern distribution of Linux. For plain SEV Support, AMD states that Linux kernels 4.16 and up are supported.  
> For SEV-ES Support, use at the very least Linux 5.11 and for SEV-SNP use Linux >=5.19
> The following instructions will be ran on an installation of Debian 12. Any other Distribution should work in similar fashion.

### Verifying that SEV support is enabled

```bash
# dmesg | grep -i sev
```

> This should output a message similar to this:

```
[CCP VALUE] SEV supported: <num> ASIDs
```

> If the message does not appear, append the following parameters to your kernel command line options, most commonly in your grub2 config:

```
kvm_amd.sev=1
```

> Update grub and reboot. Check if the message appears now.

### Setting up a VM with SEV

> create the file structure for the setup

```bash
# mkdir -p vm/firmware vm/fedora-secure
```

> Install QEMU, OVMF, and some tools

```bash
# apt install qemu-utils qemu-system-x86 cpio rpm2cpio wget gdb
```

> The OVMF images shipped in the Debian repos do not have SEV support enabled. OpenSUSE ships OVMF binaries with SEV support. Download the rpm package and extract it

```bash
vm/firmware $ wget https://ftp.lysator.liu.se/pub/opensuse/update/leap/15.6/sle/noarch/qemu-ovmf-x86_64-202308-150600.5.9.1.noarch.rpm
$ rpm2cpio qemu-ovmf-x86_64-202308-150600.5.9.1.noarch.rpm | cpio -idmv
```
> download the preconfigured disk image for fedora server

```bash
vm/fedora-secure $ wget https://download.fedoraproject.org/pub/fedora/linux/releases/42/Server/x86_64/images/Fedora-Server-Guest-Generic-42-1.1.x86_64.qcow2
```


> Now launch the VM with at least the following parameters.  
> point the first drive to an ISO image of your desired guest OS.
> Remember to point the third drive to your recently created image.  
> Note the last parameter. The value <code>cbitpos</code> is directly tied to your processor generation. 1st and 2nd gen EPYC CPUs have a cbit position of 47, while 3rd and 4th gen have a cbit position of 51.

```bash
$ qemu-system-x86_64 \
	-m 1024 \
	-enable-kvm \
	-cpu EPYC \
	-machine q35,memory-encryption=sev0 \
	-vga none \
	-nographic \
	-serial stdio \
	-boot d \
	-hda fedora-srv.qcow2 \
	-drive if=pflash,format=raw,unit=0,file=/root/vm/firmware/usr/share/qemu/ovmf-x86_64-sev.bin,readonly=on \
	-object sev-guest,id=sev0,cbitpos=47,reduced-phys-bits=1 \
	-monitor unix:/tmp/qmp-socket,server,nowait \
	-debugcon file:/root/vm/fedora-secure/qemu.log -global isa-debugcon.iobase=0x402
```

### Verifying that SEV is enabled on the Guest

> On the guest, run the following command:

```bash
# dmesg | grep -i sev
```

> This should output a message similar to this:

```
[0.150352] Memory Encryption Features active: SEV
```

> If this message appears, it means the VM is running with encrypted memory enabled.

