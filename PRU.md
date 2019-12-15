
[PRU Pins](https://elinux.org/Ti_AM33XX_PRUSSv2#Beaglebone_PRU_connections_and_modes) and all pins and pinmux modes for [P8](http://www.ofitselfso.com/BeagleNotes/BeagleboneBlackP8HeaderPinMuxModes.pdf) and [P9](http://www.ofitselfso.com/BeagleNotes/BeagleboneBlackP9HeaderPinMuxModes.pdf)




# Old Notes
* [PRU Stepper Motor Tutorial](https://www.element14.com/community/community/designcenter/single-board-computers/next-genbeaglebone/blog/2019/07/23/beaglebone-control-stepper-motors-with-pru-part-1-intentions)
* [Program to send data to the PRU](https://git.ti.com/cgit/pru-software-support-package/pru-software-support-package/tree/examples/am335x/PRU_ADC_onChip/pru_adc_userspace/pru_adc_userspace.c?h=master)
* [PRU Cookbook](https://markayoder.github.io/PRUCookbook/)
* Student guide for [using the PRU](https://www.cs.sfu.ca/CourseCentral/433/bfraser/other/2014-student-howtos/pru-guide.pdf)
* [Example PRU code](https://github.com/jadonk/bone101/tree/gh-pages/examples/extras/pru)
* [PRU Resources and Training Links](http://beagleboard.org/pru)
* Long list of [PRU projects](http://processors.wiki.ti.com/index.php/PRU_Projects)
* http://www.righto.com/2016/08/pru-tips-understanding-beaglebones.html
* [PRU Training from TI](http://processors.wiki.ti.com/index.php/PRU_Training:_Hands-on_Labs)
* [More Example PRU Projects](https://github.com/dinuxbg/pru-gcc-examples)
* [PRU Headers](http://beagleboard.org/support/bone101/#headers-pru)

The [PRU Speak](https://github.com/deepakkarki/pruspeak) project has [firmware](https://github.com/deepakkarki/pruspeak/tree/master/src/pru-firmware) that may serve as an example.

# Configuring the PRU

It appears the the PRU can only be enabled with PRU line in the ``/boot/uEnv.txt`` file if the image is flashed to the eMMU. 



