# AquaGuardian – Smart Water Drinking Reminder System

## Project Overview
AquaGuardian is an embedded systems project designed to remind users to drink water at regular intervals. It uses an LPC2148 microcontroller to manage reminders, track daily water consumption, and display information on an LCD.

## Features
- Set time and date using a 4×4 keypad.
- Set a daily water drinking goal.
- Display reminders on a 16×2 LCD.
- Activate a buzzer and LED when it is time to drink water.
- Track the number of glasses consumed.
- Indicate when the daily drinking goal is achieved.

## Hardware Components
- LPC2148 ARM7 Microcontroller
- 16×2 LCD Display
- 4×4 Matrix Keypad
- RTC (Real-Time Clock)
- Buzzer
- LEDs
- Push Button

## Working Principle
The system uses the RTC to monitor time and generates reminders at predefined intervals. When a reminder occurs, the LCD displays a drinking-water message, and the buzzer and LED alert the user. After drinking water, the user confirms using the keypad or button. The system updates the glass count until the daily goal is reached.

## Technologies Used
- Embedded C
- ARM7 (LPC2148)
- RTC
- GPIO Interfacing
- LCD Interfacing
- Keypad Interfacing

## Applications
- Daily water intake monitoring
- Personal hydration reminders
- Health and wellness applications

## Project Outcome
AquaGuardian provides a simple embedded solution for developing regular water-drinking habits through automated reminders and daily consumption tracking.
