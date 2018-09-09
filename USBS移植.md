# 1.硬件配置

硬件配置信息在 core目录下的 hw_config.h文件中，如：

`#elif  defined(TARGET_HW_MUSIC_PLAY)  || defined(TARGET_HW_MUSIC_PLAY12K) || defined(TARGET_HW_MUSIC_PLAY16K)`

`#if defined(TARGET_HW_MUSIC_PLAY16K)`

`# define APP_LOAD_ADDRESS               0x08004000  // 16K`

`#else`

`//# define APP_LOAD_ADDRESS               0x08001000`

`# define APP_LOAD_ADDRESS               0x08003000  // 12K`

`#endif`

`//# define APP_SIZE_MAX                   0xf000`

`# define APP_SIZE_MAX                   0xD000`

`# define BOOTLOADER_DELAY               5000`


`# define BOARD_PIO`

`# define INTERFACE_USB                	1`

`# define INTERFACE_USART                1`

`# define USBDEVICESTRING                "MusicPlay BL v1.x"`

`# define USBPRODUCTID                   0x5740`

`# define USBVENDORID                    0x0483`

`#define HW_BOARD_REV					HW_BOARD_MUSIC_PLAY`

`#define BL_REVR							_BL_REVR`

`#define BL_REVX							_BL_REVX`

`#define BL_REVY							_BL_REVY`

`#define HW_NAME							HW_NAME_MUSIC_PLAY`

`# define OSC_FREQ                       24`

`# define BOARD_PIN_LED_ACTIVITY         GPIO13`

`# define BOARD_PIN_LED_BOOTLOADER       GPIO13`

`# define BOARD_PORT_LEDS                GPIOC`

`# define BOARD_CLOCK_LEDS_REGISTER      RCC_APB2ENR`

`# define BOARD_CLOCK_LEDS               RCC_APB2ENR_IOPCEN`

`# define BOARD_LED_ON                   gpio_clear`

`# define BOARD_LED_OFF                  gpio_set`

`# define BOARD_USART                    USART2`

`# define BOARD_USART_CLOCK_REGISTER     RCC_APB1ENR`

`# define BOARD_USART_CLOCK_BIT          RCC_APB1ENR_USART2EN`

`# define BOARD_PORT_USART               GPIOA`

`# define BOARD_PIN_TX                   GPIO_USART2_TX`

`# define BOARD_PIN_RX                   GPIO_USART2_RX`

`# define BOARD_USART_PIN_CLOCK_REGISTER RCC_APB2ENR`

`# define BOARD_USART_PIN_CLOCK_BIT      RCC_APB2ENR_IOPAEN`

`/*`

`# define BOARD_FORCE_BL_PIN             GPIO5`

`# define BOARD_FORCE_BL_PORT            GPIOB`

`# define BOARD_FORCE_BL_CLOCK_REGISTER  RCC_APB2ENR`

`# define BOARD_FORCE_BL_CLOCK_BIT       RCC_APB2ENR_IOPBEN`

`# define BOARD_FORCE_BL_PULL            GPIO_CNF_INPUT_FLOAT // depend on external pull`

`# define BOARD_FORCE_BL_VALUE           BOARD_FORCE_BL_PIN`

`*/`

`# define BOARD_FLASH_SECTORS            52`

`# define BOARD_TYPE                     10`

`# define FLASH_SECTOR_SIZE              0x400`

`# define USBMFGSTRING                   "QiCC"`


这部分为 F1的硬件配置，在移植 F1芯片的时候以此作为参考，由于 F1在大于 128K容量时扇区为 2K，因此移植的时候需要相应修改 BOARD_FLASH_SECTORS 与 FLASH_SECTOR_SIZE 。

`#elif  defined(TARGET_HW_USBS_FMU_V4)`

`# define APP_LOAD_ADDRESS               0x08004000`

`# define BOOTLOADER_DELAY               5000`


`# define BOARD_FMUV2`

`# define INTERFACE_USB                  1`

`# define INTERFACE_USART                1`

`# define USBDEVICESTRING                "PX4 BL FMU v4.x"`

`# define USBPRODUCTID                   0x0012`

`# define BOOT_DELAY_ADDRESS             0x000001a0`

`#define HW_BOARD_REV					HW_BOARD_DEFAULT`

`#define BL_REVR							_BL_REVR`

`#define BL_REVX							_BL_REVX`

`#define BL_REVY							_BL_REVY`

`#define HW_NAME							HW_NAME_DEFAULT`

`# define BOARD_TYPE                     11`

`# define _FLASH_KBYTES                  (*(uint16_t *)0x1fff7a22)`

`# define BOARD_FLASH_SECTORS            ((_FLASH_KBYTES == 0x400) ? 11 : 23)`

`# define BOARD_FLASH_SIZE               (_FLASH_KBYTES * 1024)`

`# define OSC_FREQ                       24`

`# define BOARD_PIN_LED_ACTIVITY         GPIO4`

`# define BOARD_PIN_LED_BOOTLOADER       GPIO4`

`# define BOARD_PORT_LEDS                GPIOA`

`# define BOARD_CLOCK_LEDS               RCC_AHB1ENR_IOPAEN`

`# define BOARD_LED_ON                   gpio_clear`

`# define BOARD_LED_OFF                  gpio_set`

`//# define BOARD_LED_ON                   gpio_set`

`//# define BOARD_LED_OFF                  gpio_clear`

`# define BOARD_USART                    USART2`

`# define BOARD_USART_CLOCK_REGISTER     RCC_APB1ENR`

`# define BOARD_USART_CLOCK_BIT          RCC_APB1ENR_USART2EN`

`# define BOARD_PORT_USART               GPIOA`

`# define BOARD_PORT_USART_AF            GPIO_AF7`

`# define BOARD_PIN_TX                   GPIO2`

`# define BOARD_PIN_RX                   GPIO3`

`# define BOARD_USART_PIN_CLOCK_REGISTER RCC_AHB1ENR`

`# define BOARD_USART_PIN_CLOCK_BIT      RCC_AHB1ENR_IOPAEN`

`# define SERIAL_BREAK_DETECT_DISABLED   1`


这部分为 F4的配置，移植 F4的时候以此作为参考。最少的移植便是修改 LED配置管脚，然后就是 UART和 APP引导地址， app引导地址根据实际需要修改。晶振使用的是内振，这个大家可以查看相应的代码。另外，F1使用 USB虚拟串口连接电脑时我将 USB的 PID与 VID改成了 ST示例代码中的 PID与 VID，这个是考虑到以前 px4的驱动安装经常会失败，改了之后可以直接使用 ST的串口驱动，不过在 Win似乎不存在驱动安装的问题，出问题的口是精简版 Windows系统。

# 2. Makefile

在 Makefile中要添加的你板子的编译规则，F1请参考：
`	usbs_f1_bl \`

	`usbs_f1_bl_update \`

	`usbs_f1_bl_update_enc \`
这三个目标：

`usbs_f1_bl: $(MAKEFILE_LIST) $(LIBOPENCM3)`

	`@mkdir -p build/bl`

	`@mkdir -p build/$@/$(USBS_SRC)`

	`@rm -rf $(USBS_SRC)`

	`@cp -a USBS/$@ $(USBS_SRC)`

	`@cp -a USBS/core/* $(USBS_SRC)/`

	`${MAKE} ${MKFLAGS} -f  USBS/$@/Makefile.f1 TARGET_HW=MUSIC_PLAY LINKER_FILE=USBS/$@/stm32f1.ld TARGET_FILE_NAME=$@ USBS_SRC_DIR=$(USBS_SRC)`

	`@cp build/$@/$@.bin build/bl/$@_08000000.bin`

	`@rm -rf $(USBS_SRC)`

`usbs_f1_bl_update: usbs_f1_bl $(MAKEFILE_LIST) $(LIBOPENCM3)`

	`@mkdir -p build/bl`

	`@rm -rf build/bl/*.data`

	`@cp build/$</$<.bin build/bl/usbs_bl.data`

	`@mkdir -p build/$@/$(USBS_SRC)`

	`@rm -rf $(USBS_SRC)`

	`@cp -a USBS/$@ $(USBS_SRC)`

	`@cp -a USBS/core/* $(USBS_SRC)/`

	`@cp -a USBS/update/* $(USBS_SRC)/`

	`${MAKE} ${MKFLAGS} -f  USBS/$@/Makefile.f1 TARGET_HW=MUSIC_PLAY LINKER_FILE=USBS/$@/stm32f1.ld TARGET_FILE_NAME=$@ USBS_SRC_DIR=$(USBS_SRC)`

	`$(px4_dir)//Tools/px_mkfw.py --prototype $(px4_dir)/Images//px4fmu-v4.prototype --git_identity $(px4_dir)/ --image build/$@/$@.bin > build/bl/$@.px4`

	`@cp build/$@/$@.bin build/bl/$@_08003000.bin`

	`@rm -rf $(USBS_SRC)`

	`@rm -rf build/bl/*.data`

`usbs_f1_bl_update_enc: usbs_f1_bl $(MAKEFILE_LIST) $(LIBOPENCM3)`

	`@mkdir -p build/bl`

	`@rm -rf build/bl/*.data`

	`@cp build/$</$<.bin build/bl/usbs_bl.data`

	`@mkdir -p build/$@/$(USBS_SRC)`

	`@rm -rf $(USBS_SRC)`

	`@cp -a USBS/$@ $(USBS_SRC)`

	`@cp -a USBS/core/* $(USBS_SRC)/`

	`@cp -a USBS/update/* $(USBS_SRC)/`

	`${MAKE} ${MKFLAGS} -f  USBS/$@/Makefile.f1 TARGET_HW=MUSIC_PLAY LINKER_FILE=USBS/$@/stm32f1.ld TARGET_FILE_NAME=$@ USBS_SRC_DIR=$(USBS_SRC)`

	`$(px4_dir)//Tools/px_mkfw.py --prototype $(px4_dir)/Images//px4fmu-v4.prototype --git_identity $(px4_dir)/ --image build/$@/$@.bin > build/bl/$@.px4`

	`@cp build/$@/$@.bin build/bl/$@_08003000.bin`

	`@rm -rf $(USBS_SRC)`

	`@rm -rf build/bl/*.data`

为了避免移植的麻烦，这里尽可能的使用了 Makefile的自动变量，移植的时候只需修改 usbs_f1即可，如你的板子叫做 `f1new`那么上诉三个目标就变成了：

`usbs_f1new_bl: $(MAKEFILE_LIST) $(LIBOPENCM3)`

`...cmd`

`usbs_f1new_bl_update: usbs_f1new_bl $(MAKEFILE_LIST) $(LIBOPENCM3)`

`...cmd`

`usbs_f1new_bl_update_enc: usbs_f1new_bl $(MAKEFILE_LIST) $(LIBOPENCM3)`

`...cmd`

`...cmd`为省略的命令，因为这部分不用修改，故跟原来的目标一样即可。其中 update_enc为在更新 bootloader之前会对原 bootloader加密进行校验。

对于 F4也是一样，如板子为 `f4new`则对应的编译规则为：

`usbs_f4new_bl: $(MAKEFILE_LIST) $(LIBOPENCM3)`

`...cmd`

`usbs_f4new_bl_update: usbs_f4new_bl $(MAKEFILE_LIST) $(LIBOPENCM3)`

`...cmd`

`...cmd`为省略的命令，这部分跟原来一样。

这样一来 Makefile就修改好了。

# 3. 源文件

源文件放在 USBS目录：

`ocean@TheTravels:~/github/Bootloader$ ls USBS/usbs_f*`

`USBS/usbs_f1_bl:`

`Makefile.f1  stm32f1.ld  vectors.c`

`USBS/usbs_f1_bl_update:`

`bl_update_vectors.h  Makefile.f1  stm32f1.ld`

`USBS/usbs_f1_bl_update_enc:`

`bl_update_vectors.h  Makefile.f1  stm32f1.ld`

`USBS/usbs_f4_bl:`

`Makefile.f4  stm32f4.ld  vectors.c`

`USBS/usbs_f4_bl_update:`

`bl_update_vectors.h  Makefile.f4  stm32f4.ld`

所以你需要在 USBS目录下简历相应的目录或者直接拷贝 F1与 F4的相应目录重命名成:

`USBS/usbs_f1new_bl:`

`Makefile.f1  stm32f1.ld  vectors.c`

`USBS/usbs_f1_blnew_update:`

`bl_update_vectors.h  Makefile.f1  stm32f1.ld`

`USBS/usbs_f1_blnew_update_enc:`

`bl_update_vectors.h  Makefile.f1  stm32f1.ld`

`USBS/usbs_f4new_bl:`

`Makefile.f4  stm32f4.ld  vectors.c`

`USBS/usbs_f4_blnew_update:`

`bl_update_vectors.h  Makefile.f4  stm32f4.ld`

然后修改对应目录下的文件， Makefile通常不用修改，除非你需要编译新的源文件， ld根据实际配置  flash与 RAM：

`MEMORY`

`{`

        `rom (rx)  : ORIGIN = 0x08000000, LENGTH = 12K`

        `eom (rx)  : ORIGIN = 0x08002C00, LENGTH = 1K`

        `ram (rwx) : ORIGIN = 0x20000000, LENGTH = 10K`

`}`

以及 sp指针 ：

`PROVIDE(_stack = 0x20005000);  /* 20K */`

大家从上面的信息可以看出，这里 bootloader为 16K， RAM为 20K，这个是 F1的 ld文件，对于 F4 是一样的：

`MEMORY`

`{`

        `rom (rx)  : ORIGIN = 0x08000000, LENGTH = 12K`

        `eom (rx)  : ORIGIN = 0x08003C00, LENGTH = 1K`

        `ram (rwx) : ORIGIN = 0x20004000, LENGTH = 128K`

`}`

`PROVIDE(_stack = 0x20020000);`

但是这里 RAM是比较大的，F4在移植的时候 ld文件主要修该的是 RAM大小。其中 eom必须是 bootloader的最后 1K空间，这个是 USBS的设计所决定的，并不仅仅因为 bootloader最后 1K用于存放加密数据。

另外， USBS bootloader的核心代码在  USBS 的 core目录， 升级 bootloader的代码在 USBS的 update目录。

对于 bl_update，bl_update_vectors.h主要用来处理 include的路径问题，编译是相应的文件找不到请修改为正确的路径.对于 Makefile通常也不需要修改，除非你需要编译新的源文件。对于 ld文件没有了 eom，rom为 app加载地址，RAM根据实际配置即可。


# 4. vectors.c

对于 F4，vectors.c源文件可以完全不用修改，因为 F4前 4个扇区全部都是 16K大小，USBS也是按照 16K设计的，除非你有特殊要求。
而对于 F1芯片需要关注所使用的芯片的扇区大小，erase_code函数根据实际扇区大小选择擦除两个扇区或者一个扇区。

`	if(0x400 == FLASH_SECTOR_SIZE)  // page = 1K`

	`{`

		`flash_erase_page(FLASH_START_ADDRESS + (0 * FLASH_SECTOR_SIZE));   // [0-0x400]`

		`flash_erase_page(FLASH_START_ADDRESS + (1 * FLASH_SECTOR_SIZE));   // [0x400-0x800]`

		`flash_erase_page(FLASH_START_ADDRESS + enc_offsetB);  // [enc_offsetB    - enc_offsetB+1K]`

		`flash_erase_page(FLASH_START_ADDRESS + enc_offsetB+FLASH_SECTOR_SIZE);  // [enc_offsetB+1K - enc_offsetB+2K]`

	`}`

	`else // 大容量和互联型产品,page = 2K`

	`{`

		`flash_erase_page(FLASH_START_ADDRESS + (0 * FLASH_SECTOR_SIZE));   // [0-0x800]`

		`flash_erase_page(FLASH_START_ADDRESS + enc_offsetB);  // [enc_offsetB - enc_offsetB+2K]`

	`}`

实际上这里代码已经根据扇区大小自行处理了。

然后就是：

`const uint16_t enc_offsetB= 0x2800;  // 配置加密代码所在扇区,为方便移植代码这里空出一个扇区`

这个是 bootloader最后两个扇区的起始地址，即:

` enc_offsetB = APP_LOAD_ADDRESS-0x800；`

所以加密信息的存储地址为：

`enc_offsetB-0x400 也就是：APP_LOAD_ADDRESS-0x400`

对于 F4不使用 enc_offsetB变量，但其加密信息的存储地址依然是: `APP_LOAD_ADDRESS-0x400`，而由于其 APP引导地址为 16K故加密信息存储的其实地址为 15K。

# 5. make

根据上面修改完了以后就可以直接 make编译代码了，编译好的代码在 `build/bl/`目录可找到。






