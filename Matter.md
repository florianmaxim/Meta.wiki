A Matter object always contains at least a **Graphics** and a **Physics** object.

```javascript
new Matter({

    graphics: new Graphics({

        geometry: new Cube({
            
            width: 5,
            height: 5,
            length: 5

        }, true)

    }, true),

    physics: new Physics()

})
```

Since Meta has the concept of recursive instantiation this es equivalent to:

```javascript

new Graphics({

    geometry: new Cube({
            
        width: 5,
        height: 5,
        length: 5

    }, true)

})

```
As well as simply:

```javascript

new Cube({
            
    width: 5,
    height: 5,
    length: 5

})

```

