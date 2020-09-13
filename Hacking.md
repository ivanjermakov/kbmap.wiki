# Hacking
For a better understanding, see [How it works](https://github.com/ivanjermakov/kbmap/wiki/How-it-works) section.

## Evdev wrapper
KBMAP wrap evdev in two aspects:
 - physical keyboard functions (`keyboard.py`)
 - uinput event injection (`host.py`)
 
### `keyboard.py`
[`keyboard.py`](https://github.com/ivanjermakov/kbmap/blob/master/kbmap/keyboard.py) is responsible for:
 - Grabbing and ungrabbing device
 - Listening for key events
 - Getting device by name
 
### `host.py`
[`host.py`](https://github.com/ivanjermakov/kbmap/blob/master/kbmap/host.py) is responsible for:
 - Event injection through [`uinput.write()`](https://python-evdev.readthedocs.io/en/latest/apidoc.html#evdev.eventio.EventIO.write)
 - Bulk key release
 
## CLI entry
KBMAP using [Click](https://click.palletsprojects.com/en/7.x/) library to create CLI.
CLI entry is in [`kbmap.py`](https://github.com/ivanjermakov/kbmap/blob/master/kbmap/kbmap.py).

## Mapper
All key mapping is performed by [`map_device()`](https://github.com/ivanjermakov/kbmap/blob/b957789ba1a3bf5b0ff2bb58ab1dcd9d0e099259/kbmap/mapper.py#L69) function.
Function do:
 - Config load
 - Finding device by name
 - Grabbing device
 - Subscribing to device events and redirecting them to the `handle_event` function

## Configuration load
Configuration management is performed by [`config.py`](https://github.com/ivanjermakov/kbmap/blob/master/kbmap/config.py).

## Event handling
Event handling is performed by [`handle_event()`](https://github.com/ivanjermakov/kbmap/blob/b957789ba1a3bf5b0ff2bb58ab1dcd9d0e099259/kbmap/mapper.py#L95) function.

### _key_ vs _action_ vs _code_
See [Terminology](https://github.com/ivanjermakov/kbmap/wiki/Terminology).
Basically, **key lookup** produce a _key_.
It's either an _action_ or a _code_.
Action is handled with help of polymorphism (each action has `handle()` function), where code is handled with [`write_code()`](https://github.com/ivanjermakov/kbmap/blob/b957789ba1a3bf5b0ff2bb58ab1dcd9d0e099259/kbmap/mapper.py#L190) function.

### Actions
Each action has `handle` function.
It is invoked anytime that action is found during **key lookup**.

Some of the layer actions, such as `LM` action, need to perform additional behavior when some key pressed on its layer, while action is activated.
This handled by `handle_layer_key()` function and invoked in `write_code()` function.
Active layer actions are called _activators_.

### Basic algorithm
 - Map event key code to position on physical layout. Position is just an index
 - Key lookup by position (see **Key lookup**)
 - Perform action handling (in case key is an action) or code injection (in case key is a code)
 
### Action specific handling
**Kbmap toggle action** is additionally handled in `handle_event` function.
If kbmap is disabled, device code is written directly to uinput.

**Tap actions** (Mod tap and Layer tap) need [`last_press_timestamps`](https://github.com/ivanjermakov/kbmap/blob/b957789ba1a3bf5b0ff2bb58ab1dcd9d0e099259/kbmap/mapper.py#L23) in order to determine how much time passed after the key activation.

**Layer actions** need [`active_layers`](https://github.com/ivanjermakov/kbmap/blob/b957789ba1a3bf5b0ff2bb58ab1dcd9d0e099259/kbmap/mapper.py#L29) to work properly.
`active_layers` hold the state of layers.
When new layer is activated, it override `active_layers[layer_index]` with itself.

**Layer actions** need [`active_keys_pressed`](https://github.com/ivanjermakov/kbmap/blob/b957789ba1a3bf5b0ff2bb58ab1dcd9d0e099259/kbmap/mapper.py#L36) to determine which keys to release when layer is disabled.

## Key lookup
Active key is a key at `pos` on the highest active layer which is not KC_TRANSPARENT.
Layers with higher index has greater precedence.
Base layer (with index `0`) is always active.
If no key found, `LookupError` raised.

## Logging
Logging is performed by [`log.py`](https://github.com/ivanjermakov/kbmap/blob/master/kbmap/log.py).
Logger write messages to standard output through [`click.echo()`](https://click.palletsprojects.com/en/7.x/api/#click.echo).
Global variable `debug_enabled` will determine whether `debug()` messages will be written.