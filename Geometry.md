# Circle
### UpdatePosition
This method can be called on every update. The method intergrates the Verlet function
### Accelerate
You need this method for you to be able to move your circle
### SetPositionVec2f
Use this method when you need to move your circle to some position.

This is because the circle class' parent, from sfml, does not have a field called position but a method called setPosition()