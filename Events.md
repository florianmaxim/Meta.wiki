In Meta events are defined as *spatial actions*, an action that can be performed in three dimensional space.

The following events can be applied on [Matter](../wiki/3.-Matter) and [Space](../wiki/2.-Space):

**point**
**touch**
**release**

Unlimited Events can be applied to by providing it to the **.on** method:

```javascript
.on([EVENT], (_this) => {   
    // Do fancy stuff in space like
    _this.color('gold')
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