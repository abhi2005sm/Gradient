# Gradient Color Generator

This is a simple HTML, CSS, and JavaScript project that generates a random linear gradient background.  
You can change the left or right gradient color by clicking the respective buttons, and the generated CSS code will be displayed.

## Features
- **Random Gradient Generation** – Click "Left" to change the first color or "Right" to change the second color.
- **Live Background Preview** – The background updates instantly with the new colors.
- **CSS Code Display** – The exact `background-image` CSS is shown for copying.

## How It Works
1. The `sum()` function generates a random hex color.
2. Two colors (`rgb` and `rgb2`) are used to create a gradient.
3. Event listeners on the buttons update either the first or second color.
4. The `updateGradient()` function applies the new gradient to the background and updates the displayed CSS code.

## Usage
1. Save the file as `button2.html`.
2. Open it in your browser.
3. Click **Left** to change the first color.
4. Click **Right** to change the second color.
5. Copy the generated CSS from the code box if you want to reuse it.
