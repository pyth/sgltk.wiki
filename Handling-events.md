## Handling events
Handling events is done from within the *handle_** functions. All the appropriate *handle_** functions will be called by the *poll_events* function whenever you call it manually or oncce per frame by the *run* function. All necessary event informations are provided through function parameters or member variables of the *Window* class.
```
class MyWindow : public sgltk::Window {
    void handle_key_press(const std::string& key, bool pressed) {
        std::cout << key;
        if(pressed) {
            std::cout << " pressed";
        } else {
            std::cout << " released";
        }
        std::cout << std::endl;
    }

    void handle_resize() {
        std::cout << "The new window size is " << width << "x" << height << std::endl;
    }

    public:
        MyWindow(const std::string& title, int res_x, int res_y, int offset_x, int offset_y) 
            : sgltk::Window(title, res_x, res_y, offset_x, offset_y) {}
        ~MyWindow();
};
```

The *key* parameter of the *handle_keyboard* and *handle_key_press* functions is [the key name SDL2 uses](https://wiki.libsdl.org/SDL_Keycode).