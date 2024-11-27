# summary

This is local uart emulator for [Renesas RA2L1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ra2l1-48mhz-arm-cortex-m23-ultra-low-power-general-purpose-microcontroller).

An evaluation board (evk) or a counterpart UART device is not necessary.  
Everything can be completed with just a PC .

 By simply preparing a stub for reading and writing to /dev/ttyQEMU[0-9],  
it becomes possible to communicate with the counterpart via UART.


# requirement

|name | place |
|-|- |
|virtual tty driver | https://github.com/tyano463/cdev_ipc


# build

```
git clone --recursive --depth 1 -b renesas/ra2l1-local-uart https://github.com/tyano463/qemu
make -C qemu/hw/arm/gpio_gui_lib/
mkdir build_qemu
cd build_qemu
../qemu/configure --target-list="arm-softmmu" --enable-debug --disable-docs
make
```

# launch

Please specify the machine as ra2l1. Below is an example.

```
sudo ./qemu-system-arm -machine ra2l1 -cpu cortex-m33 -monitor stdio -kernel /home/tyano/workspace/key/inspect/Debug/inspect.elf -s -S | tee -a stdout.log
```

# qemu debug

It can be debugged by specifying --args.

```
sudo gdb ./qemu-system-arm --args -machine ra2l1 -cpu cortex-m33 -monitor stdio -kernel /home/tyano/workspace/key/inspect/Debug/inspect.elf -s -S
```

# app debug

Please prepare a version of Python that is compatible with arm-none-eabi-gdb.  
Below is an example.

```
PYTHONHOME=/home/tyano/.pyenv/versions/3.8.19 PYTHONPATH=/usr/bin/python3.8 arm-none-eabi-gdb Debug/inspect.elf -x .app-gdbinit
```