# State
To create my game, I will need to store the state of the world. In order to store my state in a way that follows programming conventions, I am going to use an object-oriented style and create classes for my planets and spaceship.
* score: int
* livesLeft: int
* planets: List<Planet>
* spaceship: Spaceship

I will create a class for a planet, and another on for spaceship. I will use a List from the namespace System.Collections.Generic to store a list of planets. This will enable me to have multiple planets at the same time. Using a list is better than using an array because I can have a variable number of planets.

# Events
Because I am going to use Windows Forms to develop my game, I will be using events to detect user input and to know when to update redraw my objects. All of the events that I will be using are triggered by the Windows Forms API.
I will create a timer to update and draw my objects. It will have a 16ms delay, which should give me 60 fps. If the limited speed of the software rendering cannot handle 60 fps, then I will increase the interval to 33ms (30fps).
constructor - Create objects
* Load - Show dialogue boxes to get the username and life count
* Paint - Draw objects
* frameTimer.Tick - update objects and call Invalidate (tell the form to redraw). Also, check if dead
* MouseMove - move
* MouseDown - shoot / restart
