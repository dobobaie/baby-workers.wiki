```javascript
const workers = new babyWorkers;

// Console Time
console.time('time');

workers.create('sworker', (worker) => {
    setTimeout(() => {
        console.log('sworker pop');
        worker.pop();
    }, (~~(Math.random() * 1000)));
}).run();

var myWorker = workers.create((worker) => {
    setTimeout(() => {
        console.log('myWorker pop');
        worker.pop();
    }, (~~(Math.random() * 1000)));
}).run();

workers.create('tworker', (worker) => {
    setTimeout(() => {
        console.log('tworker pop');
        worker.pop();
    }, (~~(Math.random() * 1000)));
}).run();

workers.all(workers.sworker, myWorker, workers.tworker.getPromise(), new Promise((reject, resolve) => {
    setTimeout(() => {
        console.log('Promise pop');
        resolve();
    }, (~~(Math.random() * 1000)));
}), 42).then(() => {
    console.log('Then callback called');
}).catch((err) => {
    console.log('Catch callback called', err);
});

// All workers has finish
workers.complete((error) => {
    console.log('All "workers" has finished', 'maybe some errors ?', error);

    // Console Time
    console.timeEnd('time');
});
```