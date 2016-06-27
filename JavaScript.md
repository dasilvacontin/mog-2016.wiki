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


```