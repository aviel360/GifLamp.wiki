GifLamp
GifLamp is an interactive LED matrix powered by ESP32, designed to offer a versatile platform for playing classic games, displaying pictures, and showcasing animated GIFs. This creative and engaging project combines hardware and software to produce mesmerizing visual experiences.

Project Description
GifLamp consists of two applications:

Phone App: This app provides full control over the LED matrix, allowing users to switch between four modes:

Serial Input Mode: Enables real-time communication between the WPF app and the LED matrix.
Tetris Mode: Transforms the LED matrix into a gaming screen for playing Tetris.
Snake Mode: Turns the LED matrix into a platform for an entertaining game of Snake.
Pixel Art Mode: Displays GIFs statically using parametric functions, creating captivating pixel art.
WPF Application: The WPF application empowers users to upload, edit, and create GIFs. These GIFs can then be sent to the LED matrix for display. The LED matrix can save the GIFs onto an SD card.

Libraries Used
The project utilizes the following libraries for the ESP32:

FastLED.h - Version 3.6.0
LEDMatrix.h - Version 0.3.0
LEDSprites.h
LEDText.h (Update December 2021)
FontMatrise.h (Update December 2021)
Blue0toothSerial.h
SD.h
SPI.h
Project Structure
The main directory contains the following files and directories:

GifAppMobileSetup.apk: Phone application installation file (Android app).
GifAppDesktopSetup.msi: WPF application installation file (Windows app).
GifApp: Contains files intended for the WPF application.
MatrixCode: Contains the .ino file, which is the ESP32 runtime file. It also contains header files that contain state classes present in the matrix for GIF animations, pixel art, Snake game, Tetris game, and the menu. Additionally, there are Bluetooth and SD communication wrappers and default test patterns.
PhoneApp: Contains the .aia file for editing the mobile app (MIT app inventor).
Presentation: Contains files used for project presentation, including the presentation and poster.

Installation
To install the WPF application all that is required is to download the installation file 'GifAppSetup.msi' and follow the instructions.
To install the mobile application, download the 'GifLampMobileSetup.apk' file to  your mobile, install the application and authorize the application to access nearby devices (settings -> application management -> long press on the application -> permissions -> nearby devices -> have permission)

Usage 
Mobile app:
The phone application provides full control over the LED matrix, allowing users to switch between four modes:
The first mode is a serial input mode which enables real-time communication between the WPF application and the LED matrix.
The second mode is a tetris mode which transforms the LED matrix into a gaming screen for playing tetris.
The third mode is a snake mode which turns the LED matrix into a platform for the classic game of snake.
The last mode is a pixel art mode which displays GIFs statically using parametric functions, creating captivating pixel art.

Desktop app:
The WPF application allows users to upload, edit and create GIFs which will be shown on the led matrix.