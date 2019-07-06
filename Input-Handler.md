# Handling User Input
To handle user input, you must write a class to do so, this class should extend **InputHandler** and can be applied to your game with *game.setInputHandler(InputHandler)*. Input handler implements Key, Mouse, MouseMovement, and MouseWheel listeners.

EXAMPLE
```
public class ExampleInputHandler extends InputHandler{
  @Override
  public void keyPressed(KeyEvent e){
    System.out.println("You pressed the " + e.getKeyChar() + " key");
  }
}

public static void Main(String[] args){
  Game g = new Game(<BackgroundImage>)    //background image means load whatever you want as bg for this game
  g.setInputHandler(new ExampleInputHandler());
  Window.initialize(g);
}
```

### InputHandler Methods
* keyTyped(KeyEvent e)
* keyPressed(KeyEvent e)
* keyReleased(KeyEvent e)
* mouseClicked(MouseEvent e)
* mousePressed(MouseEvent e)
* mouseReleased(MouseEvent e)
* mouseEntered(MouseEvent e)
* mouseExited(MouseEvent e)
* mouseDragged(MouseEvent e)
* mouseMoved(MouseEvent e)
* mouseWheelMoved(MouseWheelEvent e)

To aid in creating input methods, InputHandlers also know the method **locationOfMouseEvent(MouseEvent e)**, which returns the in-game pixel location of a mouse event rather than the X/Y coordinate on screen.