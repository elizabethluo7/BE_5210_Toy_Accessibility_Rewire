# An accessible controller for a motorized toy

**BE 5210 · Assistive technology · Arduino and electronics**

How could a child with limited mobility operate a motorized rabbit using a larger, easier-to-reach control?

I rewired the toy’s internal circuitry to accept large external buttons. An H-bridge made it possible to reverse the motor, giving the user control over both forward and backward movement.

## Prototype demonstration

![A hand operates the external controller and the rabbit moves across the workbench](bunny.gif)

The controller sits beside the rabbit, so the user can operate the toy from a fixed position while it moves. In this bench demonstration, the exposed wiring shows how the control box connects to the toy.

## Design decisions

- **Physical access.** Button size and placement were central to the design. A control has to be reachable and easy to activate for the intended user.
- **Motor control.** Reversing the polarity across the motor let the same mechanism drive in either direction.
- **Enclosure.** I considered how material choice would affect cost and durability if the controller were dropped.

## Tools and prototyping

I worked with an Arduino, force and flex sensors, an H-bridge, and soldered circuits. The fabrication work included CAD, laser cutting and 3D printing.
