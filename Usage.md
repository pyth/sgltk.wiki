## Initialization

Before use *sgltk* you need to initialize it. This is done by calling the *init* function of the *App* class in the *sgltk* namespace.
```
bool init = sgltk::App::init();
if(!init) {
    std::cerr << "Error on initializing sgltk" << std::endl;
}
```
This will initialize some libraries *sgltk* uses, read out the platform information (see *sgltk::App::sys_info*) and set some parameters that will be needed later on to create a window with OpenGL context.

While no additional steps are necessary, you may want to set some parameters manually. This must be done before opening a window.
*sgltk* determines the most recent supported OpenGL version automatically when you open a window unless you have set the OpenGL version you want to use manually.
```
sgltk::App::set_gl_version(3, 0);
```
Note that *sgltk* only supporrts OpenGL versions 3.0 to 4.5 and will default to version 3.0 if you try to manually set an invalid OpenGL version!

By default *sgltk* sets the precission of the depth buffer to 24 bit and that of the stencil buffer to 8 bit. This can be manually changed however.
```
sgltk::App::set_depth_stencil_size(32, 0);
```

## Opening a window
If all you need is an OpenGL context it is sufficient to simply create a object of the *Window* class.
```
sgltk::Window window("Title", window_width, window_height, window_x_position, window_y_position, SDL_WINDOW_HIDDEN);
```
The last parameter is one or more [SDL_WindowFlags](https://wiki.libsdl.org/SDL_WindowFlags) OR'd together and is optional.

If you want to have control over the window's behaviour, you will have to create a subclass of the *Window* class that overrides the *display* function that serves as a draw callback or one of the *handle_** functions to react to user input or other events.
```
class MyWindow : public sgltk::Window {
    void display() {
        glClearColor(0, 0, 0, 1);
	glClearDepth(1.0);
	glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    }
    void handle_key_press(const std::string& key, bool pressed) {
        std::cout << key;
        if(pressed) {
            std::cout << " pressed";
        } else {
            std::cout << " released";
        }
        std::cout << std::endl;
    }

    public:
        MyWindow(const std::string& title, int res_x, int res_y, int offset_x, int offset_y) 
            : sgltk::Window(title, res_x, res_y, offset_x, offset_y) {}
        ~MyWindow();
};
```

## Using a window
Every new window that you open is unresponsive at first. Your application will have to enter a main loop and process the window's events.
This can be done manually by calling *poll_events* from within a loop.
```
sgltk::Window window("Title", 1024, 768, 100, 100);
for(;;) {
    window.poll_events();
}
```

Alternatively you can use the main loop that is provided by the *Window* class itself by simply calling *run*.
```
sgltk::Window window("Title", 1024, 768, 100, 100);
window.run();
```
The *run* function also allows you to set a limit for the frames per second being drawn.
```
sgltk::Window window("Title", 1024, 768, 100, 100);
window.run(60); //60 fps
```

## Handling events
Handling events is done from within the *handle_** functions. All the appropriate *handle_** functions will be called by the *poll_events* function whenever you call it manually or oncce per frame by the *run* function. All necessary event informations are provided through function parameters or member variables of the *Window* class.

The *key* parameter of the *handle_keyboard* and *handle_key_press* functions is [the key name SDL2 uses](https://wiki.libsdl.org/SDL_Keycode).