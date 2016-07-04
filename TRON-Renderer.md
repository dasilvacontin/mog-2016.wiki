- [Global Composition Modes](http://www.w3schools.com/tags/canvas_globalcompositeoperation.asp)
- [Canvas tutorials](http://www.html5canvastutorials.com/)
- [Tint images](https://github.com/dasilvacontin/imgdye)
- [Sounds using Howler](https://github.com/goldfire/howler.js/) - [Example](https://github.com/dasilvacontin/dasilvacontin.github.io/blob/master/src/main.js#L3-L9)

main.js
```js
/* global myCanvas */
const { Turn } = require('./Turn.js')
const C = require('./constants.js')

const edge = 50
myCanvas.width = window.innerWidth
myCanvas.height = window.innerHeight
const ctx = myCanvas.getContext('2d')

let turn = new Turn([
  [1, 0, 0, 0],
  [0, 0, 0, 0],
  [0, 0, 0, 0],
  [0, 0, 0, 0]
], [{
  i: 0,
  j: 0,
  dir: C.RIGHT,
  alive: true
}], [null])

const colors = ['black', 'blue']

function renderGame () {
  for (let i = 0; i < turn.board.length; ++i) {
    const row = turn.board[i]
    for (let j = 0; j < row.length; ++j) {
      const cell = row[j]
      const color = colors[cell]
      ctx.fillStyle = color
      ctx.fillRect(j * (edge + 5), i * (edge + 5), edge, edge)
    }
  }
}

renderGame()
setInterval(function () {
  turn = turn.evolve()
  renderGame()
  console.log('step')
}, 500)

const KEY = {
  W: 87,
  A: 65,
  S: 83,
  D: 68
}

document.addEventListener('keydown', function (e) {
  switch (e.keyCode) {
    case KEY.S: turn.setInput(0, C.DOWN)
  }
})
```

npm scripts
```js
  "scripts": {
    "build": "browserify src/main.js -o dist/bundle.js && echo 'bundled!'",
    "watch": "chokidar 'src/**/*.js' 'test/**/*.js' -c 'npm test && npm run build'",
    "test": "standard && node test/turn.spec.js"
  },
```

index.html
```html
<!DOCTYPE html>
<head>
  <style>
    html, body {
      width: 100%;
      height: 100%;
      margin: 0;
      padding: 0;
    }
  </style>
</head>
<body>
  <canvas id="myCanvas"></canvas>
  <script src="bundle.js"></script>
</body>
```