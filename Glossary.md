# Glossary

### Action
_Kbmap_ special key with some specific behavior.
For supported actions see [Features](https://github.com/ivanjermakov/kbmap/wiki/Features).

### Activator
_Action_, responsible for layer activation.

### CLI
Command line interface.

### Click
Python library used to create _CLI_.

### Code
_Evdev_ key's identification value.
See [`access evdev constants`](https://python-evdev.readthedocs.io/en/latest/tutorial.html#accessing-evdev-constants).

### Configuration
Python file used to define _mapper_ behavior.

### Evdev
Linux kernel interface for input device interaction.

### Kbmap
Linux keyboard mapping utility

### Key
Either _code_ or _action_, as a result of _key lookup_.

### Key lookup
Process of determining _key_ by _position_ and current _layers_ state.

### Keymap
An array of _keys_.

### Layer
_Keymap_, available for _key lookup_ by activating Layer _actions_.

### Mapper
_Kbmap_ module responsible for key mapping.

### Physical layout
Array of _codes_ defining physical keys _position_ on _mapped_ device.

### Position
Index of _key_ in _keymap_ array.

### QMK
Customizable mechanical keyboard firmware.
Fork of _TMK_.

### TMK
Customizable mechanical keyboard firmware.

### UInput
Userspace input.
Virtual device created by _evdev_.
[Docs](https://python-evdev.readthedocs.io/en/latest/apidoc.html#module-evdev.uinput).
