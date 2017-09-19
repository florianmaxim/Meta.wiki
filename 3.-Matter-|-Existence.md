Existence can be assigned to [Matter](../wiki/3.-Matter).

Existence **starts** end **ends**.

## Constructor

The constructor swallows an arguments objects using this pattern:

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

    start: new Date().plus('s', 10),  //Start in 10 seconds
    end: new Date().plus('s', 20) //End in 20 Seconds

  }, true)

})
```
## Properties

## Methods