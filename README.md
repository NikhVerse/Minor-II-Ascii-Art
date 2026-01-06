# Minor-II-Ascii-Art

A Python project that generates a detailed ASCII portrait through explicit coordinate mapping. Unlike standard converters that process images dynamically, this script utilizes pure **conditional logic (if-elif-else)** to assign specific characters to a 55x45 grid.

## Project Logic

This project demonstrates the use of fundamental programming concepts without relying on external libraries like `Pillow` or `OpenCV`.

* **Grid System:** The canvas is defined as a `55 (width) x 45 (height)` grid.
* **Nested Loops:** The script iterates through every `row` and `col` using nested `for` loops.
* **Conditional Mapping:**
    * The code checks the specific coordinate `(row, col)` of the current iteration.
    * Based on the hardcoded logic, it assigns a specific ASCII character (e.g., `:`, `@`, `#`, `.`) to that position to form the final image.
    * This approach gives absolute control over every single pixel/character in the output.

## Tech Stack
* **Language:** Python 3
* **Libraries:** None (Standard Library only)
* **Editor:** VS Code

## How to Run

Since this project requires no external dependencies, it is very easy to run locally in VS Code.

1.  **Clone or Download** this repository.
2.  **Open the folder** in VS Code.
3.  **Run the script** via the terminal:

    ```bash
    python Minor II - ASCII Art.py
    ```

4.  **View Output:** The ASCII art will be printed directly into your terminal window.

## Output Preview

The script currently renders a portrait of **Kayadu Lohar** using a variety of shading characters:
* Darker tones: `@`, `%`, `#`
* Mid tones: `*`, `+`, `=`
* Lighter tones: `:`, `.`, `-`

## Author
**[Nikhil Kumar Sahu]**
*Engineering Student | Minor II Project*

---
*Read my articles on Medium:* [https://medium.com/@NikhVerse](https://medium.com/@NikhVerse/painting-with-code-how-i-built-a-hardcoded-ascii-art-generator-in-python-bb5c641e54ed)
