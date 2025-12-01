# Arduino Nano & SSD1306 OLED Display - "Microly" Text Project

This repository contains an Arduino sketch demonstrating how to use an Arduino Nano with an SSD1306 OLED display to show the text "Microly." The code can be adapted for static display, or basic scrolling effects.

## 🚀 Project Overview

This project serves as a foundational example for interfacing an Arduino Nano with a common I2C-based SSD1306 OLED display. It's a great starting point for beginners in embedded systems and those looking to add a small, crisp display to their Arduino projects.

The current sketch `microly1.ino` (or your updated sketch name) will:
* Initialize the SSD1306 OLED display.
* Display the text "Microly" on the screen.
* (If using the scrolling code) Demonstrate basic text scrolling or line-wrapping.

## ⚙️ Hardware Requirements

To replicate this project, you will need:

* **Arduino Nano:** 1
* **SSD1306 OLED Display (128x32 or 128x64 I2C compatible):** 1 (Adjust `SCREEN_HEIGHT` in code if using 128x64)
* **Breadboard:** 1 (for easy connections)
* **Jumper Wires (Male-to-Male):** 4-5
* **USB Mini-B Cable:** To program the Arduino Nano

## 🔌 Wiring Guide

Connect the SSD1306 OLED display to the Arduino Nano as follows:

| OLED Pin | Arduino Nano Pin |
| :------- | :--------------- |
| GND      | GND              |
| VCC      | 5V (or 3.3V if your OLED specifies it) |
| SCL      | A5               |
| SDA      | A4               |

**Note:** Double-check your specific OLED module for its VCC requirements (some are 3.3V, others 5V). Most 128x32/128x64 SSD1306 OLEDs work well with 5V from the Arduino Nano.

## 💻 Software Setup

1.  **Arduino IDE:** Download and install the Arduino IDE from [arduino.cc](https://www.arduino.cc/en/software).
2.  **Install Libraries:**
    * Open the Arduino IDE.
    * Go to `Sketch > Include Library > Manage Libraries...`
    * Search for and install:
        * **"Adafruit SSD1306"**
        * **"Adafruit GFX Library"** (this is a dependency for SSD1306, so install it first or alongside)
3.  **Open the Sketch:**
    * Download the `microly1.ino` file from this repository.
    * Open it in the Arduino IDE.
4.  **Configure Arduino IDE:**
    * Go to `Tools > Board` and select **"Arduino Nano"**.
    * Go to `Tools > Processor` and select **"ATmega328P (Old Bootloader)"** or **"ATmega338P"** depending on your Nano version. (If you have issues, try the other option.)
    * Go to `Tools > Port` and select the serial port corresponding to your connected Arduino Nano.
5.  **Upload the Code:**
    * Click the **"Upload"** button (right arrow icon) in the Arduino IDE.
    * Once uploaded, you should see "Microly" displayed on your OLED screen!

## 📄 Code Explanation

The core of the code involves:

* **`#include <Adafruit_SSD1306.h>` & `#include <Adafruit_GFX.h>`:** Including the necessary libraries.
* **`#define SCREEN_WIDTH 128` & `#define SCREEN_HEIGHT 32/64`:** Defining your OLED dimensions.
* **`Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);`:** Initializing the display object (check `0x3C` or `0x3D` address).
* **`display.begin(...)`:** Starting communication with the OLED.
* **`display.clearDisplay()`:** Clears previous content.
* **`display.setTextSize()`, `display.setTextColor()`, `display.setCursor()`:** Functions to set text appearance and position.
* **`display.print()` / `display.println()`:** Writes text to the display buffer.
* **`display.display()`:** Sends the content from the buffer to the actual OLED screen.

Feel free to modify the `message` variable and experiment with different text sizes, colors, and positions!

## 💡 Customization & Further Exploration

* **Displaying Custom Images/Bitmaps:**
    If you want to display your own custom graphics (like a logo), you'll need to convert your image into a monochrome bitmap C array compatible with the Adafruit GFX library.
    1.  **Resize your image:** First, resize your image to the exact dimensions of your OLED (e.g., 128x32 or 128x64 pixels). A useful online tool for this is [imageresizer.com](https://imageresizer.com/).
    2.  **Convert to C Array:** Then, convert the resized image to a 1-bit monochrome C array. A great online tool for this is [javl.github.io/image2cpp/](https://javl.github.io/image2cpp/). Ensure you select the correct width, height, and "Adafruit GFX" or "Horizontal / Vertical byte order" settings for proper display.
    3.  Once converted, paste the generated C array into your sketch and use `display.drawBitmap()` to show it.
* **Scrolling Text:** Implement custom scrolling effects (left, right, up, down).
* **Sensor Data:** Display readings from sensors (temperature, humidity, etc.).
* **Graphics:** Draw custom bitmaps or simple shapes using the `Adafruit_GFX` library functions.
* **Menu System:** Create a simple menu with buttons to navigate options.

## 🤝 Contributing

Feel free to fork this repository, make improvements, or use the code in your own projects. If you have suggestions or find issues, please open an issue or pull request.

---
