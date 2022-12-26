# Need Statement
"Vindya hostel" is in need of cloth folding machine to ease their work
# Introduction to cloth folding machine
People nowadays have been living with tight schedule in their
daily life. Household chorus despite gender discrepancy has
been a burden for many. Among the entire chorus that are
time and energy consuming is the part where laundries are
concern. This work is a burden for many and sometimes tiring
depending on the amount of clothing and number of people in
a house. Clothes such as shirts, pants and undergarments are
the usual and if multiplied by the number of person in a
family, will consume a lot of time and energy. This is a
predicament for an average person that needs to be resolved.
The process flow of a laundry usually are, washing, drying
and folding thus an idea of a machine that can fold clothes are
presented in here, among many categories of clothing, the Tshirt is chosen as a test focus and the project is conducted
based on the T-shirt folding flow based on Fig below.
 
Figure shows the idea on how the t-shirt folding machine will
fold the t-shirt; the picture on the left shows the shirt is placed
front to back (shows as the dotted line of the collar and
buttons). The red dotted lines are the parts where the machine
will fold the t-shirt and lastly becoming the one near the right.
This idea is presented as an aid for people to speed up the
folding process and proceeding with other chorus. This
machine intends to aid those with tons of shirts are involved
such as in the laundry service, hotels, hospitals and many
more places that is associated with ample of clothing. This
machine promises to deliver folded t-shirt with precise folding
scale and speed up time as well as being unguided. In order to
achieve the objective of the project, there are several scopes
that have been outlined. The scope of this project includes
using the usage of microcontroller AT89S52, build hardware
for the system, and interface the hardware to a dc gear motor.
4 dc gear motors are used to control the motion of the folding
material. The KEIL software is used to design the circuit and
run the simulation. This project only focuses on folding tshirts as the test focus.
***


# Table:Information Collected by Various Sources
|Sl. NO|Components or parts Used|Mechanism or Working Principle|Materials|links|
|-----|-------------------------|-------------------------------|---------|---------|
|1|Switches to turn ON OFF|Switch on and off the electrical current that flows for the process of folding the cloth|Plastic|https://youtu.be/vkcJy7h9Dms|
|2|Arduino|Programs can be loaded on to it form the easy to use Arduino computer program|-Electric component -Plastic|https://youtu.be/fJWR7dBuc18|
|3|Servo motor|A servomotor is a rotary actuator or linear actuator that allows for precise control of angular or linear position,velocity and acceleration|-Electric component -Plastic|https://youtu.be/ditS0a28Sko|
|4|Board|Base for clothes folder and handle to grip|Plastic board|1.5ft*1.5ft*1.5ft https://youtu.be/uvHfOHRVqIY|
|5|Male to male jumper wire|Jumper wires are used for making connections between bread board and arduino's header pins|Plastic|https://youtu.be/Szv1ZHo4WoY|

# Importance of cloth folding machine
For example, folding your articles of Benefits to folding laundryclothing allows for you to have much more room to store them. Whether you are putting laundry away in a drawer, or packing up for a trip, you will be provided much more volume by reducing the amount of space each individual article takes up. This way, it is easy to store everything in one contained area, rather than having to find a new spot to put away the clothes that wouldn’t fit with the rest.

Folding greatly reduces the amount of wrinkles and creases in your laundry. When you go out in a new shirt or pair of pants, you want to look your best. Wrinkled-up clothing makes the wearer look disheveled and harder to take seriously. Wearing smooth, properly folded attire both looks good and feels right.

Organization is key for a peaceful daily routine, and folding your clothes is a key part of organizing. Folded clothes in a stack are easy to access, and to group together with articles of a similar nature. This process will make your life much easier than attempting to locate a certain piece of clothing in an unmanageable pile.
# Working componets of an cloth folding machine

Power Supply
The power supply block consists of four 3.7 V rechargeable lithium-ion batteries, two voltage
regulators and a protection circuit. The lithium-ion batteries are the power source of the project.
The protection circuit has both under-voltage and over-voltage protection to handle the overcharge and over-discharge of the battery. The first type of voltage regulators step down the
battery voltage to 5.8 V to supply the servo motors; while the second type of voltage regulator
steps down the battery voltage to 5 V to supply the control unit, sensing unit and user interface.

Sensing Unit
The sensing unit consists one IR sensor.the PIR sensor checks for
the user’s hands and arms in the board area.sensors were specifically customized to meet
the requirements of this folding the clothes

User Interface
The user interface includes a RGB LED and a reset button. The LED can change colors to
indicate the operating status of the folding machine for the user. The reset button enables the user
to reset the current operation when the machine enters an error state.

Mechanical
The mechanical unit consists of three servo motors, which provide high torques to flip the plastic
boards during the folding process. We opened each servo motor and soldered an extra wire on
the motor driver to get the feedback signal.

Control Unit
The control unit is a single ATMEGA 328P chip, which includes a flash memory that stores the
operation code. This chip can interpret signals from other blocks and send corresponding
commands to each module. The software code is written in Arduino programming language. 


# Design 1
**Sumanth Manjunath Shetty,**
**Roll no:140**

![image](https://user-images.githubusercontent.com/119607564/209479896-02e527e0-23f1-48a2-aabd-feba0fd608ab.png)

This is the Cloth folding Machine,Automatic Folding Machine FX23: Fx23 is an automatic folding platform that can easily fold
lots of clothes in a short time. It is really easy to operate with just two buttons. One of its strong
merits is that it can stack those folded clothes after. However, it is an industrial product not
suited for a household environment.
FoldiMate: FoldiMate Folding Machine is a robotic clothes folding machine which can easily
handle most of types of clothes including pants, shirts and towels with its easy clipping function.
Moreover, FoldiMate enables internet connection which largely improves user experience. One
drawback is that it is not available yet and is costly
For ease of manufacturing, our design consists of several parts that can be easily created and
assembled. The final prototype was improved from the rough design such as: Instead of a bottom
and top for the casing, the prototype is held by four vertical boards, which can hold the flipping
boards on top with ease and are also much easier to be manufactured.

Working prototype video of cloth folding machine:(https://youtu.be/rhWaHSUVGco)

# Design 2
**Snehaaparna Elakolagad,**
**Roll no:117**

![image](https://user-images.githubusercontent.com/119607564/209479775-144f75af-4140-4e30-bbeb-d2e713385fdf.png)

cloth Folding Maxhine:The user clips the piece of clothing on two hooks and the item is pulled into the machine. Then a series of rollers and arms moves in all directions to straighten and fold it. The machine can fold shirts, but not large items like sheets.
This project introduces the design process and design results of a cloth folding machine. Since
clothes folding is always a tedious process for most people, it is a good idea to produce a
machine that can reduce the work and time of folding clothes. The cloth folding machine is
designed and produced by a group of three engineering students. The final product is designed
for household use and is intended to compete against similar existing products. The design
process includes research in background information and relevant standards, needs specification,
concept generation and selection, and engineering analysis. The prototype was built based on
calculations and simulations in Solidworks. The design uses several combinations of gears and
cranks to flip the boards and thus fold the clothes that is put on the platform by the user. The
final product achieved several of the performance goals, including completing one cycle in less
than 20 seconds, less than 20 pounds, completing ten cycles consecutively without failure and
having at least two folding patterns. The major problem of this final product is that it did not fold
the clothes in a good shape and it could not switch patterns automatically. Further improvements
could still be done.We used a stepper motor to drive gear combinations to flip boards of two sides. The left boards
is to be set to flip first. When left board falls down, the right board goes up. In addition, the
stepper motor is set to have a 7 seconds lag between two full cycles. In addition, the whole
design, manufacturing, and assembly are finished in time as they were planned on our project
Gantt Chart.

Working prototype video of cloth folding machine:https://youtu.be/gGlLr4Ftdfc

# Design 3
**Vamshika Gujjal,**
**Roll no:118**

![image](https://user-images.githubusercontent.com/119607564/209479980-6f948bd7-2e13-4e08-a085-33212603c8a9.png)

This machine consists of a hanger (or several) which can fold inside and down in the middle and
in the parts where the shoulders of the T-shirt are. The hanger can travel along a sloped rail to a
U-shaped gate which can move up. The shape of the gate will fold the shirt (and the hanger)
widthwise close to the shoulders while the upward motion of the gate will fold the shirt
lengthwise. The hanger will now collapse completely, dropping the shirt onto a slide which leads
to a basket below.
Under the budget of 6000rs, the final expense was successfully controlled to be lower than the
budget. We bought cheap boards from HomeDepot and also borrowed the motors from school’s
inventory. In addition, most of the parts are cutted by laser cutter from the architecture school.
To better help users to control the clothes folding machine, there are only two buttons on the
machine. One button is the start button. Once the start button is pressed, the clothes folding
machine will automatically fold either shirt or pant. The other button is switch button. Once the
switch button is pressed, the machine will switch its folding function.

WORKING PROTOTYPE VIDEO : (https://youtu.be/tm4zm0hK72k)


# Design 4
**Rohan Magadum,**
**Roll no:138**

![Screenshot (18)](https://user-images.githubusercontent.com/119342581/209470215-2b957571-6b48-4f78-ba2d-8ec1ee9ebf85.png)

Cut an 8.5 in (22 cm) wide and 17 in (43 cm) long piece of cardboard. You can use a straight piece of cardboard or cut apart a cardboard box. Measure out your piece and use a box cutter to cut it out in a straight line.[[1]](https://www.wikihow.com/Make-a-T-Shirt-Folder#_note-1)
If you wear larger than an XL size T-shirt, add 2 inches (5.1 cm) onto both measurements before you cut out your panels.

Cut out 2 more identical pieces of cardboard. Grab some more cardboard and cut out and measure 2 more panels that are the same size as the first piece. Use the first piece of cardboard you cut out as a guide to make sure they’re all the same size.[[2]](https://www.wikihow.com/Make-a-T-Shirt-Folder#_note-2)
If the panels aren’t all the same length, use your box cutter to cut off the excess until they’re even.

Lay all 3 panels side by side lengthwise. Pick a flat surface, like the table or the floor, and spread your cardboard pieces out. Line the panels up lengthwise without any space in between them so they make one tall piece of cardboard.[[3]](https://www.wikihow.com/Make-a-T-Shirt-Folder#_note-3)
If there are any gaps between the panels, your T-shirt folder might not work as well.

Tape the top half of the panels together. Grab a roll of masking tape or duct tape and stick the 3 panels together so they’re still side by side. Use 2 different pieces of tape to attach them, but only tape the top half of the panels together so the bottom can still bend.[[4]](https://www.wikihow.com/Make-a-T-Shirt-Folder#_note-4)
Your T-shirt folder will need to fold upwards, which is why you need to leave a gap at the bottom of the panels.

Working prototype video (https://youtu.be/tm4zm0hK72k)

# # **working prototype video**
The final product succeeded in folding half of the shirt. The flipping board on the left worked
well and folded the left half of the shirt, while the other half of the shirt was not folded because
the flipping board on the right side did not rotate to a large enough degree and the angular
velocity did not reach a certain value. The performance can be improved by changing the
dimensions and positions of the gear-crank mechanism to rotate the right flipping board by a
larger degree.

1.Working prototype video of cloth folding machine: (https://youtu.be/rhWaHSUVGco)

2.Working prototype video of cloth folding machine (https://youtu.be/C76osXtpLeM)

3.WORKING PROTOTYPE VIDEO : (https://youtu.be/tm4zm0hK72k)

4.WORKING PROTOTYPE VIDEO : (https://youtu.be/cv7y2n0fOhw)