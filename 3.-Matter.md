[![Alt text](http://i.imgur.com/1AUpZUR.png)](https://www.youtube.com/watch?v=fFsjfx0eXbU)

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

Since Meta has a concept of _recursive instantiation_ this es equivalent to:
(It return exactly the same Matter object as the one above)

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
(also returns exactly the same Matter object as on top)

```javascript

new Cube({
            
    width: 5,
    height: 5,
    length: 5

})

```

