```js
<!DOCTYPE html>
<head>
</head>
<body>
  <canvas id="myCanvas"></canvas>

  <!-- or npm install gsap -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/1.18.5/TweenMax.min.js"></script>

  <script>
    const canvas = myCanvas
    const ctx = canvas.getContext('2d')

    canvas.width = window.innerWidth
    canvas.height = window.innerHeight
    ctx.imageSmoothingEnabled = false
    
    const playerSprite = new Image()
    playerSprite.src = "http://orig08.deviantart.net/daf2/f/2010/082/1/8/sonic___idle_by_rokkan_illidian.gif"
    
    const player = { x: 0, y: 0, sprite: playerSprite }

    function renderLoop () {
      requestAnimationFrame(renderLoop)
      ctx.clearRect(0, 0, canvas.width, canvas.height)
      const { x, y, sprite } = player
      ctx.drawImage(sprite, x, y, sprite.width * 2, sprite.height * 2)
    }
    renderLoop()

    TweenMax.to(player, 1, {x: 100, y: 100})
  </script>
</body>
</html>
```