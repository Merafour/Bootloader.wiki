工具链：gcc-arm-none-eabi
其他工具：git

1. 下载源码

`merafour@TheTravels:~$ mkdir github`

`merafour@TheTravels:~$ cd github/`

`merafour@TheTravels:~/github$ git clone https://github.com/Merafour/Bootloader.git`
`Cloning into 'Bootloader'...`
`remote: Counting objects: 1320, done.`
`remote: Compressing objects: 100% (230/230), done.`
`remote: Total 1320 (delta 234), reused 230 (delta 115), pack-reused 967`
`Receiving objects: 100% (1320/1320), 546.37 KiB | 1024 bytes/s, done.`
`Resolving deltas: 100% (834/834), done.`
`Checking connectivity... done.`
`merafour@TheTravels:~/github$ cd Bootloader/`
`merafour@TheTravels:~/github/Bootloader$ ls`
`bl.c                        jig_px4fmu.cfg  libopencm3  main_k66.c   Makefile.k66    stm32f102.cfg  stm32f4x.cfg`
`bl.h                        kinetis         LICENSE.md  Makefile     px_mkfw.py      stm32f1.ld     stm32f7.ld`
`board_types.txt             kinetis.c       main_f1.c   Makefile.f1  px_uploader.py  stm32f1x.cfg   Tools`
`Bootloader.sublime-project  kinetis.h       main_f3.c   Makefile.f3  README.md       stm32f3.ld     uart.h`
`cdcacm.h                    kinetisk66.ld   main_f4.c   Makefile.f4  rules.mk        stm32f3x.cfg`
`hw_config.h                 lib             main_f7.c   Makefile.f7  stm32           stm32f4.ld`
`merafour@TheTravels:~/github/Bootloader$`

此时我们发现并没有 USBS的代码(USBS单独目录存放)，这个是因为我们处于 master。

``merafour@TheTravels:~/github/Bootloader$ git branch -a``
``* master``
  ``remotes/origin/HEAD -> origin/master``
  ``remotes/origin/USBS``
  ``remotes/origin/master``
  ``remotes/origin/master_auav_x3``
  ``remotes/origin/master_auavx2_1``
  ``remotes/origin/master_kinetis``
  ``remotes/origin/master_libopencm3_update``
  ``remotes/origin/master_sans_mavstation``
  ``remotes/origin/master_uart_on_multiple_ports``
  ``remotes/origin/master_v5-telem2-2Mbps``
  ``remotes/origin/master_vbus_conf``
  ``remotes/origin/pr-itcm_hacks``
  ``remotes/origin/stylefix``
``merafour@TheTravels:~/github/Bootloader$`由于尚未合并到 master的缘故，需要手动切换到 USBS分支：`

`merafour@TheTravels:~/github/Bootloader$ git checkout USBS_20180831`
`Note: checking out 'USBS_20180831'.`

`You are in 'detached HEAD' state. You can look around, make experimental`
`changes and commit them, and you can discard any commits you make in this`
`state without impacting any branches by performing another checkout.`

`If you want to create a new branch to retain commits you create, you may`
`do so (now or later) by using -b with the checkout command again. Example:`

  `git checkout -b <new-branch-name>`

`HEAD is now at 59b7b52... USBS V3.0.0`
`merafour@TheTravels:~/github/Bootloader$ ls`
`bl.c                        hw_config.h     main_f1.c  Makefile.f1  px_uploader.py  stm32f1x.cfg  stm32f7.ld`
`bl.h                        Images          main_f3.c  Makefile.f3  README.md       stm32f3.ld    Tools`
`Bootloader.sublime-project  jig_px4fmu.cfg  main_f4.c  Makefile.f4  rules.mk        stm32f3x.cfg  uart.h`
`cdcacm.c                    libopencm3      main_f7.c  Makefile.f7  stm32f102.cfg   stm32f4.ld    usart.c`
`cdcacm.h                    LICENSE.md      Makefile   px_mkfw.py   stm32f1.ld      stm32f4x.cfg  USBS`
`merafour@TheTravels:~/github/Bootloader$`

此时我们就可以看到 USBS目录了。之所以切换到 USBS_20180831是因为在这之后为了合并到 master做了一些改动，所以建议切换到这一版本。之后在执行：

`merafour@TheTravels:~/github/Bootloader$ git submodule init`
`Submodule 'libopencm3' (https://github.com/libopencm3/libopencm3.git) registered for path 'libopencm3'`
`merafour@TheTravels:~/github/Bootloader$ git submodule update`

你就把代码全部下载到你的本地了，如果你的环境已经配置好了你就可以开始编译代码了。

2. 编译

编译只需在 bootloader 的主目录执行make即可，前提是你的环境已经安装好，Linux的话 make通常都是有的，但是工具链可能需要安装。工具链未安装的请执行：`sudo apt-get install gcc-arm-none-eabi`进行安装。
但是编译的时候你可能会看到如下信息：

`/home/ocean/github/Bootloader//Tools/px_mkfw.py --prototype /home/ocean/github/Bootloader/Images//px4fmu-v4.prototype --git_identity /home/ocean/github/Bootloader/ --image build/usbs_f4_bl_update/usbs_f4_bl_update.bin > build/bl/usbs_f4_bl_update.px4
/bin/sh: 1: /home/ocean/github/Bootloader//Tools/px_mkfw.py: Permission denied
Makefile:139: recipe for target 'usbs_f4_bl_update' failed
make: *** [usbs_f4_bl_update] Error 126`

编译出错了，是权限问题：

`ocean@TheTravels:~/github/Bootloader$ ls -lh Tools/px_mkfw.py`
`-rw-rw-rw- 1 ocean ocean 4.8K Sep  8 17:04 Tools/px_mkfw.py`

我们看到确实是没有可执行权限，所以：

`ocean@TheTravels:~/github/Bootloader$ chmod +x ./Tools/px_mkfw.py`

我们添加一个可执行权限，然后make，最后会看到：

`   text    data     bss     dec     hex filename`
  `11980      60    8884   20924    51bc build/music_play_12Kbl/music_play_12Kbl.elf`
  `11980      60    8884   20924    51bc build/music_play_16Kbl/music_play_16Kbl.elf`
  `11980      60    8884   20924    51bc build/music_play_bl/music_play_bl.elf`
  `14032      16   16384   30432    76e0 build/music_play_bl_update/music_play_bl_update.elf`
  `14808      52   19380   34240    85c0 build/music_play_bl_update_enc/music_play_bl_update_enc.elf`
  `10648     108    2220   12976    32b0 build/px4fmu_bl/px4fmu_bl.elf`
  `10748     108    2220   13076    3314 build/px4fmuv2_bl/px4fmuv2_bl.elf`
  `10780     108    2220   13108    3334 build/px4fmuv4_bl/px4fmuv4_bl.elf`
   `4068      48    1832    5948    173c build/px4io_bl/px4io_bl.elf`
  `11980      60    8884   20924    51bc build/usbs_f1_bl/usbs_f1_bl.elf`
  `14032      16   16384   30432    76e0 build/usbs_f1_bl_update/usbs_f1_bl_update.elf`
  `14808      52   19380   34240    85c0 build/usbs_f1_bl_update_enc/usbs_f1_bl_update_enc.elf`
  `13376       0   21164   34540    86ec build/usbs_f4_bl/usbs_f4_bl.elf`
  `18816       0   16384   35200    8980 build/usbs_f4_bl_update/usbs_f4_bl_update.elf`
  `13368       0   21164   34532    86e4 build/usbs_px4fmuv4_bl/usbs_px4fmuv4_bl.elf`
  `18800       0   16384   35184    8970 build/usbs_px4fmuv4_bl_update/usbs_px4fmuv4_bl_update.elf`
   `4068      48    1832    5948    173c build/usbs_px4io_bl/usbs_px4io_bl.elf`

这些都是已经移植好可以直接使用的 bootloader。我们也可以看到：

`ocean@TheTravels:~/github/Bootloader$ ls -lh build/bl/`
`total 340K`
`-rwxrwxrwx 1 ocean ocean  12K Sep  9 02:44 music_play_12Kbl_08000000.bin`
`-rwxrwxrwx 1 ocean ocean  16K Sep  9 02:44 music_play_16Kbl_08000000.bin`
`-rwxrwxrwx 1 ocean ocean  12K Sep  9 02:44 music_play_bl_08000000.bin`
`-rwxrwxrwx 1 ocean ocean  14K Sep  9 02:44 music_play_bl_update_08003000.bin`
`-rwxrwxrwx 1 ocean ocean  15K Sep  9 02:44 music_play_bl_update_enc_08003000.bin`
`-rw-rw-rw- 1 ocean ocean  13K Sep  9 02:44 music_play_bl_update_enc.px4`
`-rw-rw-rw- 1 ocean ocean  13K Sep  9 02:44 music_play_bl_update.px4`
`-rwxrwxrwx 1 ocean ocean  12K Sep  9 02:44 usbs_f1_bl_08000000.bin`
`-rwxrwxrwx 1 ocean ocean  14K Sep  9 02:44 usbs_f1_bl_update_08003000.bin`
`-rwxrwxrwx 1 ocean ocean  15K Sep  9 02:44 usbs_f1_bl_update_enc_08003000.bin`
`-rw-rw-rw- 1 ocean ocean  13K Sep  9 02:44 usbs_f1_bl_update_enc.px4`
`-rw-rw-rw- 1 ocean ocean  13K Sep  9 02:44 usbs_f1_bl_update.px4`
`-rwxrwxrwx 1 ocean ocean  16K Sep  9 02:44 usbs_f4_bl_08000000.bin`
`-rwxrwxrwx 1 ocean ocean  19K Sep  9 02:44 usbs_f4_bl_update_08004000.bin`
`-rw-rw-rw- 1 ocean ocean  14K Sep  9 02:44 usbs_f4_bl_update.px4`
`-rwxrwxrwx 1 ocean ocean  16K Sep  9 02:44 usbs_px4fmuv4_bl_08000000.bin`
`-rwxrwxrwx 1 ocean ocean  19K Sep  9 02:44 usbs_px4fmuv4_bl_update_08004000.bin`
`-rw-rw-rw- 1 ocean ocean  14K Sep  9 02:44 usbs_px4fmuv4_bl_update.px4`
`-rwxrwxrwx 1 ocean ocean 4.1K Sep  9 02:44 usbs_px4io_bl_08000000.bin`

通过 bin文件后面的烧录地址我们可以判断该程序是 bootloader还是用来升级 bootloader的 app，其实根据命名中的 _update也是可以判断的，在移植到你们自己的平台的时候也建议这样做。然后就是 px4文件，也是用来升级 bootloader用的，它可以通过 APM地面站进行烧录，就如同给 APM飞控刷固件一样，然后重新上电(APM地面站会发送reboot指令进行重启)等待芯片执行刚刚刷好的程序就可以更新 bootloader了。另外更新 bootloader的 app可选择对原来的 bootloader加密进行校验，以确保只对自己的设备进行更新确保自己的代码安全。




