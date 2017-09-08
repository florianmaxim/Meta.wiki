A Matter object always contains at least a **graphics** and a **physics** object.

```javascript
new Matter({

    graphics: new Graphics({

        geometry: new Cube()

    }, true),

    physics: new Physics()

}, true)
```