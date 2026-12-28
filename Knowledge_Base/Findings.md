The purpose of this file is to record all the information that I think is important as I work on the project, such as knowing where to find information in a data sheet, best practices, some technical knowledge on parts of circuits, etc.

Table of Contents:
- [Technical Info](#technical-info)
  - [Circuits](#circuits)
    - [Pull Up/Down Resistors](#pull-updown-resistors)
    - [Capacitors](#capacitors)
    - [Diodes](#diodes)
      - [Zener](#zener)
      - [Schottky](#schottky)
    - [Transistors](#transistors)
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

This was actually learned in ECE385 instead of the project, but the purpose of these is to hold a pin in a default state. A connection is made to Vdd/GND via a switch/push button to turn the pin on.

Active low = a pin is activated when it receives a low signal (typically GND)

Active high = a pin is activated when it receives a high signal (typically whatever is the set voltage for the component, ex. 3.3V, 5V, 9V)

For active low components, you want to use a pull *up* resistor, and for active high components you want a pull *down*. 

*Note for self: add some imgs to show what these look like & explain*

### Capacitors

### Diodes

#### Zener

#### Schottky

### Transistors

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