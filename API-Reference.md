## API Reference

- [`var plotter = require('xy-plotter')`](#var-plotter--requirexy-plotter)
  - [`plotter.width`](#plotterwidth)
  - [`plotter.height`](#plotterheight)
  - [`plotter.pen_positions`](#plotterpen_positions)
  - [`plotter.decimals`](#plotterdecimals)
  - [`var job = plotter.Job(jobName)`](#)
    - [`job.getName()`](#)
    - [`job.getBuffer()`](#)
    - [`job.addTobuffer(message)`](#)
    - [`job.setSpeed(speedPercent)`](#)
    - [`job.resetSpeed()`](#)
    - [`job.drawBoundaries()`](#)
    - [`job.home()`](#)
    - [`job.getPosition()`](#)
    - [`job.move(x, y)`](#)
    - [`job.pen(position)`](#)
    - [`job.pen_up(force_motion = false)`](#)
    - [`job.pen_down(force_motion = false)`](#)
    - [`job.svg(file)`](#)
    - [`job.point(x, y)`](#)
    - [`job.polygon(points)`](#)
    - [`job.line(x1, y1, x2, y2)`](#)
    - [`job.ellipse(centerX, centerY, width, height, sides = 100)`](#)
    - [`job.circle(centerX, centerY, radius, sides = 100)`](#)
    - [`job.triangle(x1, y1, x2, y2, x3, y3, x4, y4)`](#)
    - [`job.rect(x, y, width, height)`](#)
  - [`var serial = plotter.Serial(addresse, options)`](#var-serial--plotterserialport-options)
    - [`serial.send(job)`](#serialsendjob)
    - [`serial.sendList([job1, job2, ...])`](#serialsendlistjob1-job2-)
    - [`serial.connect()`](#serialconnect)
    - [`serial.disconnect()`](#serialdisconnect)
    - [`serial.connected`](#serialconnected)
    - [`serial.sendMessage(message)`](#serialsendmessagemessage)
  - [`var file = plotter.File()`](#)
    - [`file.export(job, path)`](#)
    - [`file.save(job, path)`](#)
    - [`file.load(path)`](#)
  - [`var stats = plotter.Stats()`](#)
    - [`stats.getDistance()`](#)
    - [`stats.getDuration()`](#)
    - [`stats.getBenchmark()`](#)

---

### `var plotter = require('xy-plotter')`
Instantiate this whole XY-plotter module.
```js
var plotter = require('xy-plotter');
```

### `plotter.width`
Return the width of the plotter's drawing area. Default is 310 mm.
```js
var plotter = require('xy-plotter');

console.log(plotter.width); // 310
```

### `plotter.height`
Return the height of the plotter's drawing area. Default is 380 mm.
```js
var plotter = require('xy-plotter');

console.log(plotter.height); // 380
```

### `plotter.pen_positions`
Return an object containing the configuration of the pen holder angles (in degrees).
```js
var plotter = require('xy-plotter');

console.log(plotter.pen_positions); // {up: 0, down: 90}
```


### `plotter.decimals`
Return the number of decimals kept by the plotter after rounding values. A value of `2` means that `3.141592653589793` will become `3.14`.

```js
var plotter = require('xy-plotter');

console.log(plotter.decimals); // 2
```

### `var job = plotter.Job(jobName)`
```js
```

### `job.getName()`
```js
```

### `job.getBuffer()`
```js
```

### `job.addTobuffer(message)`
```js
```

### `job.setSpeed(speedPercent)`
```js
```

### `job.resetSpeed()`
```js
```

### `job.drawBoundaries()`
```js
```

### `job.home()`
```js
```

### `job.getPosition()`
```js
```

### `job.move(x, y)`
```js
```

### `job.pen(position)`
```js
```

### `job.pen_up(force_motion = false)`
```js
```

### `job.pen_down(force_motion = false)`
```js
```

### `job.svg(file)`
```js
```

### `job.point(x, y)`
```js
```

### `job.polygon(points)`
```js
```

### `job.line(x1, y1, x2, y2)`
```js
```

### `job.ellipse(centerX, centerY, width, height, sides = 100)`
```js
```

### `job.circle(centerX, centerY, radius, sides = 100)`
```js
```

### `job.triangle(x1, y1, x2, y2, x3, y3, x4, y4)`
```js
```

### `job.rect(x, y, width, height)`
```js
```

### `var serial = plotter.Serial(port, options)`
Instantiate a `serial` object on `port`. 

If `options.verbose` and `options.progressBar` are both set to `true`, the progress bar will show the current command running on the plotter.

When setting `options.disonnectOnJobEnd` to `false`, you will need to call `serial.disconnect()` at the end of the job.
```js
var serial = plotter.Serial('/dev/tty.wchusbserial1410', {
    baudRate: 115200,           // baudrate of the plotter's firmware
    verbose: false,             // output running commands in the TTY
    progressBar: true,          // output job progress in the TTY
    disconnectOnJobEnd: true,   // auto close the serial port at the end of a job
});
```

### `serial.send(job)`
Open the serial port specified in `var serial = plotter.Serial(port, options)`, send a `job` through it and resolve a Promise when the `job` is done.

If `serial.options.disonnectOnJobEnd` is set to `true`, the serial port is automatically closed when the `job` is done.

###### basic chaining
```js
var serial = plotter.Serial('/dev/tty.wchusbserial1410');

var job1 = plotter.Job('job-number-1');
serial
  .send(job1)
  .then(() => {
    console.log('job-numer-1 is done !');
  });
```

###### multilple job
```js
var serial = plotter.Serial('/dev/tty.wchusbserial1410');

var job1 = plotter.Job('job-number-1');
var job2 = plotter.Job('job-number-2');
serial
  .send(job1)
  .then(() => {
    console.log('job-number-1 is done, starting job-number-2 !');
    serial.send(job2);
  });
```

###### manually closing the port
```js
var serial = plotter.Serial('/dev/tty.wchusbserial1410', {disonnectOnJobEnd: false});

var job1 = plotter.Job('job-number-1');
serial
  .send(job1)
  .then(() => {
    console.log('job-numer-1 is done !');
    serial.disconnect();
  });
```


### `serial.sendList([job1, job2, ...])`
Open the serial port specified in `var serial = plotter.Serial(port, options)`, send multiples `job`s through it and resolve a Promise when all the `job`s are done.

Set `serial.options.disonnectOnJobEnd` to `false`, to avoid closing the serial port between each job.

```js
var serial = plotter.Serial('/dev/tty.wchusbserial1410', {disonnectOnJobEnd: false});

var jobs = [
  plotter.Job('job-number-1'),
  plotter.Job('job-number-2')
];

serial
  .sendList(jobs)
  .then(() => {
    console.log('all jobs done !');
    serial.disconnect();
  });
```

### `serial.connect()`
Manually open the serial port specified in `var serial = plotter.Serial(port, options)`
```js
var serial = plotter.Serial('/dev/tty.wchusbserial1410');

serial.connect();
```

### `serial.disconnect()`
Manually close the serial port specified in `var serial = plotter.Serial(port, options)`
```js
var serial = plotter.Serial('/dev/tty.wchusbserial1410');

serial.connect();
// do something
serial.disconnect();
```

### `serial.connected`
Return `true` of `false` depending on whether the serial port is open or not.

Note that when connecting the plotter is going home before handshaking, so you should test if `serial.connected == true` before doing something hacky on the serial port.

```js
var serial = plotter.Serial('/dev/tty.wchusbserial1410');

serial.connect();
console.log(serial.connected); // true 

serial.disconnect();
console.log(serial.connected); // false
```

### `serial.sendMessage(message)`
Send a custom `message` through the serial port specified in `var serial = plotter.Serial(port, options)`. Useful if you modify the plotter's firmware.

Note that you'll need to have the port open in order to send the message.
```js
var serial = plotter.Serial('/dev/tty.wchusbserial1410');

var hackyCommand = 'G28';
if (!serial.connected) {
  serial.connect();
}
serial.sendMessage(hackyCommand);
```


### `var file = plotter.File()`
```js
```

### `file.export(job, path)`
```js
```

### `file.save(job, path)`
```js
```

### `file.load(path)`
```js
```

### `var stats = plotter.Stats()`
```js
```

### `stats.getDistance()`
```js
```

### `stats.getDuration()`
```js
```

### `stats.getBenchmark()`
```js
```
