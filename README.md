# CS 350 – Project

## Project Overview

This project was to build the low-level functionality of a smart thermostat using a Raspberry Pi. The thermostat reads temperature from an AHT20 sensor, displays information on a 16x2 LCD, uses LEDs to indicate heating and cooling, accepts input from three push buttons, and sends status updates over UART to simulate communication with a server. Everything is controlled through a state machine that cycles between the Off, Heat, and Cool states.

## What I Did Well

I think the biggest thing I did well was integrating all of the different hardware together into one working system. Most of the individual components weren't very difficult on their own, but getting them all to work together consistently took a lot more effort. I also think I did a good job keeping the thermostat organized both in terms of components and code implementation.

## Where I Could Improve

If I did this project again, I would spend more time designing before I started writing code. I changed parts of the program several times as new features were added, and that usually meant going back and adjusting code I had already written. I also learned that small mistakes can take a while to find. At one point my decrease button stopped working simply because the `when_pressed` callback had disappeared, and tracking down problems like that reinforced the importance of checking the simple things first.

## Tools and Resources

The biggest resource I added during this project was official documentation. I used the lab guides as a starting point, but I also spent a lot more time reading library documentation whenever something didn't behave the way I expected.

## Transferable Skills

This project gave me a lot more experience with debugging hardware and software together. Instead of guessing what was wrong, I got into the habit of testing one subsystem at a time before putting everything back together. That approach made troubleshooting much easier and is something I'll carry into future projects. I also became much more comfortable working with GPIO, I2C, UART, interrupts, and state machines.

## Maintainability, Readability, and Adaptability

I tried to keep the code organized by separating different responsibilities into their own methods instead of putting everything in one loop. The state machine kept the thermostat behavior easy to follow, and functions like `updateLights()` made it possible to reuse logic instead of repeating it. I also used comments throughout the program so it would be easier to understand if I came back to it later or if someone else needed to work on it.
