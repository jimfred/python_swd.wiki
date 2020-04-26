Firmware debuggers have nice capabilities to inspect and modify variables in firmware. Some debuggers have 'live-watch' windows for variable access without pausing or stopping firmware. These capabilities are available to Python apps which is handy for building test applications without adding code to the firmware. Examples here leverage libraries like pyOCD.

These examples are typically based on STM32 microcontrollers using ST's tool suite like CubeMX, CubeIDE, and use SWD (ST-Link) to access 'live-watch' data over USB.

* pyocd - directory has examples based on pyOCD for the debug interface and .elf parser.
  * pyOCD_read_uwTicks.py - trivial console app that reads uwTicks from firmware
  * tkgui_read_usTicks.py - Similar to pyOCD_read_uwTicks.py but uses a tk gui. Also can clear uwTicks.

