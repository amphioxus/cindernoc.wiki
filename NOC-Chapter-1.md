[^^^ Overview ](Home) | [Chapter 2 >>>](NOC Chapter 2)

# Vectors

## Example 1-1: Bouncing Ball, no vectors


![Example 1: bounding ball](images/1/fig-1-1.png "Example 1: Bouncing ball without vectors")



### How to set the frame rate of a Cinder "sketch".

This can be done using the ci::app::setFrameRate() function.  

```
#!c++

void NOC_1_1_bouncingball_novectorsApp::setup()
{
    setFrameRate(60.);
}

```


### How to set the window size of a program


function prototype: 

```
#!c++
void prepareSettings( Settings *settings );

```

function declaration: 
```
#!c++

void NOC_1_1_bouncingball_novectorsApp::prepareSettings(Settings *settings) {
    settings->setWindowSize( WINDOW_WIDTH, WINDOW_HEIGHT );
}

```


## Example 1-2: Bouncing Ball, with Cinder Vector!

This is essentially the same as example one, but uses ci::Vec2f type for storing location and velocity of ball.

```
#!c++

// set location and velocity:
location = ci::Vec2f (100, 100);
velocity = ci::Vec2f (2.5, 2.0);


```


## Example 1-3: Vector subtraction

I did this example the way the book does although it would have been much easier to forgo the vector subtraction step. Drawing the line simply as

line(width/2,height/2,mouse.x,mouse.y);

would have sufficed to get the same result. No gl::translate step necessary...


## Example 1-4: Vector multiplication

Similar to 1-4, but center -> mouse vector multiplied by 0.5.


## Example 1-5: Vector magnitude

![Example 5: vector magnitude](images/1/fig-1-5.png "Example 5: Vector magnitude")

Illustrated drawing rectangles on screen:

uses ci::Rectf to create rectangle object that gets drawn on screen with ci::gl::drawSolidRect( Rectf rect ).


From the draw() function (m is the magnitude of the vector from center to mouse position):
```
#!c++

Rectf rect (0., 0., m, 10.);

gl::clear( Color( 0, 0, 0 ) );
    
gl::color( 1.0f, 0.5f, 0.25f );
gl::lineWidth(3.0);
// Draw the line from center to mouse:
gl::drawLine(center, mouse);
// Draw the rectangle representing vector length
gl::drawSolidRect(rect);


```



## Example 1-6: Demonstration of normalizing a vector

No notes. Basic vector manipulation


## Example 1-7: Motion 101

Creates a "Mover" class to describe a thing that moves around the screen. The default constructor for the class places the mover randomly on the window viewport and gives it a randomized velocity. Movement is achieved by adding the velocity vector to the location for each draw step.

Constructor for randomized placement:

```
#!c++

Mover::Mover() {
    ci::Rand::randomize();
    location.x = ci::Rand::randFloat( 800. );
    location.y = ci::Rand::randFloat( 200.);
    velocity.x = ci::Rand::randFloat(-2., 2.);
    velocity.y = ci::Rand::randFloat(-2., 2.);    
}
```


Simple update() function:

```
#!c++

void Mover::update() {
    location += velocity;
}

```

## Example 1-8: Motion 101 with acceleration

Acceleration added to mover:

```
#!c++

Mover::Mover() {
    ci::Rand::randomize();
    location.x = ci::Rand::randFloat( 800. );
    location.y = ci::Rand::randFloat( 200.);
    velocity.x = 0.;
    velocity.y = 0.;
    
    acceleration.x = -0.001;
    acceleration.y = 0.01;
    
    topspeed = 10;
}

void Mover::update() {
    velocity += acceleration;
    velocity.limit(topspeed);
    location += velocity;
}

```

## Example 1-9: Motion 101 (random acceleration)

Adds random acceleration vector to mover for each step

```
#!c++

void Mover::update() {
    acceleration = ci::Rand::randVec2f(); // random vector along unit circle
    velocity += acceleration;
    velocity.limit(topspeed);
    location += velocity;
}

```


## Example 1-10: Motion 101 (acceleration towards the mouse)

Demonstration of the basics of motion with vector.
A "Mover" object stores location, velocity, and acceleration as vectors
The motion is controlled by affecting the acceleration (in this case towards the mouse)

```
#!c++

void Mover::update(ci::Vec2f mousepos) {
    
    // Compute a vector that points from location to mouse
    acceleration = mousepos - location;
    // Set magnitude of acceleration
    acceleration.normalize();    
    acceleration *= 0.2;
    
    velocity += acceleration;
    velocity.limit(topspeed);
    
    location += velocity;
}

```

## Example 1-11: Array of movers

![Example 11: mover array](images/1/fig-1-11.png "Example 11: Lots of movers")

This example adds many movers to the screen. They are collected in a std::vector<Mover *> container that allows us to dynamically add / delete movers. (Press "a" to add one, "d" to delete one, and "c" to delete all movers on the screen.)

Prototype of vector:
```
#!c++

std::vector<Mover * > movers; // C++ vector to store Mover objects
```

To create new ones, use the "new" keyword to allocate memory for new mover. E.g. for the creation of 20 movers during the setup() function of the program:

```
#!c++

void NOC_1_11_motion101_acceleration_arrayApp::setup()
{
    // create 20 Mover objects
    for (int i = 0; i < 20; i++ ) {
        movers.push_back( new Mover() );
    }
}

```

For iterating through the movers, a nice new C++11 loop can be used:

```
#!c++

// iterate through all the Movers in the list:
for (auto mover : movers) {
    mover->update( mouse );
    mover->display();
}

```


[^^^ Overview ](Home) | [Chapter 2 >>>](NOC Chapter 2)


