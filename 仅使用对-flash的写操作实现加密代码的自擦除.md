
# 说明

encrypt.c中的代码为仅通过写0(或写1)操作实现加密代码的自擦除。
原始 USBS代码及相关文档已更新至 [USBS](https://github.com/Merafour/USBS),想了解原始 USBS设计的可点击链接查看。

# 1.原理
encrypt.c主要根据往flash中写入数据实际上是把flash中数据为 1的地方编程为0，从而实现改写数据。当然这个前提是flash对应区域为空即0xFFFFFFFF,换句话说之前这个位置的数据已经被擦除了。STM32系列MCU大多数擦除之后为1，但实际使用过程中发现STM32L0系列擦除之后实际上是0，也就是写入数据是把0编程为1的操作。**以下描述默认写0包含对写1的描述**。

所以现在我们擦除代码的方式就是把代码所在区域为 1的位置编程为 0，这样我们就可以将代码擦除。这个时候你不能因为这个区域存有数据(代码)就认为需要先擦除才能执行写操作，你需要变通！试想一下，加入某个地址的数据刚好是 0xFFFFFFFF，那么我们是否可以直接往这个地址写数据(如：0x11111111)而不需要先执行擦除？实际上这完全是合理的。而实际上，我们在把0xFFFFFFFF写成0x11111111的时候最小的可改变的单位是 bit，写入还是 WORD。所以某种意义上说 0x11111111在未擦除的情况下还可以再次写入数据，因为存在数据为1的位，也就是当我们往数据 0x11111111的地址写入0x00000000我们应该是可以写入的，也就是我们还可以改变8个bit，实际测试也正是这样，测试的芯片为 STM32F4与 STM32L0，前者擦除之后为 1所以是写 0，后者擦除之后为 0所以是写 1.然而由于不能往 0x11111111所在位置写入任意数据，大多数情况写我们还是需要先执行擦除操作。

以上描述为该加密的核心部分。对于存储加密数据的区域需在编写代码的时候使用 0xFFFFFFFF进行占位如：

` 
                DCD     HASH_RNG_IRQHandler               ; Hash and Rng

                DCD     FPU_IRQHandler                    ; FPU

				DCD     0xFFFF0000                        ; flag 1

				DCD     0xFFFFFFFF                        ; flag 2

				DCD     0x04db2615                        ; License

				DCD     0xFFFFFFFF                        ; passwd 

				...
`

这样在保存加密数据的时候就可以写入任意数据。

# 2.加密

在 [encrypt.c](https://github.com/Merafour/Bootloader/blob/USBS/USBS/encrypt.c)源文件中有详细的注释，宏 'ERASE0xFF'用于选择写0操作。核心代码如下：
`
	sign = (uint32_t *)(&passwd[3]);

	app_sign = (uint32_t *)(&passwd[8+3]);

	License = passwd[2];

	// erase License

	passwd[2] = erase_cover;

	passwd[2] = (passwd[2]<<8)|erase_cover;

	passwd[2] = (passwd[2]<<16)|erase_cover;

	passwd[2] = (passwd[2]<<24)|erase_cover;

	encryption_start();

	encryption_end();

	encoding(sign, uid);

	UserLicense(app_sign, uid, License);

	passwd[1] &= 0xFFFFFF00;

	passwd[1] |= 0x55;

	flash_program(passwd, sizeof(passwd)/4, passwd_addr, passwd_addr+512);
`
通过 encoding与UserLicense函数对MCU的ID进行加密，然后通过 flash_program函数把加密后的数据编程到 flash中指定区域,也就是中断向量表后面。这里使用的仍然是 USBS传统的两重加密，即 encoding的结构用于给 bootloader本身校验，UserLicense的结果用于给 app校验，实际上现在还有第三重加密，也就是该 Wiki所在 [Bootloader](https://github.com/Merafour/Bootloader/tree/USBS/USBS)实现的通过上位机计算的加密，该方式允许加密算法运行在云端所以不必担心烧录文件泄漏。

flash_program函数有四个参数，数据、长度、起始地址、最大结束地址。最大结束地址主要用于防止越界。
通过原理部分的描述我们知道在中断向量表的末端我们增加了一段数据以 0xFFFF0000开头，其中大多数是0xFFFFFFFF，0xFFFFFFFF实际上是用来占位的，也就是保证这些区域的数据与擦除之后是一致的，所以擦除之后为 0的MCU这个地方应该使用0x00000000占位，从而在我们写入加密数据的时候不需要执行擦除操作。
标志 0xFFFF0000用于判断加密信息的起始地址，因为我们知道中断向量表寻访的都是中断函数地址，所以一般都是以0x08开头，不会存在0xFF开头的数据，即使我们的代码是运行在 SRAM中。第而个标志 flag2在加密之后会把最低字节写为0x55，即0xFFFFFF55,用于判断是否已经执行过加密代码了。因为加密之后加密代码已经不存在了，所以调用相关函数将导致出错，这个判断是为了防止出错的。传统USBS由于擦除之后会使用另一个函数的代码覆盖被擦除的代码，因此可以不必判断在擦除之后仍调用加密入口函数而不出错。
第三个数据 0x04db2615即 License是留给 APP用的，即 app校验的加密将使用这个值，加密之后该值将被 0x00000000覆盖。
License后面的passwd即为加密信息，分三组，每组 8WORD即 32Byte。所以处除了通过 0xFFFF0000查找还可以用中断向量表的大小__Vectors_Size减去(4*8*3+4*3)计算加密信息的起始地址，函数 get_flag实际上结合了两种方式。

# 3.擦除加密代码

擦除加密代码的主要代码为：
`
	encrypt_start = (uint32_t)(&encryption_start)&0xFFFFFFFC;

	encrypt_start += 4;

	encrypt_end = (uint32_t)(&encryption_end)&0xFFFFFFFC;

	/**

	* 这里需要保留返回指令,大小为 encryption_end函数的大小加上返回指令

	* 0x08为测试值.

	*/

	encrypt_size = encrypt_end-encrypt_start-0x08;

	memset(erase, erase_cover, sizeof(erase));

	flash_program(erase, encrypt_size, encrypt_start, encrypt_end);
`
通过 encryption_start函数获取加密代码的起始地址，通过 encryption_end函数获取加密代码的结束地址。然后加密代码所在区域写成erase_cover，该值与MCU擦除flash之后的默认值有关，前面已经表述。0x08为保留 _encryption函数的返回代码，确保擦除之后能够正常返回，也就是代码能够正常往下继续执行。

可能大家会有疑问，我如何能确保 encryption_start函数与 encryption_end函数之间正好是加密代码，而且是全部的？这在源码的注释部分有详细的描述，主要是利用三个自定义段：reset_rb1、reset_rb2、reset_rb3.可以确定的是这三个段肯定是依次存放的，因为连接器在把目标文件链接成程序时个段的存放是有一定规则的，所以我们只需要把需要擦除的代码全部放在段reset_rb2中我们就可以将其全部擦除。这个起始稍微留意一些 map文件就可以确定其存储位置。包括 _encryption函数会在段reset_rb2的末尾也可以通过 map文件确认，而且必须确保是在末尾，因为要不然的话该函数的返回代码将被擦除，也就是在加密之后程序不能继续执行，但可以通过给 flash_program函数增加一个形参控制其是否执行复位操作从而不必关心是否需要保留 _encryption函数的返回代码。

# 小结

以上便是对 encrypt.c加密的详细说明，该方式相比之前 USBS的优点在于去掉了擦除操作，从而不必担心擦除正在执行的代码，不需要复杂的段操作，不需要反复搬运代码，而且便于调试，仅需两个接口函数 flash_program和 read_uid，前者用于把数据编程到 flash，后者用于获取 MCU ID号。段操作也仅仅是把相应代码链接在一起，而不需要放在指定位置。


