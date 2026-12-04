# RISC-V Virtual Platform in SystemC

A small virtual platform written in SystemC/TLM-2.0. The CPU is the RV32 instruction set simulator from [riscv-vp](https://github.com/agra-uni-bremen/riscv-vp), wrapped in `cpu_models/riscv_vp`. Around it are peripherals I wrote myself: RAM, UART, a timer and an address router. A C firmware, compiled for `rv32im_zicsr`, runs on the platform: It reads the user's name typed on the keyboard through the UART, then starts the timer to test one external interrupt.

Note: The repo name says CVA6, but the current version does not use the CVA6 core.

## Memory map

| Region | Address | Registers |
|--------|---------|-----------|
| RAM 2 MB | `0x80000000` - `0x801FFFFF` | |
| UART | `0x10000000` - `0x10000FFF` | data at `0x1000001C` |
| Timer | `0x10030000` - `0x10030FFF` | control at `0x10030004`, compare value at `0x10030118` |

The timer starts counting when the control register is 1. After the number of nanoseconds written in the compare register, it raises its interrupt line. That line is connected to the CPU's external interrupt (mcause 11). The firmware clears the interrupt by writing 0 to the control register.

## Files

- `main.cpp`: Connects the CPU, router, RAM, UART and timer, and switches the terminal to read one key at a time.
- `hw/`: Peripherals `simple_router.h`, `ram_target.h`, `uart_target.h`, `timer_target.h`.
- `cpu_models/`: The riscv-vp core wrapper and the ELF loader.
- `fw/`: Firmware `main.c` and linker script `link.ld`.
- `third_party/`: riscv-vp and SystemC 2.3.4 sources.

## Requirements

Linux or WSL, CMake, GCC/G++, Make, SystemC 2.3.4 and a RISC-V cross compiler:

```bash
sudo apt update && sudo apt install gcc-riscv64-unknown-elf
```

CMake looks for SystemC in `SYSTEMC_HOME`, or in `/usr/local/systemc-2.3.4`, `/usr/local/systemc`, `/opt/systemc`.

## Running

1. Build the firmware:
   ```bash
   riscv64-unknown-elf-gcc -O2 -ffreestanding -nostdlib -march=rv32im_zicsr -mabi=ilp32 \
     -T fw/link.ld fw/main.c -o firmware.elf -Wl,--no-warn-rwx-segments
   ```
2. Build the platform:
   ```bash
   mkdir -p build && cd build && cmake .. && make -j4 && cd ..
   ```
3. Run it. `stty` lets you type one key at a time without Enter, then puts the terminal back:
   ```bash
   stty -icanon -echo && ./my_vp.exe firmware.elf; stty sane
   ```

## Output

The firmware prints its messages in Vietnamese ("please enter your name", "hello", "starting the timer interrupt test", "CPU received the timer interrupt").

```text
        SystemC 2.3.4-Accellera --- Sep 26 2026 02:33:29
        Copyright (c) 1996-2022 by all Contributors,
        ALL RIGHTS RESERVED
Starting simulation...

===========================================
  FIRMWARE TEST: UART (IO) + TIMER (IRQ)
===========================================

>> Vui lòng nhập tên của bạn: Nguyên

Xin chào, Nguyên

Kích hoạt Timer test ngắt 1 lần...


>>> [IRQ] CPU nhận được ngắt từ Timer Hardware! <<<
>> Hệ thống đã xử lý xong ngắt.
```
