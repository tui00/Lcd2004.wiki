### Getting Started with Lcd2004

This guide shows the **bare minimum** to get your LCD2004 display working with Arduino. No `#define`s, no advanced settings — just working code.

---

#### 1. Include the Library

Add this line at the top of your sketch:

```cpp
#include <lcd2004.h>
```

---

#### 2. Create an LCD Object

Choose **one** of these two lines depending on your wiring:

**For 8‑bit mode** (uses 10 pins):  
```cpp
Lcd2004 lcd(3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 16, 2);
```
*Parameters:*  
- `3` = RS pin  
- `4` = E pin  
- `5–12` = D0–D7 pins  
- `16` = display width (characters)  
- `2` = display height (lines)  

**For 4‑bit mode** (uses 6 pins, recommended):  
```cpp
Lcd2004 lcd(3, 4, 9, 10, 11, 12, 16, 2);
```
*Parameters:*  
- `3` = RS pin  
- `4` = E pin  
- `9–12` = D4–D7 pins (only the upper 4 bits!)  
- `16` = width  
- `2` = height  

> **Note:** Adjust pin numbers to match your actual wiring.

---

#### 3. Initialize the Display

In the `setup()` function, add:

```cpp
void setup() {
  lcd.init();
}
```

This:  
- Sets up the pins as outputs.  
- Initializes the LCD in the correct mode (8‑bit or 4‑bit).  
- Clears the screen.  
- Returns the cursor to position (0,0).

---

#### 4. Print Text

In `loop()` or `setup()`, use:

```cpp
lcd.print("Hello, World!");
```

To clear the screen and print new text:

```cpp
lcd.clear();
lcd.print("New message!");
```

---

#### 5. Full Minimal Example

Here’s a complete sketch (4‑bit mode):

```cpp
#include <lcd2004.h>

// 4-bit mode: RS, E, D4, D5, D6, D7, width, height
Lcd2004 lcd(3, 4, 9, 10, 11, 12, 16, 2);

void setup() {
  lcd.init();  // Initialize LCD
  lcd.print("Hello!");        // Print text
}

void loop() {
  // Nothing here for now
}
```

---

#### What’s Next?

Once this works, you can try:  
- `lcd.setPosition(x, y)` — move cursor to specific coordinates.  
- `lcd.printf("Value: %d", someVariable)` — formatted output.  
- `lcd.clear()` — clear the screen.  
- `lcd.setCursor(true, true)` — turn on cursor and blinking.  

> **Tip:** If nothing appears, check:  
> - Contrast potentiometer (if your LCD has one).  
> - Correct pin numbers in the constructor.  
> - Power supply (LCD usually needs 5V).