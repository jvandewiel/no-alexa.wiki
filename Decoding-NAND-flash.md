The data on the NAND flash is encoded, likely using the hardware ECC flash interface of the CPU.

Assumption is ECC BCH encoding is used - see also page 1034 of [this pdf](https://github.com/EnJens/MediaTek-documents/blob/master/MTK-Mediatek-Alps-Documents/MT6575_HSPA_Smartphone_Application_Processor_Datasheet_v0.91.pdf) and that parts of the MT CPUs are the same (e.g. messages (from the preloader here)[https://github.com/prshkr07/Thunder-Kernel/tree/master/mediatek/platform/mt6582/preloader/src] seems to be very similar to the UART logs of the dot, including spelling errors in the UART log `[TOOL] <UART> receieved data: ()` and [here](https://github.com/prshkr07/Thunder-Kernel/blob/6ef6cd7333005bfbaa8e11814dd630dd023ea86c/mediatek/platform/mt6582/preloader/src/core/handshake_uart.c#L178))

`The BCH codec module is implemented in GF(2^13) defined by primitive polynomial X^13 + X^4 + X^3 + X + 1.`

GF = Galois Field/Finite field [Wikipedia on BCH code](https://en.wikipedia.org/wiki/BCH_code)

So given this, can we decode a set of bytes for which we know the output - the Android boot image should start with ANDROID!.

From the [article here](https://www.embeddedrelated.com/showarticle/1188.php),

if `g(x)=x8+x4+x3+x2+1` --> `0x11D in hex, 100011101 in binary` then `X^13 + X^4 + X^3 + X + 1` --> `10000000011011`





