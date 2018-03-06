## Description
`Cancel` function allows to cancel a `PARENT` worker.

## Why
When you create a worker automatically a virtual worker is created at the root/parent of current worker.
So, if you never used a worker whereas it is created, baby-worker will never stop and events will never called.

## Demo
```javascript
const workers = new babyWorkers;

// Console Time
console.time('time');

// Cancel parent worker
const runMe = workers.create('cancel', (worker) => {
    console.log('Here is never called');
    worker.pop();
});

// process

runMe.cancel();

// All workers has finish
workers.complete((error) => {
    console.log('Worker was canceled so workers.complete is never called');
});
```