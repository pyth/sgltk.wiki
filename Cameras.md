## Types of camera
*sgltk* provides three types of camera. The main difference is the type of projection matrix used.
* O_Camera is an orthographic projection camera
* P_Camera is a perspective projection camera
* IP_Camera is an infinite perspective projection camera

## Creating a camera
Creating a new camera in *sgltk* is as easy as creating an object of either the O_Camera, the P_Camera or the IP_Camera class.
```
sgltk::Window window("Title", 1024, 768, 100, 100);
sgltk::P_Camera camera(glm::vec3(5, 10, 5),   //camera position
                       -glm::vec3(5, 10, 5),  //camera view direction
                       glm::vec3(0, 1, 0),    //the up vector
                       glm::radians(90),      //the vertical field of view in radians
                       window.width,          //the width of the screen, here 1024
                       window.height,         //the height of the screen, here 768
                       0.1f,                  //the distance to the near plane
                       800.0f);               //the distance to the far plane
```
Every camera provides a view and a projection matrix.

## Changing camera parameters
If you change either the position, direction or up vector of the camera, you will have to update the view matrix by calling the *update_view_matrix* function.
```
camera.position = glm::vec3(10, 10, 10);
camera.update_view_matrix();
```

If you change the field of view, display width or height or the distance to the near or the far planes, you will have to update the projection matrix by calling the *update_projection_matrix* function.
```
camera.near_plane = 10.0f;
camera.update_projection_matrix();
```