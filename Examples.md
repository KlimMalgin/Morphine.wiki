# Examples

#### Create Morphine:  

```js
// Path only:
var m = new Morphine('App.Collections.Users.$');
// result:
{
    "App":{
        "Collections":{
            "Users":[]
        }
    }
}

// Path:object
var m = new Morphine('App.SessionData', {
    userName: 'Max',
    age: 22,
    phone: '+1(234)567890'
});
// result:
{
    "App":{
        "SessionData":{
            "userName":"Max",
            "age":22,
            "phone":"+1(234)567890"
        }
    }
}

// Only object
var m = new Morphine({
    userName: 'Max',
    age: 22,
    phone: '+1(234)567890'
});
// result:
{
    "userName":"Max",
    "age":22,
    "phone":"+1(234)567890"
}

// Empty
var m = new Morphine();
// result:
{}
```
