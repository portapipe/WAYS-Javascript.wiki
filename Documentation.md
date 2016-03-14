## Basics
```javascript
//The main class is WAYS so every tool you want to use MUST be prefixed with:
WAYS.toolName()
```

### Loop
```javascript
WAYS.loop(obj,callback(key,value));

// example
WAYS.loop({1:"Hello",2:"World"},function(key,value){
    console.log("Key is "+key+" and value "+value);
}
```