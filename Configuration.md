### Configuration
As a configuration file you need to provide python `.py` file with global variable named `mappings`. It contain a list of `Mapping` objects and define mapping behavior.

Example configuration to map `ijkl` keys to act as arrow keys while `Caps Lock` is pressed.
 * Using explicit syntax (for simple keystrokes):
   ````python
   # config.py
   from combination import Combination
   from key import *
   from mapping import Mapping
   
   mappings = [
       Mapping(Combination(J, [CAPSLOCK]), Combination(LEFT)),
       Mapping(Combination(K, [CAPSLOCK]), Combination(DOWN)),
       Mapping(Combination(L, [CAPSLOCK]), Combination(RIGHT)),
       Mapping(Combination(I, [CAPSLOCK]), Combination(UP))
   ]
   ````
 * Using `bind` method:
   ````python
   # config.py
   from key import *
   
   from mapping import Mapping
     
   mappings = Mapping.bind(
       [CAPSLOCK],
       [
           J, K, L, I
       ],
       [],
       [
           LEFT, DOWN, RIGHT, UP
       ]
   )
   ````
 * Using `bind` method and providing full keyboard layout (preferred for "layer mappings"):
   ````python
   # config.py
   from key import *
   
   from mapping import Mapping
   
   mappings = Mapping.bind(
       [CAPSLOCK],
       [
           ESC, F1, F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F12, SYSRQ, SCROLLLOCK, PAUSE,
           GRAVE, K1, K2, K3, K4, K5, K6, K7, K8, K9, K0, MINUS, EQUAL, BACKSPACE, INSERT, HOME, PAGEUP,
           TAB, Q, W, E, R, T, Y, U, I, O, P, LEFTBRACE, RIGHTBRACE, BACKSLASH, DELETE, END, PAGEDOWN,
           CAPSLOCK, A, S, D, F, G, H, J, K, L, SEMICOLON, APOSTROPHE, ENTER,
           LEFTSHIFT, Z, X, C, V, B, N, M, COMMA, DOT, SLASH, RIGHTSHIFT, UP,
           LEFTCTRL, LEFTMETA, LEFTALT, SPACE, RIGHTALT, COMPOSE, RIGHTCTRL, LEFT, DOWN, RIGHT,
       ],
       [],
       [
           KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO,
           KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO,
           KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, UP, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO,
           KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, LEFT, DOWN, RIGHT, KC_NO, KC_NO, KC_NO,
           KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO,
           KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO, KC_NO,
       ]
   )
   ````
 * Using custom configuration script. Python file is a python file. You can write anything you want here (if it has no errors in it, of course).

Preferred location for KBMAP configuration files is `~/.config/kbmap/`.
