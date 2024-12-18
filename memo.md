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

sudo qemu-system-aarch64 -M virt -cpu cortex-a710 -m 2048 \
-kernel output/images/Image \
-device virtio-gpu \
-display gtk,show-cursor=on \
-append "root=/dev/vda console=ttyS0" \
-drive if=pflash,format=raw,file=efi.img,readonly=on \
-drive if=pflash,format=raw,file=varstore.img \
-drive file=./output/images/rootfs.ext2,if=virtio,format=raw \
-netdev tap,ifname=tap0,script=no,downscript=no,id=my_net_id \
-device driver=virtio-net,netdev=my_net_id \
-device qemu-xhci \
-serial stdio \
-device usb-mouse \
-device usb-kbd \
-device usb-tablet \
-vnc :0
```