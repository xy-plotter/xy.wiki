## API Reference

- [`var plotter = require('xy-plotter')`](plotter)
  - [`plotter.width`](plotter#plotterwidth)
  - [`plotter.height`](plotter#plotterheight)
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

## Examples
```js
```

### Basic usage
```js
```

### Export job as image
```js
```

### Save / load a job
```js
```

### Multiple jobs
```js
```

### More
See [arnaudjuracek/xy-*](https://github.com/arnaudjuracek?page=1&tab=repositories&utf8=%E2%9C%93&q=xy)