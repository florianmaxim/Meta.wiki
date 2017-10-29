One of the core principles of a Meta object is that it can have various and multiple physical bodies as well as graphical shapes and different times.

The Physics of a meta object consists of two instances.

A *body* instance that defines the meta object's physical properties (size, rotation, friction, etc.) and a *World* instance that contains the body object (as well as other physical bodies that affect each other).

```javascript
new Cube({
  physics: new Physics({
    gravity: {x:0,y:1,z:0} //  World 0
  })
});

new Cube({
  physics: new Physics({
    gravity: {x:0,y:-1,z:0} // World 1
  })
});

new Sphere(); //(on default)   World 1

new Sphere({
  physics: new Physics({
    world: 0   //(specified)   World 0
  })
});

new Sphere({
  physics:null
}); //no physics
```