### How it works
KBMAP use [python-evdev](https://github.com/gvalkov/python-evdev) to communicate with input devices.

Setup:
 1. Find device with specified name
 2. [Grab](https://python-evdev.readthedocs.io/en/latest/apidoc.html?highlight=grab#evdev.device.InputDevice.grab) it
 3. Create [uinput](https://python-evdev.readthedocs.io/en/latest/apidoc.html#module-evdev.uinput) device that will [write](https://python-evdev.readthedocs.io/en/latest/apidoc.html#evdev.eventio.EventIO.write) mapped keystrokes
 4. Listen for input keyboard events
 5. Handle them

Handling keystroke:
 1. Receive key event (`EV_KEY`)
 2. Get other active keys (aka. modifiers) and create `Combination`
 3. Match combination with configured mappings
 - If match with any: pass mapped combination to `uinput` with currently pressed modifiers
 - If not matched with any: pass it directly to `uinput`