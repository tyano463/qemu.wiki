# Windows
```
qemu-system-x86_64 -M q35,smm=on -smp 2 -m 8G /opt/vdisk/win11.qcow2 -net nic -net user,smb=/opt/share -enable-kvm
```

# MacOS
```
./OpenCore-Boot.sh
```

# Linux(made by buildroot:aarch64)
```
truncate -s 64m varstore.img
truncate -s 64m efi.img
dd if=/usr/share/edk2/aarch64/QEMU_EFI.fd of=efi.img conv=notrunc

sudo qemu-system-aarch64 -cpu cortex-a710 -M virt -m 2048 \
-device virtio-blk-device,drive=hd0 \
-device virtio-gpu-gl-pci \
-display gtk,gl=on \
-drive if=pflash,format=raw,file=efi.img,readonly=on \
-drive if=pflash,format=raw,file=varstore.img \
-drive if=none,file=/opt/vdisk/Fedora-Xfce-41-1.4.aarch64.raw,format=raw,id=hd0 \
-device virtio-mouse-pci \
-device virtio-keyboard-pci \
-netdev tap,ifname=tap0,script=no,downscript=no,id=my_net_id \
-device driver=virtio-net,netdev=my_net_id \
-device qemu-xhci \
-serial stdio \
-vnc :0
```