# Interaction Circuit Board
The interaction circuit board is an extension of the bela consisting of an electret microphone, an accelerometer, IR proximity, and RGB LED and a strip LED driver. 




<table>
    <thead>
        <tr>
            <th>PCB Segment</th>
            <th>Components accomodated</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4><img src="https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/pcbRendered.jpg" width="400"></td>
            <td rowspan=2><b>Sensor Board</b> <br> 1. Electret microphone <br> 2. ADXL33y accelerometer <br> 3. RGB LED <br> 4. Connector header</td>
        </tr>
        <tr>
        </tr>
        <tr>
            <td rowspan=2><b>Bela stack connector</b> <br> 1. Darlington Array for strip LED <br> 2. Connector header</td>
        </tr>
        <tr>
        </tr>
    </tbody>
</table>


The circuit board has two segments that are bridged with connecting wires. The PCB design has both the segments fabricated together connected by drill-bits that can be separated by breaking the board. Once the board is broken, the edge of the boards can be smoothed by filing.
![](https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/drillBits.png )

# Layout Desing

1. The interconnection of the system can be accommodated over the printed circuit board of two-layers only without the need for intermediary layers for power and ground. 
2. The one-half segment of the board accommodates the electret microphone with an adjustable gain amplifier, and accelerometer and RGB LED and pin-row for connecting the IR-proximity sensor
3. The second half segment of the board stacks on top of the Bela and also accommodates the Darlington array for driving strip led.
4. The two segments are bridged by connecting wires. The layout design may complain about unconnected tracks between the boards for ground (GND), 5V power supply, and 3.3V power supply. However, the bridge cable will ensure the connection of these between the two segments of the board 

<img src="https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/pcbLayout.png" width="600">

# Exporting the Gerber files
The Gerber files can be generated in KiCAD. 
1.	Open the PCB layout
2.	Click on File > Plot
3.	A window opens up prompting the layers to be plotted and the output directory. Choose the output directory where the gerber and drill files are to be generated. Select the included layers. The required layers are F.Cu, B.Cu, F.SilkS, B.SilkS, F.Mask, B.Mask, Edge.Cuts. Click on Plot. Also generate the drill files by clicking on the ‘Generate Drill Files’ button. 

<img src="https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/kicadPlot.png" width="500">

4.	The gerber and drill files should be available in the selected directory. Compress the folder to a zip file. Alternatively, the zip file containing the gerber with drill files can be downloaded from this repository in the folder Board/Gerber.zip ([https://github.com/emoninet2/InteractiveGuitar/raw/master/Board/Gerber.zip](https://github.com/emoninet2/InteractiveGuitar/raw/master/Board/Gerber.zip))

# Placing the order for the PCB. 
1. Several PCB manufacturing companies offer low-cost fabrication of the PCB design, such as [JLCPCB](https://jlcpcb.com/?gclid=CjwKCAjw8MD7BRArEiwAGZsrBZ_bcsSYywPsVXm86LZ2K6K71jAb-Yvf59LeHQ20kBqNgHfGLWr55xoCKO0QAvD_BwE) and [PCBWay](https://www.pcbway.com/?adwgc=666&campaignid=172480651&adgroupid=8787904531&feeditemid=&targetid=aud-453960202066:kwd-96217560494&loc_physical_ms=1010826&matchtype=p&network=g&device=c&devicemodel=&creative=347469560617&keyword=pcbway&placement=&target=&adposition=&gclid=CjwKCAjw8MD7BRArEiwAGZsrBRhIH_h5HEFZORD6a-xCv74N5_IG9-_pEcg7W1ihn6NSIJiWbNKRjhoC__cQAvD_BwE)
2. Each manufacturer requires you to upload your design files (Gerber and Drill file), which then undergoes a reviewing process to estimate the final manufacturing cost and also notify you of possible errors in the design file. 
3. Depending on the manufacturer, the design may be considered as 2 separate designs you can be quoted a slightly higher price. 
4. JLCPCB allows you to upload the gerber files and automatically determine the parameters such as the number of layers, and the dimension of the board. 
Click on ‘Add your gerber file’ and add the zip file created. The parameters for layers and dimensions should be automatically filled. Choose the PCB quantity that needs to be ordered. Since the board design has two segments, the PCB manufacturing company usually considers the design to consist of 2 separate design which may also be charged extra. Most of the other settings can be kept at default, such as the PCB Thickness being 1.6 and the PCB Material Type being FR4-StandardTg 130-140C.  Order a stencil if needed by checking the ‘Order together with PCB’. 
<img src="https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/jlcpcbOrder.png" width="600">


5. The remaining parameters can be adjusted manually, such as the thickness of the copper, the color of the solder mask, etc. 
6. A stencil can be ordered that allow spreading the solder pasted evenly over the exposed copper areas where the c

<img src="https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/jlcpcbStencilOrder.png" width="800">




<img src="https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/stencil.jpg" width="500">

# Bill of Materials

| Part No| Description|
| ------ | ------ |
| [150505m173300](https://no.farnell.com/wurth-elektronik/150505m173300/led-rgb-800mcd-1-3cd-350mcd-smd/dp/2900783?st=150505m173300)| RGB LED |
| [ERA­6VEB1000V ](https://no.farnell.com/panasonic/era-6veb1000v/res-100r-0-1-0-125w-0805-thin/dp/3482128?ost=era%C2%AD6veb1000v)| RES , 100R, 0.1%, 0.125W, 0805, THIN FILM |
| [TC33X­2­103E ](https://no.farnell.com/bourns/tc33x-2-103e/trimmer-10k-3mm/dp/1689863?st=tc33x%C2%AD2%C2%AD103e)| Trimpot , Single Turn, Cermet, Top Adjust, 10 kohm, Surface Mount, 1 Turns |
| CMA­4544PF­W | --- |
| [MAX4466EXK+T](https://no.farnell.com/maxim-integrated-products/max4466exk-t/audio-amp-600khz-sc-70-5/dp/2514501?st=MAX4466EXK+T)| Microphone Preamplifier , 200kHz Gain Bandwidth, 2.4 V to 5.5 V supply, SC-70-5 |
| [BLM21SP601SN1D ](https://no.farnell.com/murata/blm21sp601sn1d/ferrite-bead-600-ohm-2-3a-0805/dp/3227840?st=blm21sp601sn1d)| Ferrite Bead , 0805 [2012 Metric], 600 ohm, 2.3 A, BLM21_SN Series, 0.06 ohm, ± 25%|
| [C0805X104J1RACTU](https://no.farnell.com/kemet/c0805x104j1ractu/cap-0-1-f-100v-5-x7r-0805/dp/2905572RL?st=C0805X104J1RACTU)| SMD Multilayer Ceramic Capacitor , 0.1 µF, 100 V, 0805 [2012 Metric], ± 5%, X7R, X Series FT-CAP |
| [C0805X103J5RACTU](https://no.farnell.com/kemet/c0805x103j5ractu/cap-0-01-f-50v-5-x7r-0805/dp/2905562?st=C0805X103J5RACTU)| SMD Multilayer Ceramic Capacitor , 10000 pF, 50 V, 0805 [2012 Metric], ± 5%, X7R, X Series FT-CAP |
| [C0805X106K8RACAUTO](https://no.farnell.com/kemet/c0805x106k8racauto/cap-10-f-10v-10-x7r-0805/dp/2776917?st=C0805X106K8RACAUTO)| SMD Multilayer Ceramic Capacitor , FT-CAP, 10 ,F, 10 V, 0805 [2012 Metric], ± 10%, X7R |
| C0805X101F8HACAUTO| --- |
| [ERA­6VEB1001V](https://no.farnell.com/panasonic/era-6veb1001v/res-1k-0-1-0-125w-0805-thin-film/dp/3482129?scope=partnumberlookahead&ost=ERA-6VEB1001V&searchref=searchlookahead&exaMfpn=true)| RES , 1K, 0.1%, 0.125W, 0805, THIN FILM |
| [ERJ­6RED1004V](https://no.farnell.com/panasonic/erj6red1004v/res-1m-0-5-0-1w-0805-thick-film/dp/2380449?st=ERJ6RED1004V)| SMD Chip Resistor , 1 Mohm, ± 0.5%, 100 mW, 0805 [2012 Metric], Thick Film, Precision |
| [ERA­6VEB2202V](https://no.farnell.com/panasonic/era-6veb2202v/res-22k-0-1-0-125w-0805-thin-film/dp/3482142?scope=partnumberlookahead&ost=ERA-6VEB2202V&searchref=searchlookahead&exaMfpn=true)| RES , 22K, 0.1%, 0.125W, 0805, THIN FILM |
| [ADXL337BCPZ­RL7](https://no.farnell.com/analog-devices/adxl337bcpz-rl7/mems-accelerometer-3axis-3g-lfcsp/dp/2727613?st=ADXL337BCPZ-RL7)| MEMS Accelerometer , Analogue, X, Y, Z, ± 3g, 1.8 V, 3.6 V, LFCSP |
| [10129382­912003BLF](https://no.farnell.com/amphenol-icc/10129382-912003blf/btb-conn-header-12pos-2row-2-54mm/dp/3437514?st=10129382-912003BLF.)| BTB CONN , HEADER, 12POS, 2ROW, 2.54MM |
| M20­9771046| --- |
| TOL­12878| --- |
| BA12003DF­ZE2| --- |




# Populating the board

1. Clean the unpopulated PCB with alcohol
2. Place the PCB over a clean surface with the SMD soldering sides facing up. Tape the PCB to a clean surface. 
3. Place the stencil over the PCB and align the slits of the stencil to the pads of the PCB. 
4. Drop a little bit of solder paste over the stencil. Use a squeegee to drag the solder paste over the slits. 
5. Gently remove the stencil and inspect the solder paste over the pads. If the solder paste is smudged or placed outside the pad, clean both the PCB and stencil with alcohol and repeat the process until the solder paste lays perfectly over the PCB pads. 
6. Place the SMD components on the PCB gently making sure the paste is not smudged. 
7. The reflow oven usually has 2 phase heating process. 

<img src="https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/reflowOven.jpg" width="400">

8. Place the entire PCB in the reflow oven.
Below is the reflow profile for the ChipQuick SMD291SNL50T3. We can infer that the Phase 1 temperature and time are 175-degree Celsius for 90 seconds respectively and phase 2 temperature and time are 249 degrees Celsius for 60 seconds. These profiles can be set in the reflow oven. If you are using a different solder paste, look into the manufacturer's datasheet to find the reflow profiles.
9. Once the reflow is completed, let the board cool down. The SMD parts should now be soldered onto the board.
10. Inspect under the microscope for any solder bridge or tombstoning. Solder bridges are usually formed between adjacent pins of an IC can be removed by using a solder wick. 

<img src="https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/reflowProfile.png" width="600">

11. Hand solder the through-hole components such as the electret microphone and the pin-row connections.


<img src="https://github.com/emoninet2/InteractiveGuitar/blob/master/documentation/pcbFabricated.jpg" width="1024">










