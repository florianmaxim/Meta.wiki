Meta's architecture is defined by it's clear hierarchy and the possibility of
recursive constructing. Whenever you instantiate an object it goes all the way
through the necessary parent elements and creates them if do not exist yet.
Passing a true flag as a last parameter prevent Meta from doing so and returns
an instance of the object itself. 

To create a simple Cube, all you need in Meta is this:

```javascript
new Cube()
```

What it actually returns is this:

```javascript
new Space({

 mattter: new Matter({

   graphics: new Graphics({

      geometry: new Cube({}, true),

      physics: new Physics({}, true),

      existence: new Existence({}, true)

   }, true)

 }, true) 
 
})
```



