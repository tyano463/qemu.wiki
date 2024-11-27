Welcome to the qemu wiki!


# build
```
git clone --recursive --depth 1 -b renesas/ra2l1-local-uart https://github.com/tyano463/qemu
mkdir build_qemu
cd build_qemu
../qemu/configure --target-list="arm-softmmu" --enable-debug --disable-docs
make
```

# launch
```
sudo ./qemu-system-arm -machine ra2l1 -cpu cortex-m33 -monitor stdio -kernel /home/tyano/workspace/key/inspect/Debug/inspect.elf -s -S | tee -a stdout.log
```

# qemu debug
```
sudo gdb ./qemu-system-arm --args -machine ra2l1 -cpu cortex-m33 -monitor stdio -kernel /home/tyano/workspace/key/inspect/Debug/inspect.elf -s -S
```

# app debug
```
PYTHONHOME=/home/tyano/.pyenv/versions/3.8.19 PYTHONPATH=/usr/bin/python3.8 arm-none-eabi-gdb Debug/inspect.elf -x .app-gdbinit
```