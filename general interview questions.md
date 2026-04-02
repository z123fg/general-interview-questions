* How does Node.js handle async task:   
  * JavaScript runs on one main thread per Node runtime.  
  * Heavy synchronous code blocks that main thread(reason why we need event loop).  
  * libuv manages the event loop and helps handle async work without blocking JS.  
  * Async work may run through OS I/O, libuv thread pool, or native background work.  
  * When async work completes, its callback is placed into a task queue.  
  * The event loop takes ready callbacks from the task queue and runs them on the main JS thread.  
* What is the difference between  micro taskqueue and macro taskqueue?  
  * Both \= async callback queues  
  * Microtask \= higher priority  
  * Macrotask \= lower priority  
  * Microtask examples: Promise.then, await, queueMicrotask  
  * Macrotask examples: setTimeout, setInterval, I/O, events  
  * Current sync code finishes first  
  * Then all microtasks run  
  * Then next macrotask run  
* What is process.nexttick?  
  * Node-specific queue  
  * Runs even before microtask queue  
  * Higher priority than Promise.then  
  * Used for immediate follow-up work after current operation  
  * Can starve event loop if overused  
  * Common in Node internals, less recommended for normal app logic  
* What is libuv?  
  * C library used by Node.js  
  * Manages event loop  
  * Handles async I/O  
  * Provides and manage thread pool for some async tasks  
  * Bridges Node.js with OS async capabilities  
  * Key reason Node can do non-blocking work on one JS main thread  
* What is worker thread?  
  * Worker thread \= tool for multithreading  
  * Similar idea to Web Worker in browser  
  * Lets work run in parallel off the main thread  
  * In Node, each worker thread has its own JS runtime  
  * Used when one thread is not enough for CPU-heavy work  
  * use case: Image/video processing, ML/AI local inference  
* What is event emitter  
  * Node.js event pattern utility  
  * Used for event-driven programming  
  * Common in streams, servers, sockets, process  
  * class method  
    * on() \= register listener  
    * once() \= listen only one time  
    * emit() \= trigger event  
    * off() / removeListener() \= remove listener  
  * Many Node APIs built on top of it: streams, HTTP server, sockets, process, file streams  
* What is stream api?  
  * Stream processes data in Chunk \= one small piece of data flowing through the stream  
  * Instead of whole file/data at once  
  * Example: file stream emits many chunks until end  
  * Chunk can be Buffer, string, or object depending on stream type  
  * use case: Read large file and write to another file, Video/audio streaming  
  * necessity: memory efficient, Better for large files / big responses, stream chaining stages for multi stage processing  
* What is async, await?  
  * async/await is syntactic sugar over Promises.then, supported from ES6  
  * async marks a function as asynchronous  
  * async function always returns a Promise  
  * await waits for a Promise result inside an async function  
  * Makes async code look like synchronous code  
  * Easier to read than .then()  
* Do you prefer async await or Promise.then catch?  
  * Usually prefer async/await  
  * Better readability for sequential async flow  
  * Easier, standardized error handling with try/catch block  
  * Feels closer to normal control flow  
  * .then/.catch still useful for short chains  
* what is a generator function?  
  * Special function that can pause and resume  
  * Declared with function\*  
  * Uses yield to return values one by one  
  * Special function that can pause and resume  
  * Declared with function\*  
  * Uses yield to return values one by one  
  * this pattern is used in redux saga middleware for handling side effect  
  * code example:     
    function\* numbers() {  
      yield 1;  
      yield 2;  
      yield 3;  
    }  
      
    const gen \= numbers();  
      
    console.log(gen.next()); // { value: 1, done: false }  
    console.log(gen.next()); // { value: 2, done: false }  
    console.log(gen.next()); // { value: 3, done: false }  
    console.log(gen.next()); // { value: undefined, done: true }  
* what is backpressure?  
  * Stream api has internal buffer limit  
  * If buffer gets too full, producer should slow down  
  * API gives a signal  
  * Example: write() returns false  
  * Later drain event is triggered, means buffer has room again  
  * That signaling/flow control is called backpressure  
* What is [node.js](http://node.js) buffer?  
  * Buffer is Node.js built-in type for raw binary data  
  * Stores data as bytes  
  * Common in file, stream, and network I/O  
  * Useful for image, pdf, zip, socket payload, protocol data  
  * Can convert bytes to string if the bytes represent text  
  * Think of it as Node’s binary data container  
* Process vs Thread in [node.js](http://node.js):  
  * both have separate execution contexts  
  * both have separate call stack and event loop  
  * 2 processes \= like running 2 Node apps in 2 terminals  
  * processes are managed with child\_process / fork()  
  * worker threads are managed with worker\_threads / new Worker()  
  * process \= stronger isolation, heavier, slower communication  
  * worker thread \= lighter, more efficient communication  
  * worker threads live in the same process, not the same single JS runtime  
  * each worker thread has its own JS runtime / V8 isolate inside that process  
* What is a cluster in [node.js](http://node.js)?  
  * build on top of child\_process api(fork method to create new node.js process)  
  * Built for multi-process **server** scaling, lifecycle management  
  * One **primary** process \+ multiple **worker** processes  
  * Workers are separate Node processes  
  * comparable to kubernetes to docker container  
* How does [node.js](http://node.js) handle cpu heavy work?  
  * Main thread should mainly coordinate I/O and app logic  
  * CPU-heavy code blocks event loop, of the main thread  
  * Need to move heavy work off main thread  
  * Common options:  
    * worker\_threads: multi-threading  
    * child process / separate service: multi-process, such as using cluster api  
    * native addon: offload work to native code like(C++, rust) through Node-API \+ libuv/native background threads  
* What is the difference between synchronous and asynchronous APIs in Node?  
  * same api in [node.js](http://node.js) could have sync version and async version  
  * for example: fs.readFile vs fs.readFileSync  
  * sync api blocks main thread until done, but simple you don’t have to handle callback or promise, write code in waterfall fashion  
  * async code is preferred, it doesn’t block the main thread  
* How do you handle errors in async Node code?  
  * try/catch with async/await  
  * .catch() with Promise chains  
  * handle callback err in callback-style APIs. err first principal(pattern that err always be the first param in callback function)  
* What is middleware in Express?  
  * basically callback function that intercept incoming request and outgoing response  
  * use case:  
    * auth / token validation  
    * logging  
    * request parsing  
    * validation  
    * rate limiting  
    * error handling  
* What is the difference between app.use() and route handlers in Express?  
  * Route handler is basically app.use() plus HTTP method and route matching.  
  * app.use()  
  * route handler (app.get, app.post, etc.)  
    * handles specific HTTP method \+ path  
    * usually final request handler for that route  
* How do you secure a Node.js API?  
  * Authentication: check who made the request using session, JWT, or OAuth2  
  * Authorization: check whether this user is allowed to do this action  
  * api gateway:  prevent too many or malicious requests with rate limit, throttling, and monitoring  
  * Input validation: check request data is complete, valid, and safe  
  * Transport security: use HTTPS/TLS so request and response are encrypted on the network  
* How do you manage environment variables and secrets in Node?  
  * non-sensitive config: store in **deployment environment config** such as EC2 service config  
    * non-sensitive example: port number, feature flag, api base url  
  * sensitive config: store in **secret manager service** like aws secret manager  
    * sensitive example: passwords, tokens, keys  
  * Keep config outside code, load it from the environment, and store sensitive values in a secret manager instead of hardcoding them.  
* How do you debug memory leak or high CPU in a Node app?  
  * memory leak:   
    * Heap usage trend  
      * if it keeps growing and doesn’t drop, possible leak  
    * check heap snapshot, heap dump:   
      * check type, number of object in memory  
      * helps find retained objects and reference chains  
  * high CPU:   
    * use CPU profiler, find hot functions / blocking code  
* How do you scale a Node.js service in production?  
  * We usually deploy Node.js service on ECS, EKS, or EC2 Auto Scaling, and let the platform handle horizontal scaling based on traffic or resource metrics.  
  * Keep the service stateless  
  * run multiple instances behind a load balancer,   
  * use cloud autoscaling to scale horizontally.  
* What happens when an uncaught exception occurs?  
  * the error \=\> not catched by try catch block \=\> reaches the top \=\> crash the Node app.  
  * use try catch \=\>  async or vulnerable logic  
      
    
