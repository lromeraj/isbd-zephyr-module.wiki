This library comes with a few samples ([only two by the moment](https://github.com/lromeraj/isbd-zephyr-module/), the other ones are under development). This samples have been implemented in order to get familiarized with the library source more easily.

The build process is quite simple as Zephyr gives us plenty of tools to simplify this process, to build a sample simply go to its root directory and execute:
``` bash
west build -b <BOARD>
```
Choose the board that best fits your needs and try to build, I don't know exactly how many boards are supported considering the driver dependences used by this module, which in this case is just the _UART_ driver, but this driver itself has multiple working modes, polling, interrupt, ..., and some of them would not be supported depending on your choice.

> **NOTE**: if you have building errors like:
>
> ``` txt
> error: #error "Additional UART is mandatory to communicate with the modem"
> ``` 
> means that your board does not have a `DT_NODELABEL` named `uart1` or `960x`  in the device tree. So create a simple overlay in order to satisfy such label.

> **NOTE**: this library ONLY **supports polling and interrupt modes** and has been tested using an _[NXP FRDM-K64F](https://docs.zephyrproject.org/latest/boards/arm/frdm_k64f/doc/index.html)_ baord with the _[RockBLOCK 9602 (MK2)](https://www.groundcontrol.com/us/product/rockblock-9602-mk2/)_ transceiver, see the [test section](Testing) to see more information about this.

Now, if you want to flash the firmware to the board, just type:
``` bash
west flash
```
You can see more information about the `west` tool in the [official Zephyr documentation](https://docs.zephyrproject.org/latest/develop/west/index.html).
