Existence **starts** end **ends**.

Existence objects can be assigned to Matter objects:

```javascript
new Matter({

  graphics: new Graphics({

    geometry: new Cube({

      w:5,
      h:5,
      l:5

    }, true)

  }, true),

  existence: new Existence({
    
    end: new Date(1505251500000)
    
  }, true)

})
```