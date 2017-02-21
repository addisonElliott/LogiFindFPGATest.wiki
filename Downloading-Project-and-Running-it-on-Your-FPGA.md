# How to build/compile this project to your FPGA
1. Install Quartus Prime II and the appropiate device file from [here](https://www.altera.com/products/design-software/fpga-design/quartus-prime/download.html).
	* You should have three installations: Quartus Prime II, ModelSim-Altera, and the Cyclone IV device file.
2. Clone the repository.
3. Open the project by double-clicking on _LogiFindFPGATest.qpf_.
4. Switch the __Project Navigator__ view from __Hierarchy__ to __Files__ [1]. This allows you to see all files in your project.
![Setup Quartus Prime Project](https://github.com/addisonElliott/LogiFindFPGATest/blob/master/images/1.png)
5. Open the top-level Verilog HDL design file _LogiFindFPGATest.v_ from the Project Navigator menu. This contains three modules named LogiFindFPGATest, which is the top-level module. 
  * Two of the three modules need to be commented out at all times. You may comment/uncomment one module at a time to test functionality on the FPGA. 
  * A descriptive header above the module includes what it does and how to use it.
6. Make sure the Tasks combo-box reads __Compilation__ and double-click on __Compile Design__ [2]. Progress bars should go beside each task and it should start building. This may take a minute to complete.
![Setup Quartus Prime Project](https://github.com/addisonElliott/LogiFindFPGATest/blob/master/images/2.png)
![Setup Quartus Prime Project](https://github.com/addisonElliott/LogiFindFPGATest/blob/master/images/3.png)
7. In the tasks menu, the very last item should say __Program Device__. Double-click this to open the programmer (can also be accessed by going to __Tools->Programmer__).
8. Plug in your FPGA. Two USB connections are required: one from the USB port on the FPGA which powers the device (also used for UART communication), and another which connects through the USB blaster to the JTAG port on your FPGA to program the device.
9. If you haven't already done so, install the USB driver for the USB blaster. This is provided in the ZIP file of necessary documents when you buy the FPGA.
10. Slide the power switch to ON and a blue light on the FPGA should come on.
11. In the Programmer window, you should see a textbox beside the __Hardware Setup__ button that says _No Hardware_. Click __Hardware Setup__ [1], drop down the currently selected hardware menu, and select __USB-Blaster__ [2]. Finally, close the menu and the textbox should say USB-Blaster instead. Quartus Prime now knows HOW it's going to send data to your FPGA.
![Setup Quartus Prime Project](https://github.com/addisonElliott/LogiFindFPGATest/blob/master/images/4.png)
12. Now we need to tell Quartus Prime WHAT device we are talking to. Click __Auto-Detect__ [1] and a pop-up box should appear giving you a list of devices, select the applicable one [2]. In this case, it is __EP4CE6__. Click OK [3] and a chip icon should appear in the lower white box. 
![Setup Quartus Prime Project](https://github.com/addisonElliott/LogiFindFPGATest/blob/master/images/5.png)
  * __Note:__ If you are not able to automatically detect the device, click the __Add Device__ button and manually enter the device information.
13. Finally, we need to inform Quartus Prime WHAT to program to the device. Click __Add File__ [1] and select the SOF file contained in the output_files of the project [2]. Click Open to select the file to be uploaded [3].
![Setup Quartus Prime Project](https://github.com/addisonElliott/LogiFindFPGATest/blob/master/images/6.png)
14. Select Start to program the file to the device and the progress bar in the upper-right should say it was successful. The file is now programmed to the device! 
  * This program will not be present when you power-cycle the device. To make the program persist, you need to upload it to the 4MB flash chip on the development board. That is another story.
  * To save yourself from having to repeat steps 11-13, you can save the configuration in a chain file with extension CDF. When you save the file, it will be added to the list of files included in the project navigator. Double-click on this to open the configuration in the Programmer window and you can simply just click Start to program the device.
![Setup Quartus Prime Project](https://github.com/addisonElliott/LogiFindFPGATest/blob/master/images/7.png)