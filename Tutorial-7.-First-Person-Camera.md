**Dagon version: >=0.11**

To make, for example, a first person shooter, you can use built-in `FirstPersonViewComponent` on the camera:
```d
auto camera = addCamera();
camera.position = Vector3f(5.0f, 2.0f, 0.0f);
fpview = New!FirstPersonViewComponent(eventManager, camera);
```
Now the user can rotate the camera with mouse, but can't move. Let's add some keyboard input: 

```d
void cameraControl(double dt)
{
    Vector3f forward = camera.transformation.forward;
    Vector3f right = camera.transformation.right; 
    float speed = 3.0f;
    Vector3f dir = Vector3f(0, 0, 0);
    if (eventManager.keyPressed[KEY_W]) dir += -forward;
    if (eventManager.keyPressed[KEY_S]) dir += forward;
    if (eventManager.keyPressed[KEY_A]) dir += -right;
    if (eventManager.keyPressed[KEY_D]) dir += right;
    camera.position += dir.normalized * speed * dt;
}
    
override void onUpdate(Time time)
{
    cameraControl(time.delta);
}
```
`onUpdate` is called with fixed rate (60 times per second by default, so `time.delta` equals `1.0 / 60.0`).

You might also want to listen to Escape key press, so that the user can easily close the application:
```d
override void onKeyDown(int key)
{
    if (key == KEY_ESCAPE)
    {
        application.exit();
    }
}
```