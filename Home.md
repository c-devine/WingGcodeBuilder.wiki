# 4 Axis Foam Cutter Wiki
Welcome to the WingGcodeBuilder and 4 Axis low cost(?) foam cutter wiki!  This page tries to document the components and items needed to build
a 4 axis CNC foam cutter as well as has some build instructions and links to important files.


## Overview
The goal of this project was to build a relatively cheap CNC wing foam cutter using 3D printed parts, and other components easily available online.

## Hardware
The axis pillars and carriages were designed in Sketchup, and 3D printed in PLA.  All of the screws and bolts are 3mm and 5mm hex bolts in order to keep
the number of different sized to a minimum.  The frame is made out of 2020 20mm aluminum extrusions, and both the X and Y axis use 8mm smooth rods
and LM8UU bearings.  See the BOM below for the parts used on the initial version.

<img src="https://raw.githubusercontent.com/c-devine/WingGcodeBuilder/snapshots/assets/img/model.png?raw=true" width="320" height="240">
<img src="https://raw.githubusercontent.com/c-devine/WingGcodeBuilder/snapshots/assets/img/4axis.jpg?raw=true" width="320" height="240">


# Controller
A MKS Gen 1.4 control board was used as the CNC controller - using a slightly modified version of Marlin (add link here).  Marlin accepts standard GCODE
via the USB port, and controls both X and Y axis on the foam cutter.  The project [WingGcodeBuilder](https://github.com/c-devine/WingGcodeBuilder) can be used to create and format the GCODE needed as
input to the controller.

## BOM
<table>
<tr><td>Name</td><td>Link</td><td>Count</td><td>Price</td><td>Total</td></tr>
<tr><td>PLA</td><td><a href="http://www.microcenter.com/product/485634/175mm_Black_PLA_3D_Printer_Filament_-_1kg_Spool_(22_lbs)">MicroCenter</a></td><td>1</td><td>$15.00</td><td>$15.00</td></tr>
<tr><td>Stepper Motors</td><td><a href="https://www.aliexpress.com/item/5pcs-4-lead-Nema17-Stepper-Motor-42-motor-Nema-17-motor-42BYGH-40MM-1-7A-17HS4401/32376023464.html?spm=a2g0s.9042311.0.0.lHlSds">AliExpress</a></td><td>1 Set</td><td>$33.50</td><td>$33.50</td></tr>
<tr><td>8mm G2 Belt and Pulleys</td><td><a href="https://www.aliexpress.com/item/5Pcs-GT2-Pulley-16-Teeth-Bore-8mm-5M-GT2-Belt-For-3D-Print-Reprap-Free-Shipping/32782433528.html?spm=a2g0s.9042311.0.0.lHlSds">AliExpress</a></td><td>1 Set</td><td>$7.00</td><td>$7.00</td></tr>
<tr><td>8mm G2 Belt Idlers</td><td><a href="https://www.aliexpress.com/item/10pcs-GT2-Idler-Timing-Pulley-16-20-Tooth-Wheel-Bore-3-5mm-Aluminium-Gear-Teeth-Width/32822906447.html?spm=a2g0s.9042311.0.0.lHlSds">AliExpress</a></td><td>1 Set</td><td>$6.00</td><td>$6.00</td></tr>
<tr><td>MKS Gen 1.4 Control Board</td><td><a href="https://www.aliexpress.com/item/MKS-Gen-V1-3-3D-printer-control-board-5PCS-DRV8825-stepper-motor-Mega-2560-R3-motherboard/32500737076.html?spm=a2g0s.9042311.0.0.lHlSds">AliExpress</a></td><td>1</td><td>$38.00</td><td>$38.00</td></tr>
<tr><td>M5x10 Button Head Screws</td><td><a href="https://www.aliexpress.com/item/100pcs-M5-Series-ISO7380-Button-Round-Head-Hex-Socket-Cap-Screw-A2-Stainless-steel-304-M5X6/32726777486.html?spm=a2g0s.9042311.0.0.lHlSds">AliExpress</a></td><td>1 Set</td><td>$6.50</td><td>$6.50</td></tr>
<tr><td>M3 Hex Screw Set 160p</td><td><a href="https://www.aliexpress.com/item/160PC-Metric-Thread-M3-Stainless-Steel-Hex-Bolt-Kit-304-Cap-Nut-Washer-Set-Screw/32794842281.html?spm=a2g0s.9042311.0.0.lHlSds">AliExpress</a></td><td>1 Set</td><td>$7.00</td><td>$7.00</td></tr>
<tr><td>300mm Steel Rod 8mm</td><td><a href="https://www.aliexpress.com/snapshot/0.html?spm=a2g0s.9042647.6.10.0LBY4V&orderId=86858649340917&productId=32816641684">AliExpress</a></td><td>4</td><td>$4.50</td><td>$18.00</td></tr>
<tr><td>500mm Steel Rod 8mm</td><td><a href="https://www.aliexpress.com/snapshot/0.html?spm=a2g0s.9042647.6.6.0LBY4V&orderId=86858649330917&productId=32816641684">AliExpress</a></td><td>4</td><td>$6.00</td><td>$24.00</td></tr>
<tr><td>12pc LM8UU Bearings</td><td><a href="https://www.aliexpress.com/snapshot/0.html?spm=a2g0s.9042647.6.2.0LBY4V&orderId=86858649320917&productId=32434013744">AliExpress</a></td><td>2</td><td>$6.50</td><td>$13.00</td></tr>
<tr><td>4pc 2020 20mm Extruded Aluminum</td><td><a href="https://www.ebay.com/itm/2020-20mm-x-20mm-x-1Meter-Extruded-Aluminum-Beam-for-Kossel-similar-use-as-8020-/331314002721">ebay</a></td><td>4</td><td>$5.00</td><td>$20.00</td></tr>
<tr><td>M5 T Nuts</td><td><a href="https://www.amazon.com/gp/product/B01D83GZ7C/ref=oh_aui_detailpage_o06_s00?ie=UTF8&psc=1">Amazon</a></td><td>1 Set</td><td>$10.00</td><td>$10.00</td></tr>
<tr><td>Constant-Force Spring</td><td><a href="https://www.mcmaster.com/#9293K56">McMaster-Car</a></td><td>1</td><td>$8.00</td><td>$8.00</td></tr>
<tr><td>Bearing 608ZZ Shielded</td><td><a href="https://www.amazon.com/gp/product/B002BBICBK/ref=oh_aui_detailpage_o04_s00?ie=UTF8&psc=1">Amazon</a></td><td>1 pack of 10</td><td>$8.00</td><td>$8.00</td></tr>
<tr><td></td><td></td><td></td><td></td><td>$213.50</td></tr>
</table>

_Note: All prices rounded up_

## Video
4 Axis CNC Cutter in action:

[![Wing Cutter in Action](https://raw.githubusercontent.com/c-devine/WingGcodeBuilder/snapshots/assets/img/wing-cut-small.png?raw=true)](https://www.youtube.com/watch?v=mL6x9N8o0wY "Wing Cut in Action")


# To Do
* Sketchup files
* STL files


