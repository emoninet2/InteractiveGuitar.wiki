# Interaction Circuit Board
The interaction circuit board is an extension of the bela consisting of an electret microphone, an accelerometer, IR proximity, and RGB LED and a strip LED driver. 


![](https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/pcbFabricated.jpg)


![](https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/pcbRendered.jpg )

The circuit board has two segments that are bridged with connecting wires. The PCB design has both the segments fabricated together connected by drill-bits that can be separated by breaking the board. Once the board is broken, the edge of the boards can be smoothed by filing.
![](https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/drillBits.png )

# Layout Desing

1. The interconnection of the system can be accommodated over the printed circuit board of two-layers only without the need for intermediary layers for power and ground. 
2. The one-half segment of the board accommodates the electret microphone with an adjustable gain amplifier, and accelerometer and RGB LED and pin-row for connecting the IR-proximity sensor
3. The second half segment of the board stacks on top of the bela and also accommodates the darlington array for driving strip led.
4. The two segments are bridged by connecting wires. The layout design may complain about unconnected tracks between the boards for ground (GND), 5V power supply and 3.3V power supply. However, the bridge cable will ensure the connection of these between the two segments of the board 

![](https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/pcbLayout.png )

# Exporting the gerber files
The Gerber files can be generated in KiCAD. 
1)	Open the PCB layout
2)	Click on File > Plot
3)	A window opens up prompting the layers to be plotted and the output directory. Choose the output directory where the gerber and drill files are to be generated. Select the included layers. The required layers are F.Cu, B.Cu, F.SilkS, B.SilkS, F.Mask, B.Mask, Edge.Cuts. Click on Plot. Also generate the drill files by clicking on the ‘Generate Drill Files’ button. 

![](https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/kicadPlot.png)

# Placing the order for the PCB

1. Several PCB manufacturing companies offer low-cost fabrication of the PCB design, such as [JLCPCB](https://jlcpcb.com/?gclid=CjwKCAjw8MD7BRArEiwAGZsrBZ_bcsSYywPsVXm86LZ2K6K71jAb-Yvf59LeHQ20kBqNgHfGLWr55xoCKO0QAvD_BwE) and [PCBWay](https://www.pcbway.com/?adwgc=666&campaignid=172480651&adgroupid=8787904531&feeditemid=&targetid=aud-453960202066:kwd-96217560494&loc_physical_ms=1010826&matchtype=p&network=g&device=c&devicemodel=&creative=347469560617&keyword=pcbway&placement=&target=&adposition=&gclid=CjwKCAjw8MD7BRArEiwAGZsrBRhIH_h5HEFZORD6a-xCv74N5_IG9-_pEcg7W1ihn6NSIJiWbNKRjhoC__cQAvD_BwE)
2. Each manufacturer requires you to upload your design files (Gerber and Drill file), which then undergoes a reviewing process to estimate the final manufacturing cost and also notify you of possible errors in the design file. 
3. Depending on the manufacturer, the design may be considered as 2 separate designs you can be quoted a slightly higher price. 
4. JLCPCB allows you to upload the gerber files and automatically determine the parameters such as the number of layers, and the dimension of the board. 

![](https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/jlcpcbOrder.png)

5. The remaining parameters can be adjusted manually, such as the thickness of the copper, the color of the solder mask, etc. 
6. A stencil can be ordered that allow spreading the solder pasted evenly over the exposed copper areas where the c

![](https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/jlcpcbStencilOrder.png)
![](https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/stencil.jpg)


# Bill of Materials

# Populating the board

1. Clean the unpopulated PCB with alcohol
2. Place the PCB over a clean surface with the SMD soldering sides facing up. Tape the PCB to a clean surface. 
3. Place the stencil over the PCB and align the slits of the stencil to the pads of the PCB. 
4. Drop a little bit of solder paste over the stencil. Use a squeegee to drag the solder paste over the slits. 
5. Gently remove the stencil and inspect the solder paste over the pads. If the solder paste is smudged or placed outside the pad, clean both the PCB and stencil with alcohol and repeat the process until the solder paste lays perfectly over the PCB pads. 
6. Place the SMD components on the PCB gently making sure the paste is not smudged. 
7. The reflow oven usually has 2 phase heating process. 


![](https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/reflowOven.jpg)

Below is the reflow profile for the ChipQuick SMD291SNL50T3. We can infer that the Phase 1 temperature and time are 175-degree Celsius for 90 seconds respectively and phase 2. temperature and time are 249 degrees Celsius for 60 seconds. These profiles can be set in the reflow oven. If you are using a different solder paste, look into the manufacturer's datasheet to find the reflow profiles.

![](https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/reflowProfile.png)






