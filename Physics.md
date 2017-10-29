One of the core principles of a Meta object is that it can have various and multiple physical bodies as well as graphical shapes and different times.

The Physics of a meta object consists of two instances.

A *body* instance that defines the meta object's physical properties (size, rotation, friction, etc.) and a *World* instance that contains the body object (as well as other physical bodies that affect each other).

*On default* a physical body that matches the meta objects graphical shape will be assigned to the meta object which then will be assigned to a physical world with earth' conditions.

So on default:

```javascript
new Cube();
```
is equivalent to:

```javascript
new Cube({
    physics: new Physics({
        gravity:{
        x: 0,
        y: -9.81,
        z:0
    }, false)
})
```

Passing a null argument as a physics property will avoid to assign any physical body at all:

```javascript
new Cube({physics: null})
```

### World

A meta object's physical world can be defined directly or by it's index.

*Directly:*

```javascript
let a = new World({
  gravity: {
    x:0,
    y:-5,
    z:0
  }
});

let b = new World({
  gravity: {
    x:0,
    y:5,
    z:0
  }
});

new Cube({physics: new Physics({
  world: a
  })
});

new Cube({physics: new Physics({
  world: b
  })
});
```

*Index:*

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