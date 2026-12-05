# Compact Performance device picker

Baseline commit `af3cf7c2` and revised commit `b523c249` were each built with the website production build. The exported website demo runs in Chromium with the English UI, light theme, 100% interface zoom, and device scale factor 1. Its frame is 309 × 480 CSS pixels within the 1920 × 1080 full desktop preview. The data are the demo's built-in fixtures.

## Root menu bounds

The picker starts with CPU and Memory visible. Restoring devices in the visibility submenu increases the root menu from 208 to 448 px as its choice count increases from 2 to 10. On the baseline the lower edge overflows by 94 px. With this fix the menu moves up and stays 23 px inside the frame.

![Root menu during the transition](picker-bounds.png)

## Keyboard activation

Click the Battery checkbox, move the pointer off the menu, press Enter, then press Space. The DOM focus stays on the button. The crops are from the lower portion of the original screenshots.

![Checkbox before and after the key presses](picker-keyboard.png)

[Full baseline frames](baseline) · [Full revised frames](candidate)
