# **Events** ⇒ *Keyboard*

### ⇨ About

*`Keyboard` is an easy input handler that do the hard part of combining the keys until you hit ENTER or ESCAPE. You can read the input while the user is typing and you can get the final reading in the end.*

### ⇨ Interface


| Function | About |
|---|---|
| `hook_each_key_event(const std::function<void(keyboard&, const int)>) : void` | Hook a function to get each key you type individually
| `hook_each_key_phrase_event(const std::function<void(keyboard&, const std::string&)>) : void` | Hook a function to get current string every key you type
| `hook_enter_line_phrase_event(const std::function<void(keyboard&, const std::string&)>) : void` | Hook a function to get final string if the user hits ENTER or ESCAPE
| `unhook_each_key_event() : void` | Unhooks the function for each key
| `hook_each_key_phrase_event() : void` | Unhooks the function to combined string on every key
| `hook_enter_line_phrase_event() : void` | Unhooks the function to final string