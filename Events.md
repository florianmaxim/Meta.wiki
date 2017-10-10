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

|         | Mobile           | Desktop                                                             | Head Mounted Display                                                           |
|---------|------------------|---------------------------------------------------------------------|--------------------------------------------------------------------------------|
| point   | {position, hand} | Start when a cursor enter the screen  and ends when it leaves.      | Starts when at least one controller is available and never ends.               |
| touch   | {position, hand} | Starts when the mouse is pressed down and ends when it's released.  | Starts when a controller's main trigger is pulled and ends when it's released. |
| release | {position, hand} | Started when the pressed mouse is released ends directly.           | Starts when a pulled controller trigger is released and ends directly after.   |
### Data 

|         | Mobile           | Desktop    | Head Mounted Display |
|---------|------------------|------------|----------------------|
| point   | {position, hand} | {position} | {position, hand}     |
| touch   | {position, hand} | {position} | {position, hand}     |
| release | {position, hand} | {position} | {position, hand}     |