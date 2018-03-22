# Method-Chain Semantics
Semantics for queries over HTTP in form of a chain of method calls.
Features:
* Uses only one (user-defined) http query parameter
* Sequence of the call translated (almost) directly into Linq expressions
* Easily extensible

## Semantics
Semantics consists of two types of calls, property getters and constants.

### Calls
There are two types of calls: those that are executed against an object and those that are executed against an array element.

`:` - array method has a colon in the beginning of the method name

`-` - object method has a dash(minus) symbol in the beginning of the method name

#### Example
You have defined your data as 
```c#
var data = new List<string> {"abc", "def", "ghi"}
```
Then query ``http://.../api/data/:addtext(`123`)`` translates into 
```c# 
var result = data.Foreach(s=>s + "123")
```


And query ``http://.../api/data/-addtext(`123`)`` translates into 
```c# 
var result = data + "123"
```

