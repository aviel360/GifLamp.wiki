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

BluetoothGifLamp.apk: Phone application installation file (Android app).
GifAppSetup.msi: WPF application installation file (Windows app).
GifApp: Contains files intended for the WPF application.
MatrixCode: Contains the .ino file, which is the ESP32 runtime file. It also contains header files that contain state classes present in the matrix for GIF animations, pixel art, Snake game, Tetris game, and the menu. Additionally, there are Bluetooth and SD communication wrappers and default test patterns.
PhoneApp: Contains the .aia file for editing the mobile app (MIT app inventor).
Presentation: Contains files used for project presentation, including the presentation and poster.
Installation
[Provide detailed instructions on how to set up and install the GifLamp project, including how to install the Phone App and the WPF Application. Include hardware requirements, software dependencies, and configuration steps.]

Usage
[Explain how to use the Phone App to interact with the LED matrix and switch between different modes (Serial Input, Tetris, Snake, Pixel Art). Provide examples of how to upload, edit, and create GIFs using the WPF Application.]

Contributing
[If you welcome contributions from the community, provide guidelines for contributing to the project. Explain how users can report bugs, request new features, and submit pull requests.]

License
[Specify the license under which GifLamp is distributed. Choose an open-source license that aligns with your intentions.]

Acknowledgments
[Thank Daniel Elgarici, Aviel Cohen, Evgeny Lambord, and any other individuals, projects, or resources that have contributed to the development of GifLamp.]

Contact
[Provide your contact information (e.g., email) for users or contributors to reach out for questions or support.]

Support
[Explain how users can seek support or report issues related to the GifLamp project.]