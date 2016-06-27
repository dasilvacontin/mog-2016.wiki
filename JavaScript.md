```js
> var foo = 'bar'
undefined

> foo
'bar'
> typeof 'bar'
'string'
> typeof foo
'string'

> 5.1
5.1
> 5.0
5
> 5
5
> 5.0 === 5
true

> {}
{}
> {foo: 'bar', top: 'kek'}
{ foo: 'bar', top: 'kek' }
> var obj = {foo: 'bar', top: 'kek'}
{ foo: 'bar', top: 'kek' }
> obj.foo
'bar'
> obj.top
'kek'
> obj['foo']
'bar'
> obj['fo'+'o']
'bar'


> var obj = {a: 2}
undefined
> obj
{ a: 2 }
> obj.a = 3
3
> obj
{ a: 3 }
> obj.a++
3
> obj
{ a: 4 }
> var obj2 = obj
undefined
> obj2
{ a: 4 }
> obj === obj2
true
> obj
{ a: 4 }
> obj2
{ a: 4 }
> obj.a++
4
> obj
{ a: 5 }
> obj2
{ a: 5 }
> obj2 = {a:5}
{ a: 5 }
> obj === obj2
false

> ==
> ===
> 5 === '5'
false
> 5 == '5'
true
> undefined == null
true
> undefined == undefined
true
> undefined === null
false
> var a = function sum () {}
undefined
> a
[Function: sum]
> function () {}
...
> function sum () {}
undefined
> sum
[Function: sum]
> function sum (a, b) {
... return a + b
... }
undefined
> sum
[Function: sum]
> sum.toString()
'function sum(a, b) {\nreturn a + b\n}'
> sum()
NaN
> undefined + undefined
NaN
> sum(1)
NaN
> sum(1,2)
3
> sum(1,2,3)
3


> function sum (a, b) {
... console.log('got two args', a, b)
... return a + b
... }
undefined
> sum(1, 2)
got two args 1 2
3
> sum(1)
got two args 1 undefined
NaN
> function sum (a, b) {
... console.log(arguments)
... return a + b
... }
undefined
> sum()
{}
NaN
> sum(1)
{ '0': 1 }
NaN
> sum(1, 345, 234, 235)
{ '0': 1, '1': 345, '2': 234, '3': 235 }
346
> typeof []
'object'
> var a = [123, 436, 345]
undefined
> a[0]
123
> a['0']
123
> a[1 + 1]
345
> a.length
3
> a[-1]
undefined
> a[6]
undefined
> a[6] = 'bar'
'bar'
> a.length
7
> a
[ 123, 436, 345, , , , 'bar' ]
```

scope.js
```js
var a = 6
var f = function () {
  if (false) {
    var a = 7
    console.log(a)
  }
  console.log(a)
}
f()
```
```js
node scope.js
undefined
```

```js
> var a = {
... name: 'Joseph',
... age: 22
... }
undefined
> function sayHi (a) {
... console.log("Hi I'm " + a.name)
... }
undefined
> sayHi(a)
Hi I'm Joseph
undefined
> function
> a.sayHi = function () {
... console.log("Hi I'm " + this.name)
... }
[Function]
> a
{ name: 'Joseph', age: 22, sayHi: [Function] }
> a.sayHi()
Hi I'm Joseph
undefined
> var b = { name: 'Lucy' }
undefined
> b
{ name: 'Lucy' }
> a.sayHi.c
a.sayHi.constructor

a.sayHi.call         a.sayHi.caller

> a.sayHi.ca
a.sayHi.call    a.sayHi.caller

> a.sayHi.call(b)
Hi I'm Lucy
undefined
> b.sayHi = a.sayHi
[Function]
> a.sayHi === b.sayHi
true
> b.sayHi()
Hi I'm Lucy
```

```
> function Polygon (width, height) {
... this.width = width
... this.height = height
... console.log("I'm alive!")
... }
undefined
> new Polygon()
I'm alive!
Polygon { width: undefined, height: undefined }
> var p = new Polygon(5,6)
I'm alive!
undefined
> p
Polygon { width: 5, height: 6 }
> typeof p
'object'
> instanceof Polygon
...
> p instanceof Polygon
true
> p.constructor
[Function: Polygon]
> p.a
undefined
> Polygon
[Function: Polygon]
> Polygon.pr
Polygon.propertyIsEnumerable

Polygon.prototype

> Polygon.prototype
Polygon {}
> Polygon.prototype.getArea = function () {
... return this.width * this.height
... }
[Function]
> p
Polygon { width: 5, height: 6 }
> p.constructor
[Function: Polygon]
> p.constructor.pro
p.constructor.propertyIsEnumerable

p.constructor.prototype

> p.constructor.prototype
Polygon { getArea: [Function] }
> p.constructor.prototype.getArea
[Function]
> p.getArea
[Function]
> p.getArea()
30
```

ES6 Classes
```js
class Polygon {
  constructor (width, height) {
    this.width = width
    this.height = height
  }

  getArea () {
    return this.width * this.height
  }
}

const p = new Polygon(5,6)
console.log(p.getArea())

class Square extends Polygon {
  constructor (edge) {
    super(edge, edge)
    // Polygon.call(this, edge, edge)
  }
}

const s = new Square(4)
console.log(s.getArea())
```

- [ ] Class Vehicle, Car, Motorbike
- [ ] getTires()
- [ ] Class Truck, loadCargo(Array), se pueda llamar multiples veces
- [ ] logCargo() (print en pantalla de todo el cargo)

```js
> const { Polygon, Square } = require('./ES6-classes.js')
undefined
> Polygon
[Function: Polygon]
> Square
[Function: Square]
```

## Destructuring and defaults in function arguments
```js
function sayHi ({name, ending = '!'}) {
  console.log("hi im " + name + ending)
}
sayHi({name: 'David'}) // => hi im David!
```

```
request('http://www.google.com', function (error, response, body) {
  if (!error && response.statusCode == 200) {
    console.log(body) // Show the HTML for the Google homepage.
  }
})
```

```js
request('http://www.google.com', function (error, response, body) {
  if (!error && response.statusCode == 200) {
    console.log(body) // Show the HTML for the Google homepage.
  }
})
```