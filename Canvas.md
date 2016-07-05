```js
const canvas = document.getElementById('myCanvas')
const ctx = canvas.getContext('2d')
canvas.width = window.innerWidth
canvas.height = window.innerHeight

function renderHexagon (x, y, color) {
    ctx.save()
    ctx.translate(x, y)
    ctx.beginPath()
    ctx.moveTo(0, -40)
    ctx.lineTo(50, -20)
    ctx.lineTo(50, 20)
    ctx.lineTo(0, 40)
    ctx.lineTo(-50, 20)
    ctx.lineTo(-50, -20)
    ctx.closePath()
    ctx.fillStyle = color
    ctx.fill()
    ctx.restore()
}

renderHexagon(100, 100, 'blue')
renderHexagon(200, 100, 'red')
```