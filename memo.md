# Windows
```
qemu-system-x86_64 -M q35,smm=on -smp 2 -m 8G /opt/vdisk/win11.qcow2 -net nic -net user,smb=/opt/share -enable-kvm
```

# MacOS
```
./OpenCore-Boot.sh
```