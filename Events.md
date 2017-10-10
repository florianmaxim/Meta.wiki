In Meta events are defined as *spatial actions*, an action that can be performed in three dimensional space.

Unlimited Events can be applied on [Matter](../wiki/3.-Matter) and [Space](../wiki/2.-Space) using the the **.on** method:

```javascript
on('[Event]', [Handler](Data))
```
[Event] can be a string of: **'point'** **'touch'** **'release'**

[Handler] is a function that receives an object with the event's data.

## Example:

```javascript
.on('point', (there) => {   
    // Do fancy stuff in space like leaving a cube.
    new Cube().set(there);
})
```
## Event definitions

### Trigger

|         | Mobile     | Desktop   | Head Mounted Display |
|---------|------------|-----------|----------------------|
| point   | Touchmove  | Mousemove | Controller available |
| touch   | Touchstart | Mousedown | Trigger pulled       |
| release | Touchend   | mouseup   | Trigger released     |

### Data 

|         | Mobile           | Desktop    | Head Mounted Display |
|---------|------------------|------------|----------------------|
| point   | {position, hand} | {position} | {position, hand}     |
| touch   | {position, hand} | {position} | {position, hand}     |
| release | {position, hand} | {position} | {position, hand}     |