The following code is an example implementation of the InputHandler class. This implementation allows camera movement with WASD

```
/**
 * Basic InputHandler class that allows the camera to be moved with WASD
 * @author joey101937 <g.uydude@yahoo.com>
 */
public class InputForWASD extends InputHandler{
 
    @Override
    public void keyPressed(KeyEvent e) {
        Camera cam = getHostGame().getCamera();
        switch (e.getKeyChar()) {
            case 'w':
                cam.yVel=1;
                break;
            case 'a':
                cam.xVel=1;
                break;
            case 's':
                cam.yVel=-1;
                break;
            case 'd':
                cam.xVel=-1;
                break;
            default:
                return;
        }
    }
    @Override
    public void keyReleased(KeyEvent e){
         Camera cam = getHostGame().getCamera();
        switch (e.getKeyChar()) {
            case 'w':
                if(cam.yVel>0){
                cam.yVel=0;
                }
                break;
            case 'a':
                if(cam.xVel>0){
                    cam.xVel=0;
                }
                break;
            case 's':
                if(cam.yVel<0){
                cam.yVel=0;
                }
                break;
            case 'd':
                 if(cam.xVel<0){
                    cam.xVel=0;
                }
                break;
            default:
                return;
        }
    }
}
```