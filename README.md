# Raspberry Pi Pico 2W with 1.3 Inch OLED Display

This project demonstrates how to interface a **1.3-inch I2C OLED display** with the **Raspberry Pi Pico 2W** using Arduino IDE.

The OLED first displays a welcome screen:

```text
RASPBERRY PI
PICO 2W
SERIES

After 3 seconds, it displays a large smooth scrolling message:

Welcome to MUFA Tech Solutions YouTube Channel
Components Required
Raspberry Pi Pico 2W
1.3 Inch I2C OLED Display (SH1106)
Jumper wires
USB cable
Arduino IDE
OLED Pin Connections
OLED Pin	Raspberry Pi Pico 2W Pin	GPIO
VCC	3V3 OUT	3.3V
GND	GND	GND
SDA	GP4	GPIO 4
SCL	GP5	GPIO 5

Important: Power the OLED using 3.3V only.

Arduino IDE Setup
Open Arduino IDE.
Install Raspberry Pi Pico boards package.

Select board:

Raspberry Pi Pico 2W
Install the following libraries from Library Manager:
Adafruit GFX Library
Adafruit SH110X
OLED I2C Address

This project uses the I2C address:

#define OLED_ADDRESS 0x3C

If your OLED does not display anything, try changing it to:

#define OLED_ADDRESS 0x3D
Features
SH1106 OLED display support
Raspberry Pi Pico 2W I2C communication
Startup welcome screen
Large scrolling text
Smooth one-line scrolling animation
Adjustable scrolling speed
Change Scrolling Speed

Find this line in the code:

delay(18);

Use a smaller value for faster scrolling:

delay(8);

Use a larger value for slower scrolling:

delay(30);
Change the Scrolling Message

Edit this line in the code:

const char scrollText[] =
  "Welcome to MUFA Tech Solutions YouTube Channel      ";

Example:

const char scrollText[] =
  "Subscribe to MUFA Electronics for more projects      ";
Project Folder Structure
Raspberry-Pi-Pico-2W-OLED-Scrolling-Text/
│
├── Raspberry_Pi_Pico_2W_OLED_Scrolling_Text.ino
└── README.md
Author

MUFA Tech Solutions

YouTube: MUFA Tech Solutions

License

This project is open source and can be used for learning, educational, and personal projects.
