Installing CounterArch on Arch Linux is actually pretty simple.

# Clone the repository recursively:

```bash
git clone --recurse-submodules https://github.com/BlackFloyd/CounterArch
```

# Execute the build script:
```bash
cd CounterArch
./build.sh
```
The script will prompt for some decisions and will present you the nconfig menu for the linux kernel. After everything is set, it will compile and install the linux kernel. It is recommended to set some string to be appended to the kernel version in the nconfig menu. This way the kernel version will be clearly distinguishable from any "stock" kernel.

# Reconfigure your bootloader
The bootloader needs to be aware of the new kernel's presence. Grub can automatically detect the new kernel and update its configuration. You can trigger this using
```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

# Reboot
Seriously. I highly recommend rebooting right after the new kernel has been installed. When you run the build script again before booting into the new kernel, the build script is unable to read the latest build version from your system. This might result in kernel modules not being rebuild correctly. So just reboot. KTHXBYE