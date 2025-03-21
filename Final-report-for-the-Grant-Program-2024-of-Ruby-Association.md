## Summary
|State|Item|
|-----|----|
|✓(partly)|Cross-compilation for Raspberry Pi Pico 2 with basic peripheral I/O support|
|✓|STDIO support|
|✓|FAT filesystem support|
|✓|Multi-tasking support like mruby/c's rrt0|
|✓|R2P2 (MicroRuby version)|
|✕|PRK Firmware (MicroRuby version)|
|✕|eval support|

## Author

HASUMI Hitoshi https://hasumikin.com/about

## Submit date

March 21th, 2025

## Code

For mruby/mruby: https://github.com/hasumikin/mruby/compare/master...hasumikin:mruby:microruby

For picoruby/picoruby: https://github.com/picoruby/picoruby/compare/master...picoruby:picoruby:microruby

(They are not merged yet)
 
## Details

### STDIO support
- Achieved. As the capture of R2P2 (below), it works

### FAT filesystem support
- Achieved as well

### Multi-tasking support like mruby/c's rrt0
- Basically achieved
- Preemptive task scheduler, ported from rrt0.c of mruby/c, works with mruby VM loop
- It looks that flaky fault sometimes happens. Still under investigation

### R2P2 (MicroRuby version)
- Working. IRB, too
<img src="https://github.com/user-attachments/assets/d01b7fad-fbfa-4d11-a68f-57ce169fe9d5" width="400">

### PRK Firmware (MicroRuby version)
- Not yet

### eval support
- Not yet

## Wrap-up the project

I tried to use [mruby/c's alloc.c](https://github.com/mrubyc/mrubyc/blob/master/src/alloc.c) and [mattconte/tlsf](https://github.com/mattconte/tlsf) as an alternative allocator to libc malloc because they are able to summarize the allocation.
However, they don't work with mruby in Raspberry Pi Pico (Pico 2) for some reason.

Nevertheless, I would say MicroRuby is successful because R2P2 for Raspberry Pi Pico, 264 KB of RAM, can be initiated. With Pico 2, 520 KB, it should run along with enough margin.

### Appendix: Measuring memory usage on Linux

Because tlsf memory allocator works with mruby only on Linux [^1], we can see the memory usage of MicroRuby:

[^1]: mruby/c's allocator doesn't work with mruby even on Linux

<img src="https://github.com/user-attachments/assets/35df53fe-c15b-4428-9c91-7e990b5bbb36" width="400">

Just after initialization, R2P2 `free` command shows the memory usage statistics and `ObjectSpace.count_objects`.
It reports that peak memory usage is 171840 (168 KB) including free 1240 RVALUEs of space (6 words * 8 bytes * 1240 ~= 59 KB) which means MicroRuby can run within 170 KB of RAM in 64-bit architecture.
This also indicates MicroRuby is eligible to run on Raspberry Pi Pico.

As of now, there are some buggy behaviors like memory leak due to my implementation.
I will continue to fix them as well as to implement remaining features such as peripheral I/O and PRK Firmware.

I would like to express my sincere gratitude to Ruby Association and Matz for their generous support, which made this project possible.