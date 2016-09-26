## API Reference

- [`var plotter = require('xy-plotter')`](#plotter)
  - [`plotter.width`](#plotterwidth)
  - [`plotter.height`](#plotterheight)
  - [`plotter.pen_positions`]()
    - [`plotter.pen_positions.up`]()
    - [`plotter.pen_positions.down`]()
  - [`plotter.decimals`]()
  - [`var job = plotter.Job(jobName)`]()
    - [`job.getName()`]()
    - [`job.getBuffer()`]()
    - [`job.addTobuffer(message)`]()
    - [`job.setSpeed(speedPercent)`]()
    - [`job.resetSpeed()`]()
    - [`job.drawBoundaries()`]()
    - [`job.home()`]()
    - [`job.getPosition()`]()
    - [`job.move(x, y)`]()
    - [`job.pen(position)`]()
    - [`job.pen_up(force_motion = false)`]()
    - [`job.pen_down(force_motion = false)`]()
    - [`job.svg(file)`]()
    - [`job.point(x, y)`]()
    - [`job.polygon(points)`]()
    - [`job.line(x1, y1, x2, y2)`]()
    - [`job.ellipse(centerX, centerY, width, height, sides = 100)`]()
    - [`job.circle(centerX, centerY, radius, sides = 100)`]()
    - [`job.triangle(x1, y1, x2, y2, x3, y3, x4, y4)`]()
    - [`job.rect(x, y, width, height)`]()
  - [`var serial = plotter.Serial(addresse, options)`]()
    - [`serial.connected`]()
    - [`serial.connect()`]()
    - [`serial.disconnect()`]()
    - [`serial.send(job)`]()
    - [`serial.sendList([job1, job2, ...])`]()
    - [`serial.sendMessage(message)`]()
  - [`var file = plotter.File()`]()
    - [`file.export(job, path)`]()
    - [`file.save(job, path)`]()
    - [`file.load(path)`]()
  - [`var stats = plotter.Stats()`]()
    - [`stats.getDistance()`]()
    - [`stats.getDuration()`]()
    - [`stats.getBenchmark()`]()

---

## `var plotter = require('xy-plotter')`
```js
```

### `plotter.width`
```js
```

### `plotter.height`
```js
```

### `plotter.pen_positions`
```js
```

##### `plotter.pen_positions.up`
```js
```

##### `plotter.pen_positions.down`
```js
```

### `plotter.decimals`
```js
```

### `var job = plotter.Job(jobName)`
```js
```

##### `job.getName()`
```js
```

##### `job.getBuffer()`
```js
```

##### `job.addTobuffer(message)`
```js
```

##### `job.setSpeed(speedPercent)`
```js
```

##### `job.resetSpeed()`
```js
```

##### `job.drawBoundaries()`
```js
```

##### `job.home()`
```js
```

##### `job.getPosition()`
```js
```

##### `job.move(x, y)`
```js
```

##### `job.pen(position)`
```js
```

##### `job.pen_up(force_motion = false)`
```js
```

##### `job.pen_down(force_motion = false)`
```js
```

##### `job.svg(file)`
```js
```

##### `job.point(x, y)`
```js
```

##### `job.polygon(points)`
```js
```

##### `job.line(x1, y1, x2, y2)`
```js
```

##### `job.ellipse(centerX, centerY, width, height, sides = 100)`
```js
```

##### `job.circle(centerX, centerY, radius, sides = 100)`
```js
```

##### `job.triangle(x1, y1, x2, y2, x3, y3, x4, y4)`
```js
```

##### `job.rect(x, y, width, height)`
```js
```

### `var serial = plotter.Serial(addresse, options)`
```js
```

##### `serial.connected`
```js
```

##### `serial.connect()`
```js
```

##### `serial.disconnect()`
```js
```

##### `serial.send(job)`
```js
```

##### `serial.sendList([job1, job2, ...])`
```js
```

##### `serial.sendMessage(message)`
```js
```

### `var file = plotter.File()`
```js
```

##### `file.export(job, path)`
```js
```

##### `file.save(job, path)`
```js
```

##### `file.load(path)`
```js
```

### `var stats = plotter.Stats()`
```js
```

##### `stats.getDistance()`
```js
```

##### `stats.getDuration()`
```js
```

##### `stats.getBenchmark()`
```js
```
