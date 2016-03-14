## Basics
```javascript
//The main class is WAYS so every tool you want to use MUST be prefixed with:
WAYS.toolName()

//A 'objForDemo' var will be used for every example
var objForDemo = {1:"Hello",2:"World"};
```

***
***
***


### Loop
```javascript
WAYS.loop(obj,callback(key,value));

// example
WAYS.loop({1:"Hello",2:"World"},function(key,value){
    console.log("Key is "+key+" and value "+value);
}
```

***

## localStorage - Persistent Data
These tools will save PERMANENTLY the data you're passing into the browser memory.
It acts like a database but it's limited in MB.
It use the "localStorage" introduced with HTML5.
You can save/load/clear any kind of data there, from object to array and any "simple" data like booleans, strings, numbers...
### save
Save any kind of data (object, array, numbers, boolean... really any data).
Saving data on the same key will overwrite the existing one.
```javascript
WAYS.save(key,anyDataType);

// example
WAYS.save("My Cool Data",objForDemo);
```
### load
Return the data you've stored into the key you're going to pass.
The data type will be the same as the original one!
If the data with the key you're passing is not set, undefined is returned.
```javascript
WAYS.load(key);

// example
WAYS.load("My Cool Data");
```
### clear / remove
Clear (remove) the data saved with that key.
'undefined' will be returned if you load the data with that key
```javascript
WAYS.clear(key);
WAYS.remove(key); //is the same of clear, just an alias

// example
WAYS.clear("My Cool Data");
```