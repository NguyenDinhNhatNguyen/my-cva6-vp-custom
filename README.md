# Virtual platform RISC-V viết bằng SystemC

Một virtual platform nhỏ viết bằng SystemC/TLM-2.0. Lõi CPU là bộ mô phỏng tập lệnh RV32 của dự án [riscv-vp](https://github.com/agra-uni-bremen/riscv-vp), được bọc lại trong `cpu_models/riscv_vp`. Xung quanh lõi là các ngoại vi tự viết: RAM, UART, timer và một router chia địa chỉ. Firmware viết bằng C, biên dịch cho `rv32im_zicsr`, chạy trên platform này: Nó đọc tên người dùng nhập từ bàn phím qua UART, rồi bật timer để thử một lần ngắt ngoài.

Lưu ý: Tên repo có chữ CVA6 nhưng bản hiện tại không dùng lõi CVA6.

## Bản đồ địa chỉ

| Vùng | Địa chỉ | Thanh ghi |
|------|---------|-----------|
| RAM 2 MB | `0x80000000` - `0x801FFFFF` | |
| UART | `0x10000000` - `0x10000FFF` | dữ liệu ở `0x1000001C` |
| Timer | `0x10030000` - `0x10030FFF` | điều khiển ở `0x10030004`, giá trị so sánh ở `0x10030118` |

Timer bắt đầu đếm khi thanh ghi điều khiển bằng 1. Sau số nano giây ghi trong thanh ghi so sánh, timer bật đường ngắt. Đường này nối vào ngắt ngoài của CPU (mcause 11). Firmware xóa ngắt bằng cách ghi 0 vào thanh ghi điều khiển.

## Cấu trúc

- `main.cpp`: Nối CPU, router, RAM, UART, timer và chuyển terminal sang chế độ đọc từng phím.
- `hw/`: Các ngoại vi `simple_router.h`, `ram_target.h`, `uart_target.h`, `timer_target.h`.
- `cpu_models/`: Lớp bọc lõi riscv-vp và bộ nạp file ELF.
- `fw/`: Firmware `main.c` và linker script `link.ld`.
- `third_party/`: Mã nguồn riscv-vp và SystemC 2.3.4.

## Yêu cầu

Linux hoặc WSL, CMake, GCC/G++, Make, SystemC 2.3.4 và trình biên dịch chéo RISC-V:

```bash
sudo apt update && sudo apt install gcc-riscv64-unknown-elf
```

CMake tìm SystemC theo biến `SYSTEMC_HOME` hoặc trong `/usr/local/systemc-2.3.4`, `/usr/local/systemc`, `/opt/systemc`.

## Chạy

1. Biên dịch firmware:
   ```bash
   riscv64-unknown-elf-gcc -O2 -ffreestanding -nostdlib -march=rv32im_zicsr -mabi=ilp32 \
     -T fw/link.ld fw/main.c -o firmware.elf -Wl,--no-warn-rwx-segments
   ```
2. Build platform:
   ```bash
   mkdir -p build && cd build && cmake .. && make -j4 && cd ..
   ```
3. Chạy. Lệnh `stty` cho phép gõ từng phím mà không cần Enter, sau đó trả terminal về như cũ:
   ```bash
   stty -icanon -echo && ./my_vp.exe firmware.elf; stty sane
   ```

## Kết quả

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
