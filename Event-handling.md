## Handling events
Handling events is done from within the *handle_** functions. All the appropriate *handle_** functions will be called by the *poll_events* function whenever you call it manually or oncce per frame by the *run* function. All necessary event informations are provided through function parameters or member variables of the *Window* class.

The *key* parameter of the *handle_keyboard* and *handle_key_press* functions is [the key name SDL2 uses](https://wiki.libsdl.org/SDL_Keycode).