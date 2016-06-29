server.js
```js
// server.js
const server = require('http').createServer()
const io = require('socket.io')(server)
const PORT = 3000

function onChangeDir (dir) {
  const socket = this
  console.log(dir)
  socket.emit('ok')
}

io.on('connection', (socket) => {
  console.log(`a socket with id ${socket.id} connected`)
  socket.on('changeDir', onChangeDir)
})

server.listen(PORT, () => console.log(`listening on ${PORT}`))
```

client.js
```js
// client.js
const io = require('socket.io-client')
const socket = io('http://localhost:3000')

socket.on('connect', () => {
  socket.on('ok', () => console.log('all good'))
  socket.emit('changeDir', 3)
})
```

## Game
```js
.turn
//  socket.id => bikeId
.players = {
  'asjkdhfaskdf': 2,
  'tuwekajgrsfd': 0
}
//         'tuw..',     ,'asjk..'
//          0       1     2
.sockets = [socket, null, socket]
```