This module has been split into multiple tiny libraries in order to decouple logic from each abstraction layer, hoping to maximize reusability. The following image shows the different layers that this module is made of:

<div align="center">
  <img src="https://github.com/lromeraj/isbd-zephyr-module/assets/46299860/a553bd5e-ac56-44e4-a33d-9dfb78432ca5" />
</div>

- **APP**: refers to the user app logic.
- **Iridium**: this refers to the Iridium module, which consists in a set of different libraries:
  - **ISBD** (Iridium Short Burst Data): this module implements an abstraction layer in order to send and receive Iridium SBD messages.
  - **IVC** (Iridium Voice Calling): Iridium voice calling is not supported yet, but it has been included in the diagram to show how the library has been structured to allow a future implementation.
  - **ISU** (Iridium Subscriber Unit): this module is used to implement all the necessary AT commands specified in the official [Iridium ISU AT Command Reference](https://www.beamcommunications.com/document/328-iridium-isu-at-command-reference-v5).
  - **DTE** (Data Terminal Equipment): Used as a middleware between **AT-UART** and **ISU**.
- **AT-UART**: this layer implements a little set of utils in order to abstract the AT command layer interface, this layer is totally agnostic and tries to be as faithful as possible to the [standard ETSI TS 127 007](https://www.etsi.org/deliver/etsi_ts/127000_127099/127007/15.03.00_60/ts_127007v150300p.pdf).
- **Z-UART**: this layer is in charge of managing a low level _UART_ communication using driver specific implementations. Zephyr supports [multiple APIs for UART](https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html): *polling*, *interrupt* and *asynchronous (DMA)*, but this layer implementation **only supports polling and interrupt driven APIs**.