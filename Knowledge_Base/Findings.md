The purpose of this file is to record all the information that I think is important as I work on the project, such as knowing where to find information in a data sheet, best practices, some technical knowledge on parts of circuits, etc. 

Additionally, I think writing all of this down is helpful for me to practice explaining concepts for reinforcement, hopefully allowing me to be able to compartmentalize information and learn better.

Table of Contents:
- [Technical Info](#technical-info)
  - [Circuits](#circuits)
    - [Pull Up/Down Resistors](#pull-updown-resistors)
    - [Capacitors](#capacitors)
    - [Diodes](#diodes)
      - [Zener](#zener)
      - [Schottky](#schottky)
    - [Transistors](#transistors)
    - [LDOs](#ldos)
  - [Peripherals](#peripherals)
    - [USB Integration](#usb-integration)
  - [Git](#git)
- [Best Practices](#best-practices)
  - [Schematic Capture](#schematic-capture)
  - [Component Selection](#component-selection)
  - [PCB Layout](#pcb-layout)
- [Tips \& Tricks](#tips--tricks)
  - [Component Selection](#component-selection-1)
- [Nice to Know](#nice-to-know)
  - [Datasheet Reading](#datasheet-reading)
- [Other](#other)

# Technical Info

## Circuits

### Pull Up/Down Resistors

This was actually learned in ECE385 instead of the project, but I figured I should include this here since I've mentioned it in other parts of the repo. The purpose of these is to hold a pin in a default state. A connection is made to Vdd/GND via a switch/push button to turn the pin on.

Active low = a pin is activated when it receives a low signal (typically GND)

Active high = a pin is activated when it receives a high signal (typically whatever is the set voltage for the component, ex. 3.3V, 5V, 9V)

For active low components, you want to use a pull *up* resistor, and for active high components you want a pull *down*. 

For some examples of what they look like,

![Example of pull up and pull down resistors, showing each circuit with an open and closed switch + voltage calculations](https://cdn.discordapp.com/attachments/811740146097324063/1587342902496067664/image.png?ex=6b3497c7&is=6b334647&hm=bbcd4a519132ae1c267b35871ff3c93a3e6d913f8f2031396a770b3b725d8f3c)

Here, you can see that pull up resistors provide the circuit with a non-zero input, but as soon as the switch closes the voltage at the node becomes zero. This makes it necessary for an active low circuit, The opposite can be seen with the pull down resistor. 

Also note that the resistor is there to protect against shorts when the switch closes.

### Capacitors

When reading the datasheet of a chip, or any complex component, you'll notice that the power schemes will always have a bunch of capacitors, with values varying between 100nF and 4.7uF. 

Smthn smthn decoupling caps, acting as charge reservoir for whatever chip is connecting to bc of trace inductance (chip makes sharp current increase and inductance resists that so voltage getting to ckt drops and that's bad), purpose as a filter, noise reduction, decoupling vs non decoupling cap

### Diodes

#### Zener

#### Schottky

### Transistors

### LDOs

Stuff about PSRR, how it compares to a buck converter, power dissipation & temperature considerations, dropout voltage, quiescent current

skibidi

## Peripherals

### USB Integration

## Git

# Best Practices

## Schematic Capture

## Component Selection

## PCB Layout

# Tips & Tricks

## Component Selection

# Nice to Know

## Datasheet Reading

From what I've seen so far, they'll usually tell you directly how to wire up a chip. Power schemes are where you'll generally find what components you need and configurations to put them in for pin protection. Some special pins like the NRST also may have their own section.

In the case of STMicroelectronics, they also have hardware application guides available for you to look through, usually titled AN----, where ---- is replaced by a string of numbers. I believe these are for more general things, such as USB integration and BOOT0 configurations. I'm not sure there's documentation of the same format for things like the ESP32 or Arduino, though.

As with all ginaminosaurus documents, CTRL + F is your best friend.

# Other