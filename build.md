1. 下载源码

`merafour@TheTravels:~$ mkdir github

merafour@TheTravels:~$ cd github/

merafour@TheTravels:~/github$ git clone https://github.com/Merafour/Bootloader.git
Cloning into 'Bootloader'...
remote: Counting objects: 1320, done.
remote: Compressing objects: 100% (230/230), done.
remote: Total 1320 (delta 234), reused 230 (delta 115), pack-reused 967
Receiving objects: 100% (1320/1320), 546.37 KiB | 1024 bytes/s, done.
Resolving deltas: 100% (834/834), done.
Checking connectivity... done.
merafour@TheTravels:~/github$ cd Bootloader/
merafour@TheTravels:~/github/Bootloader$ ls
bl.c                        jig_px4fmu.cfg  libopencm3  main_k66.c   Makefile.k66    stm32f102.cfg  stm32f4x.cfg
bl.h                        kinetis         LICENSE.md  Makefile     px_mkfw.py      stm32f1.ld     stm32f7.ld
board_types.txt             kinetis.c       main_f1.c   Makefile.f1  px_uploader.py  stm32f1x.cfg   Tools
Bootloader.sublime-project  kinetis.h       main_f3.c   Makefile.f3  README.md       stm32f3.ld     uart.h
cdcacm.h                    kinetisk66.ld   main_f4.c   Makefile.f4  rules.mk        stm32f3x.cfg
hw_config.h                 lib             main_f7.c   Makefile.f7  stm32           stm32f4.ld
merafour@TheTravels:~/github/Bootloader$
`
