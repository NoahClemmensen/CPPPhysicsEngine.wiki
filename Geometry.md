# Circle
**This class intergrates the Verlet function and will respond to constraints**
## How to implement
### In your Load()
```cpp
virtual void Load() {
  float radius = 50.0f;
  sf::Vector2f position = { 20.0f, 30.0f };
  int points = 50;
  
  geo::Circle* circle = new geo::Circle(radius, position, sf::Color::White, points);
  
  Container.Add(circle);
}
```
### In your Update()
```cpp
virtual void Update() {
  for (int i = 0; i < Container.Circles.size(); i++) { // Loop through the containers circles and run the Accelerate() and UpdatePositions(DeltaTime) methods
    Container.Circles[i]->Accelerate(gravity);
    Container.Circles[i]->UpdatePosition(DeltaTime);
  }
}
```

### UpdatePosition
This method can be called on every update. The method intergrates the Verlet function
### Accelerate
You need this method for you to be able to move your circle
### SetPositionVec2f
Use this method when you need to move your circle to some position.

This is because the circle class' parent, from sfml, does not have a field called position but a method called setPosition()