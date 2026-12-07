# AquaGarden – Smart Water Drinking Reminder System

## Project Overview

AquaGarden is an embedded system project designed to remind users to drink water at regular intervals. The system displays the current time, drinking goals, and remaining goals on an LCD. It uses a buzzer and LED indicators to notify the user when it is time to drink water.

The project is developed using the **LPC2148/LPC21xx microcontroller family** and embedded C.

## Features

- Displays real-time clock information.
- Provides water-drinking reminders.
- Uses a buzzer and LED indicators for alerts.
- Tracks daily water-drinking goals.
- Displays completed and remaining goals.
- Allows users to modify RTC time through a keypad.
- Allows users to change reminder duration and daily goals.
- Provides a menu using an external interrupt button.
- Uses a 16×2 LCD for displaying system information.

## Hardware Components

- LPC2148 / LPC21xx Microcontroller
- 16×2 LCD Display
- 4×4 Matrix Keypad
- RTC (Real-Time Clock)
- Buzzer
- LED Indicators
- Push Buttons
- Power Supply

## Software Requirements

- Embedded C
- Keil µVision IDE
- LPC21xx device support
- Flash programming utility compatible with the target board

## Project Working

1. The microcontroller initializes the LCD, keypad, RTC, and interrupt.
2. The LCD displays the current time and drinking goals.
3. The system checks the reminder interval.
4. When the reminder condition is reached, the buzzer and LED alert the user.
5. The user can acknowledge the reminder using the button.
6. The system updates the completed and remaining drinking goals.
7. The user can press the external interrupt button to open the menu.
8. Through the menu, the user can modify the RTC time, reminder duration, and daily goals.

## External Interrupt

The project uses **EINT0** on P0.1 to provide menu access.

When the interrupt button is pressed, the interrupt service routine displays the menu on the LCD. The user can select time modification, goal settings, or exit.

## Project Structure

The source code is organized into modules:

- `main.c` – Main application logic
- `display.c` – LCD display and status information
- `reminder.c` – Water reminder and alert logic
- `interrupt.c` – External interrupt and menu handling
- `KPM.c` – Keypad scanning and numeric input
- `lcd.c` – LCD driver functions
- `rtc_main.c` – RTC initialization and time/date functions
- `delay.c` – Delay functions
- Header files – Definitions, macros, and function declarations

## Applications

- Embedded systems learning
- Microcontroller peripheral interfacing
- RTC and LCD interfacing
- Interrupt handling
- Keypad-based user interface
- Embedded C project development

## Author

**B. Vinay**

B.Tech – Electrical and Electronics Engineering

## License

This project is intended for educational and learning purposes.
