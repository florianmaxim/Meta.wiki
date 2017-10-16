A *Graphics* instance represents the visual appearance of a *Meta* object.

Graphics can be assigned to [Matter](../wiki/3.-Matter).

Keep in mind: A meta object can also exist without a visual appearance. Even the physical representation can exist and affect other Meta objects with having a visual representation, meaning not being visible.

## Constructor:
The Constructor swallows properties using the following pattern:

```javascript
new Graphics({

    geometry: new Cube(),

    color: new Color('gold')

    /*
    To be continued...
    */

})
```

## Properties:

## Methods:

```javascript
.color('gold')
.c('g')
```