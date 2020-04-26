Firmware debuggers have nice capabilities to inspect and modify variables in firmware. Some debuggers have 'live-watch' windows for variable access without pausing or stopping firmware. 
![Live-Watch Window in STM32CubeIDE](https://drive.google.com/file/d/1szTwBeB_NGyjrpDrp0fq513O5JTupXT6/view?usp=sharing)

These capabilities are available to Python apps which is handy for building test applications without adding code to the firmware. Examples here leverage libraries like pyOCD.

![Alt text](https://g.gravizo.com/svg?digraph%20G%20%7B%0A%20%20%20%20node%20%5Bshape%3Dbox%20margin%3D0.1%5D%3B%0A%20%20%20%22Python%20App%22-%3E%22pyOCD%20Library%22-%3E%22USB%20%2F%20ST-Link%22-%3E%22Target%20MicroController%22%3B%0A%20%20%7D)
<!--
https://www.urlencoder.org/
digraph G {
    node [shape=box margin=0.1];
   "Python App"->"pyOCD Library"->"USB / ST-Link"->"Target MicroController";
  }
-->

This is inspired by apps like:
* ST's [CubeMonitor](https://www.st.com/en/development-tools/stm32cubemonitor.html)
* ST's older [STM Studio](https://www.st.com/en/development-tools/stm-studio-stm32.html)
* TI's [GUI Composer](https://processors.wiki.ti.com/index.php/Category:GUI_Composer)

But, unlike these apps, a Python interface allows more capabilities, like automated testing, firmware download/update and all this without burdening embedded firmware with additional code.

The examples here are typically based on STM32 microcontrollers using ST's tool suite like CubeMX, CubeIDE, and use SWD (ST-Link) to access 'live-watch' data over USB.

* [pyocd](https://github.com/jimfred/python_swd/tree/master/pyocd) - directory has examples based on pyOCD for the debug interface and .elf parser.
  * pyOCD_read_uwTicks.py - trivial console app that reads uwTicks from firmware
  * tkgui_read_usTicks.py - Similar to pyOCD_read_uwTicks.py but uses a tk gui. Also can clear uwTicks.

