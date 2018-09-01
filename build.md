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



