This guide helps you set up, test, and troubleshoot the **Lcd2004** library for liquid crystal displays.

## Installation

### PlatformIO
1. Open your `platformio.ini` file.
2. Add the library dependency:
   ```ini
   lib_deps = tui00/Lcd2004
   ```
3. Save the file and let PlatformIO resolve dependencies.

### Arduino IDE
1. Download the library ZIP archive from the [[official repository](https://github.com/tui00/Lcd2004)](https://github.com/tui00/Lcd2004).
2. In Arduino IDE, go to **Sketch → Include Library → Add .ZIP Library**.
3. Select the downloaded ZIP file.
4. The library will be installed and available for use.

## Verification (Testing)

After installation, verify the library works correctly with a simple test sketch.

### Step 1: Create a Test Sketch

Use one of the example sketches from the library. Here’s a basic example for 8‑bit mode:

```cpp
#include <Arduino.h>
#include <lcd2004.h>

// 8-bit mode: RS, E, D0–D7, Width, Height
Lcd2004 lcd(3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 16, 2);

void setup() {
  lcd.init(LCD_FONT_5X8);
  lcd.print("Hello, World!");
}

void loop() {
  // Nothing here for a static test
}
```

### Step 2: Upload and Check

1. Connect your microcontroller (e.g., ATmega328P) to your computer.
2. Select the correct board and port in your IDE.
3. Upload the sketch.
4. If everything is set up correctly, “Hello, World!” should appear on your LCD.

## Common Issues and Solutions

### 1. No Display Output
- **Check wiring**: Ensure all pins (RS, E, D0–D7) are correctly connected to the microcontroller.
- **Verify power**: The LCD must receive proper voltage (usually 5 V).
- **Contrast adjustment**: If using a potentiometer, tweak it until characters become visible.
- **Pin configuration**: Double‑check the pin numbers in the `Lcd2004` constructor.

### 2. Garbled or Incorrect Characters
- **Wrong mode**: Confirm you’re using the correct mode (8‑bit vs. 4‑bit) in the constructor.
- **Font setting**: Try switching the font in `init()`: `lcd.init(LCD_FONT_5X10)`.
- **Timing issues**: Add a small delay (e.g., `delay(100)`) after `lcd.init()` to let the LCD stabilize.


### 3. Library Not Found
- **PlatformIO**: Ensure `lib_deps` is in the correct environment section of `platformio.ini`.
- **Arduino IDE**: Verify the library folder is in `Documents/Arduino/libraries/`. Restart the IDE if needed.


### 4. Compilation Errors
- **Missing dependencies**: Make sure `<Arduino.h>` and `<inttypes.h>` are available.
- **Conflicting defines**: If you use custom `#define` flags (e.g., `LCD_D_USE_BUFFER`), ensure they’re placed before `#include <lcd2004.h>`.
- **Version mismatch**: Check that your IDE/PlatformIO supports the library version (v1.3.3).


### 5. Buffer Mode Not Working
- **Flush required**: When using `LCD_D_USE_BUFFER`, call `lcd.flush()` to update the display:
  ```cpp
  lcd.print("Text");
  lcd.flush();  // Sends buffer to LCD
  ```
- **Buffer overflow**: The buffer holds 0x4F (79) characters. Avoid exceeding this limit.


## Additional Tips

- **Use examples**: The library includes several example sketches (e.g., `demo`, `four_bit`) that cover different modes and features.
- **Consult documentation**: Refer to `README.md` and `lcd2004.h` comments for detailed function descriptions.
- **Report issues**: If problems persist, open an [[issue on GitHub](https://github.com/tui00/Lcd2004/issues)](https://github.com/tui00/Lcd2004/issues) or contact the author via [[Telegram](https://t.me/tui00abc)](https://t.me/tui00abc). Include:
  - Library version
  - Microcontroller model
  - Display type (e.g., 16×2, 20×4)
  - Steps to reproduce the issue

  - Relevant code snippets


---
**Note**: Always double‑check pin mappings and power connections before uploading code. Incorrect wiring can damage the LCD or microcontroller.