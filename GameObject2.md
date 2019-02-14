# GameObject2 class
GameObject2's are the core of all functional objects within a scene. GameObject2's may somtimes be refered to as GameObjects; they are the same thing. Dont ask about what happened to GameObject1.

### General Fields

**hostGame** This is the game that this object is a part of. Whenever it is addded to a world, that world is set as the host game. Watch out if your using this object across multiple scenes, make sure hostGame is set properly. hostGame generally auto-sets itself but if your looking to fix a bug, there is a possibilty this is the cause.

**name** This is used to help debugging; effectively a tag on the object. Displays on object when in debug view

**renderNumber** Used to help debugging; tracks how many times this object has ticked

**location** This is a DCoordinate that tracks the object's absolute position. This is then rounded to a Coordinate to render to pixel based screen. Modifying this value will change the location of the object

**innateRotation** This is how much the object is to be considered rotated by default. 90 makes the right side of the object considered to be the top for example.

**baseSpeed** This is the object's speed when uneffected by modifiers and this is used in speedRatio and rotationBased movement when moving with velocity.

**isAnimated** Weather or not the object is currently using an animated squence or static sprite.

**graphic** Current visual representation of this object. Can be either a sprite or sequence object. May be animated.

**animations** Map of animation sequneces to animation names for ease of access.

**rotation** current clockwise degree of rotation

**isSolid** and **preventOverlap** see ***collision***

**isInvisible** weather or not the object should be rendered to the screen.

**scale** percentage size of the object with 1.0 being 100% or default size.

**isAlive** is the object considered alive? Objects must be alive to function and dead objects will be removed from game handlers.

**movementType** see movement types section

**plane** which 'layer' this object is on, used for collision. Objects will only collide with other objects when they are on the same plane. default plane is 0.

**hitbox** this object's hitbox. See ***Hitboxes***

**attachedStickers** A list of all stickers attached to this gameobject2. See stickers section for more details.

**ID** A numeric identifier for this object.

**pathingModifiers** This is a map that assigns different speed modifiers to different terrain types. See pathing layer for more details.

**subObjects** List of all subobjets of this object.

**zLayer** Is the Z-axis value, and determines which objects will be rendered on top of or below others.

**plane** Objects may only collide with other objects if they are on the same plane



### Important Methods
**tick()** 
Tick runs every game 'tick', a number of times per second equal to the TPS (ticks per second), settable in the options menu. Tick is used to update logical computations. When overriding tick, you should generally first call super.tick, which maintains the variable that counts ticks as well as the updateLocation method.

**render(Graphics2D g)**
Render is run *every frame* and should be used to draw things to the scene. Generally you do not need to override this method unless you know what you are doing. Avoid adding complex logic checks to this as it runs very often and is not set to run in consistant intervals.

**updateLocation()**
Update location adjusts the object's location based on its velocity. This method controls collision, hitboxes, and constrains the object to stay within bounds of the gameworld. 

**updateHitbox()**
This method creates and maintains the default hitbox on an object. If you want to change the hitbox or use no hitbox at all, overide this method. Creates a box hitbox by default but will also work with circular ones if you set the hitbox to a circle. This method ensures the hitbox is always sized to match the current visual representation of the object on screen. If using image sprites or sequences, This will be a box matching the dimensions of the on-screen image. If you have a circle hitbox, it will be a circle with a diameter equal to the *width* of the current sprite.

**destroy()**
Destroys the object and removes it from play. isAlive will be *false* after this.

### Visual Representation
A GameObejct2 is rendered to the screen at its *pixelLocation*, this is the Coordinate approximation of its *location*, which is stored using a separate DCoordinate for greater location accuracy. *pixelLocation* represents where in the world the object will be rendered, measured in pixels.

The visual of a GameObject2 may be changed at any time, and my be swapped from animated to non-animated at any time.
You can scale the GameObject2 to be larger or smaller, and rotate it in any direction. Note doing these operations may change the hitbox and therefor collision

**Applying Non-Animated Sprite** 
If you dont want your object to be animated, you will use a **Sprite** object,and apply it to the object using the **setAnimationFalse(Sprite)** method where the sprite you give is a new Sprite with your desired bufferedImage.

**Applying Animated Visuals**
If you want your object to have an animated visual, you will need to load in the frames of the animation via the SpriteManager or similar clas, and store that, in order, in a bufferedImage array. Now create a **Sequence** object with that array,**new Sequence(BufferedImage[])**. Now you can call **setAnimationTrue(Sequence)** on the object and your object will use the given animation sequence.

**setSequence(Sequence)** Can also be used if the object is already animated to switch out a different sequence.


### Transformations
**Scaling**
Change the *scale* field in the object and it will scale the object to the given amount. Sprite and Sequence objects will scale to match the objects scale on render.

**Rotating**
Rotation is more complicated than setting a single variable. To rotate the object by a set number of degrees, call **Rotate(double)** method. This method rotates from where the object is currently rotated. To set the rotation directly, call **rotateTo(double)** method. To rotate in such a way to face a specifiec point or object, call the **lookAt(Coordinate)** or **lookAT(GameObject2)** methods.

### Moving GameObejcts 
Moving gameobjects involves changing their *location*. Directly changing the location field will result in the object 'teleporting' around the world,and would cause problems with collision. Instead, you should modify the object's *velocity*. Velociy moves the object every tick based on the direction and the extremity of the velocity. Velocity based movement is fluid and works with collision. Velocity is stored in a DCoordinate, x = X velocity, y = Y velocity. positive X velocity moves the object to the right while positive Y velocity moves the object downward. Inversing the sign to negative would produce opposite results.

**MOVEMENT TYPES**
GameObject2s support 3 types of movement, these are as follows:

**Raw Velocity** Raw velocity is just what it sounds like. Every tick the objects location is directly modified by whatever the velocity is. ie an object with velocity of (100,0) would move 100 units to the right every tick.

**Speed Ratio** Speed ratio is a type of movement that streamlines an object's speed so that it always travels a distance equal to its given *speed* field every tick based on velocity (0 velocity will not move). This is usful if the Object is traveling in a direction that is not perpendicular to the X or Y axis, especially projectiles, and is the default type for most objects. Change how fast the object moves not by velocity but with *speed*. an object with speed of 5 and velocity of (100,0) would travel 5 untis to the right.

**Rotation Based** This is speed ratio except velocity is relative to the gameobject2's orientation, not global. positive y velocity that would usually correlate with going upwards to the top of the screen would instead push the object forward in whatever direction the object is facing. Example is a gameobject with speed of 1, velocity of (0,100), turned 90 degrees to the right. The object will move 1 unit to the right (direction its facing) every tick.

### Collision
GameObjects can be in 3 states for collision; solid, non-solid, overlap allowed. 

**isSolid** is a field in gameobject2 that determines weather or not the object will collide with other objects when it touches them. If not solid, neither object's **onCollide** method will trigger and the objects will move through eachother. If set to true, the object *will* trigger the onCollision method when touching another gameobject.

**preventOverlap** is a sparate flag that determines how objects interact with collision. When turned on (default setting), the object will not be permitted to move onto another object's hitbox via velocity. If it tries, it will trigger the onCollide method but will NOT move through the other object. If the velocity is then set to 0, the onCollision method will stop triggering and the object in question will rest immediately next to the other object. Disabling this field will allow the object to pass through other solid objects as if it was not solid, however the onCollide methods for both objects will still triger as usual.

**Note:** Solid objects that do not allow overlap will still be able to move freely through another solid object if for some reason they are already overlapping that object; this is to prevent objects from getting stuck inside eachother in the event something unforseen sets them close enough together that they overlap.

**onCollide(GameObject2)** is a method that triggers every tick that two objects are touching. This method triggers for both objects. Override this method to perform collision-based logic.

**SubObject Collision** Subobjects have their own hitboxes and therefore their own collisions, to check manually if two objects intersect, make sure you check all of their subobjects, stored in the *subobjects* arraylist field. Subobjects may transfer their onCollision to their host object using host.onCollision(<the other object>)
 