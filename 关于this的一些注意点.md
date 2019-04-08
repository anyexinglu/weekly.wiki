1、bind之后再bind/call/apply，无效！
```js
function returnThis(){return this};
var boss1 = {name: 'boss1'}; 
var boss1returnThis = returnThis.bind(boss1);
var boss2 = {name: 'boss2'}; 
console.log(boss1returnThis.bind(boss2)())
console.log(boss1returnThis.apply(boss2));
console.log(boss1returnThis.call(boss2));
```

output：
```
{name: "boss1"}
{name: "boss1"}
{name: "boss1"}
```
![image](https://user-images.githubusercontent.com/8243326/55699450-85ecd700-59fd-11e9-9e56-acd056873923.png)

2、对箭头函数进行bind/call/apply，无效！
```js
function returnThis(){return this};
var boss1 = {name: 'boss1'}; 
var boss1returnThis = returnThis.bind(boss1);
var boss2 = {name: 'boss2'}; 
boss1returnThis.bind(boss2)()
```

output：
```
Window
Window
Window
```
![image](https://user-images.githubusercontent.com/8243326/55699441-7a99ab80-59fd-11e9-9633-21b4d678aeb8.png)

