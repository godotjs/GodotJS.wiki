
*Worker* is currently supported as an experimental feature with limitations:
* Can not use script classes (GodotJSScript) in workers 
* `transferable objects` are not supported
* `onerror` and `onready` events are not implemented yet

# A Simple Example

```ts
// tests/master.ts
// ...

let worker = new Worker("tests/worker");
worker.onmessage = function (m: any) {
    console.log("master: get message", m);
    worker.terminate();
}
worker.postMessage("hello");
```

```ts
// tests/worker.ts

onmessage = function (m: any) {
    console.log("worker: get message", m);
    postMessage("worker result");

    // worker can terminate itself by calling `close()`
    // close();
}

```
