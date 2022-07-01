**Global Constants For Main**
* float unit ~ 10
* groundLineY = height * 3/4
* center = (width/2, groundLineY)

**Global Constants for draw_all**
* int sphereRadius = 15*round(unit) ~ 150 pixels
* float spherePrevX = 0
* float spherePrevY = 0
* int yOffset is how many units to vertically move the center of the circle to allow for the 240 degree arc of the circle to lay flat on the groundLineY.
* float[] extendingSphereLinesRadius = new float[241];
> * Stores the initial radius of each extending line
> * Contains an angle, represented by the place of the element from [0,241], with a random float from sphereRadius to sphereRadius*7 ~ 1050

**Constants within drawStatic**
* degreeOffset is how many degrees you offset the origin of each angle around the circle.
* float x is the x position of the extendingSphereLinesRadius[angle] (where angle is [0,240] % 4) from the center of the circle
* float y is the y position of the extendingSphereLinesRadius[angle] (where angle is [0,240] % 4) from the center of the circle
> * y has a vertical -yOffset for some reason
> * Both angles are offset by 150 degrees to make the starting position of the extending lines be at the lower left. Since we are extending lines at a 240 degree arc of the circle, by displacing the ordinary origin, which is on the mid right of a normal circle in radians by 150 degrees, you make the new origin at the lower left.

**Constants in drawAll**
* spherePrevX ?
* spherePrevY ?
* float x = 0 ?
* float y = 0 ?
* int surrCount = 1 ?
* boolean direction = false ?
* A while loop when -width/2 < x < width * 1.5 = -canvasWidth/2 < x < 1.5 * canvasWidth
> * Why is there a total of width*2 iterations in the while loop
> * constants within this:
> > * float surroundingRadius
> > * float surrRadMin = sphereRadius + 0.5 sphereRadius * surrCount ~ 150 + 75 * surrCount
> > * float surrRadMax = surrRadMin + surrRadMin * 1/8
> > * float surrYOffset ?
> > * float addon = frameCount * 1.5
> > > * This is influenced by direction


<strong>Things to keep in mind</strong>
* Should use dataPath(audioFileName+".txt")); since it gets the dataPath of any given folder the file is running in.
> * Run a checker function to make sure that the file exists
* 