> In the classical physics observed in everyday life, matter is any substance that has mass and takes up space by having volume. - [Matter(Wikipedia)](https://en.wikipedia.org/wiki/Matter)

Meta objects must be assigned to [Space](../wiki/2.-Space).

* [Existence](../wiki/3.-Matter---Existence) can be assigned to [Matter](../wikiw/3.-Matter).
* [Life](../wiki/3.-Matter---Life) can be assigned to [Matter](../wikiw/3.-Matter).
* [Events](../wiki/3.-Matter---Events) can be assigned to [Matter](../wikiw/3.-Matter).
* [Graphics](../wiki/3.-Matter---Graphics) can be assigned to [Matter](../wikiw/3.-Matter).

```javascript
new Meta({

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

[![Alt text](http://i.imgur.com/1AUpZUR.png)](https://www.youtube.com/watch?v=fFsjfx0eXbU)



