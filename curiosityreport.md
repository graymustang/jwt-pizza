
# Curiosity Report: Exploring the Node.js Event Loop

## 1. Introduction

For my curiosity report, I decided to learn more about the Node.js event loop and how it affects server performance. I have done a lot of work with Node.js for work (mostly with updating dependencies), but there's a lot more to explore and understand. I want to understand how Node.js handles multiple requests at the same time.

What happens when one request takes a really long time to finish? This is a question that has kept me awake for about 10 months (the time that I've started working with node), and finally I decided to do the research. When one request takes a long time, do the other requests slow down too, much like a wreck on I-15? Or can Node handle all of them at the same time?

This is related to DevOps because understanding server performance helps us make applications more responsive and reliable. As a customer, I want to be able to order Pokemon cards (or virtual pizza) as fast as possible with no hitches.

## 2. Research

I started by looking up how the Node.js event loop works and the difference between blocking and non blocking code. Node.js uses an event loop to coordinate asynchronous operations. It basically lets a server handle multiple requests without having to wait for every operation to finish. But when synchronous JavaScript takes a long time to execute, it blocks the event loop. While the event loop is blocked, other JavaScript callbacks can't run.
I learned that `setTimeout()` is non blocking because it schedules a callback to execute later instead of keeping the JavaScript thread busy. 

### Research Sources

- [Node.js: The Event Loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
- [Node.js: Don't Block the Event Loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop)
- [Node.js: Visual Guide](https://www.builder.io/blog/visual-guide-to-nodejs-event-loop)

## 3. Current State of the Art

In today's day and age, Node.js applications use asynchronous operations to keep servers responsive. Us developers use promises, async and await, and non blocking APIs to handle operations like network requests and database communication. Node.js gives some tools for measuring event loop performance. One example is `monitorEventLoopDelay()`, which helps us figure out when the event loop is having delays. These tools are important for DevOps because they help with testing application performance and seeing problems before they affect users.

One of my favorite stories comes from my first software development job interview. I was asked, "What is your debugging process?" I gave some generic answer about stepping through the application and finding the bug. Afterward, my dad joked that I should have answered, "I just push to prd and wait for user reports to come in!"

Unfortunately, that's not exactly what good DevOps engineers should do. By understanding how Node.js works, especially the event loop, we can find performance issues before pushing code to production. Instead of waiting for customers to complain, we can test and monitor applications to fix the problems early.


## 4. Experiment 1: Blocking vs. Non blocking Requests

### Goal

My goal was to see how much blocking code affects the time it takes for a Node.js server to handle multiple requests.

### Hypothesis

I predicted that the blocking version would take longer because each request would keep the event loop busy for two seconds. I expected the non blocking version to finish faster because the requests could wait at the same time.

### Setup

First I made a Node.js HTTP server with two endpoints:

- `/blocking`: Uses a synchronous while loop that runs for approximately two seconds.
- `/nonblocking`: Uses `setTimeout()` to wait for about two seconds without blocking the event loop.

### Server Code

So I created a file called `server.js`.

```javascript
const http = require('node:http');

const server = http.createServer((req, res) => {
  if (req.url === '/blocking') {
    const start = Date.now()

    while (Date.now() - start < 2000) {
      //block the event loop for 2 seconds
    }

    res.end('Blocking request finished')
  } else if (req.url === '/nonblocking') {
    setTimeout(() => {
      res.end('Non blocking request finished')
    }, 2000)
  } else {
    res.end('Node.js server is running')
  }
})

server.listen(3000, () => {
  console.log('Server running on http://localhost:3000')
})
```

### Test Code

Then I created another file called `test.js` to send five requests to each endpoint.

```javascript
async function testRequests(path) {
  const start = performance.now()

  await Promise.all(
    Array.from({ length: 5 }, () =>
      fetch(`http://localhost:3000/${path}`)
    )
  )

  const seconds = (performance.now() - start) / 1000

  console.log(`${path}: ${seconds.toFixed(2)} seconds`)
}

async function main() {
  await testRequests('blocking')
  await testRequests('nonblocking')
}

main().catch(console.error)
```

### Steps to Reproduce

1. Install a current version of Node.js.
2. Create a folder named `node-event-loop`.
3. Create `server.js` and paste in the server code.
4. Create `test.js` and paste in that test code.
5. Open a terminal and run `node server.js`.
6. Open a second terminal and run `node test.js`.
7. Record the execution times for both endpoints.

### Results

| Request Type | Execution Time |
|---|---|
| Blocking | 10.08 seconds |
| Non blocking | 2.01 seconds |
| Difference | 8.07 seconds |

The non blocking version completed the five requests about five times faster than the blocking version.

### What I Learned

I was surprised that there was about an eight second difference between the two tests. That's a lot of time to wait for something, especially considering our short attention spans. The blocking version took around ten seconds because each request kept the JavaScript thread busy for two seconds. The non blocking version finished in about two seconds because the timers could run concurrently without keeping the event loop busy during the waiting period.

This helped me understand why blocking code can cause performance problems in Node.js applications. It also showed me that the way code handles waiting can make a big difference in server speed.

## 5. Experiment 2: How One Slow Request Affects Other Users

### Goal

For the second experiment, I wanted to find out if one slow request could delay another request that should normally respond immediately.

### Hypothesis

I thought that a simple request would be delayed when another request was blocking the event loop. I was also thinking that the simple request would respond a lot faster when the slow request used non blocking code.

### Test Code

I created a file named `test2.js`.

```javascript
const baseURL = 'http://localhost:3000'

function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms))
}

async function runExperiment(type) {
  console.log(`\nTesting ${type}...`)

  const slowRequest = fetch(`${baseURL}/${type}`)
  await sleep(100)
  const start = performance.now()

  const response = await fetch(baseURL)
  await response.text()

  const elapsed = performance.now() - start

  console.log(
    `Simple request response time: ${elapsed.toFixed(2)} ms`
  )

  await slowRequest
}

async function main() {
  await runExperiment('blocking')
  await runExperiment('nonblocking')
}

main().catch(console.error)
```

### Steps to Reproduce

1. Keep `server.js` running in the first terminal.
2. Create the `test2.js` file.
3. Paste the test code into the file.
4. Open another terminal.
5. Run `node test2.js`.
6. Record how long the simple request takes during each test.
7. Repeat the experiment to see if the results are the same/consistent.


### Results

After running Experiment 2 three times, I got these results:

| Run | Blocking | Non blocking |
|---|---|---|
| 1 | 1922.35 ms | 3.08 ms |
| 2 | 1910.39 ms | 3.06 ms |
| 3 | 1910.75 ms | 2.28 ms |
| **Average** | **1914.50 ms** | **2.81 ms** |

The average response time for the simple request was about 1,914 milliseconds when the event loop was blocked, compared to only 2.81 milliseconds when it wasn't. That means the simple request took about 681 times longer when another request was blocking the event loop.

### What I Learned

I was surprised by how big the difference was. I thought that the blocking request would slow things down, but I didn't realize it would affect another request that wasn't doing anything super complicated.

When the event loop was blocked, my simple request took almost two full seconds to finish. But when the other request used non blocking code, the same simple request finished in about three milliseconds.

This made me realize how much one piece of blocking code can affect an entire application. It's like trying to order a pizza online, but your order takes forever because someone else's request is keeping the server busy. I want my virtual JWT Pizza immediately when I order it!!! I also noticed that my results were pretty consistent across all three runs. So the difference wasn't just a random slowdown on my PC.

Overall, this experiment helped me understand why keeping the event loop available is super important for Node.js applications, especially if you have multiple users making requests at the same time.


## 6. Experiment 3: Measuring Event Loop Delay

### Goal

For the final experiment, I wanted to see if Node.js could actually detect when its event loop was being blocked.In the first two experiments, we measured how long requests took to finish. This time, we were measuring what was happening inside Node.js itself.

### Hypothesis

I predicted that blocking requests would create much larger event loop delays than non blocking requests.

### Setup

I used Node.js's built-in `monitorEventLoopDelay()` function from the `perf_hooks` module. I created two new files: `server3.js` and `test3.js.

The server recorded event loop delays while I sent five requests to the blocking and non blocking endpoints.Then I reset the measurements between tests so I could compare the two approaches.
Here is the test3.js file I created next:

```javascript

const baseURL = 'http://localhost:3001'

function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms))
}

async function test(type) {
  await fetch(`${baseURL}/reset`)

  //monitoring timer starts sampling
  await sleep(100)

  console.log(`\nTesting ${type}...`)

  const start = performance.now()

  await Promise.all(
    Array.from({ length: 5 }, async () => {
      const response = await fetch(`${baseURL}/${type}`)
      await response.text()
    })
  )

  const elapsed = (performance.now() - start) / 1000

  //let the histogram to record next sample
  await sleep(50)

  const response = await fetch(`${baseURL}/metrics`)
  const metrics = await response.json()

  console.log(`Total request time: ${elapsed.toFixed(2)} seconds`)
  console.log(`Maximum event loop delay: ${metrics.maxDelayMs} ms`)
}

async function main() {
  await test('blocking')
  await test('nonblocking')
}

main().catch(console.error)
```

And here is the server3.js file:
```javascript

const http = require('node:http')
const { monitorEventLoopDelay } = require('node:perf_hooks')

const histogram = monitorEventLoopDelay({ resolution: 10 })
histogram.enable()

const server = http.createServer((req, res) => {
  if (req.url === '/blocking') {
    const start = Date.now()

    while (Date.now() - start < 2000) {
      //block the loop for 2 seconds
    }

    res.end('Blocking request finished')

  } else if (req.url === '/nonblocking') {
    setTimeout(() => {
      res.end('Non-blocking request finished')
    }, 2000)

  } else if (req.url === '/reset') {
    histogram.reset()
    res.end('Metrics reset')

  } else if (req.url === '/metrics') {
    const maxDelay = histogram.max / 1e6

    res.setHeader('Content-Type', 'application/json')
    res.end(JSON.stringify({
      maxDelayMs: Number(maxDelay.toFixed(2))
    }))

  } else {
    res.end('Server running')
  }
})

server.listen(3001, () => {
  console.log('Monitoring server running on port 3001')
})
```

### Steps to Reproduce

1. Create `server3.js` and add the monitoring server code.
2. Create `test3.js` and add the test code.
3. Run `node server3.js` in one terminal.
4. Run `node test3.js` in another terminal.
5. Record the total request time and maximum event loop delay.
6. Repeat the experiment three times.
7. Compare the blocking and non blocking measurements.


### Results

After running Experiment 3 three times, I got these results:

| Run | Blocking Delay | Non blocking Delay |
|---|---|---|
| 1 | 2008.02 ms | 11.22 ms |
| 2 | 2008.02 ms | 36.73 ms |
| 3 | 2006.97 ms | 11.22 ms |
| **Average** | **2007.67 ms** | **19.72 ms** |

The blocking requests took about 10 seconds total. And the non blocking requests took about 2 seconds.The average maximum event loop delay was around 2,008 milliseconds for the blocking requests and only 19.72 milliseconds for the non blocking requests.

That's like 102 times more delay when using blocking code. That's like a pretty big number. Especially if you scale that to hundreds of requests. The pizza is gonna be cold when you finally get it...

### What I Learned

This experiment was pretty interesting because I got to see what was actually happening inside Node.js instead of just measuring how long requests took. When I ran the blocking requests, the event loop experienced delays of about two seconds. But when I used non blocking code, the delays were smaller. One thing that surprised me was that the blocking requests took about 10 seconds total, but the maximum event loop delay was only around two seconds.

I learned that `monitorEventLoopDelay()` measures delays in the event loop rather than the total time requests take. In my experiment, the results suggest that Node.js was able to run its monitoring timer between some of the blocking requests. Monitoring really is super useful in DevOps. Just because a server is running doesn't necessarily mean it's performing well.

If an application has blocking code, users could experience major delays without developers immediately realizing what's causing them. By monitoring event loop delays, we as developers can catch these performance problems and hopefully fix them before users start complaining.

## 7. Overall Conclusion

Overall, my experiments helped me answer the question I originally had about Node.js. I learned that Node.js can handle multiple requests concurrently, but one piece of blocking code can still slow down an entire server.
Experiment 1 showed me how much faster non blocking code can be when handling multiple requests. Experiment 2 helped me understand how one slow request can affect other users, and Experiment 3 showed me how developers can actually monitor and detect these problems. This research is especially useful for QA and DevOps because just knowing that an application works doesn't mean it's performing well. Testing multiple requests and monitoring event loop delays can help developers find problems before they affect customers.

At the end of the day, nobody wants to wait ten seconds for their virtual pizza.

### AI Attribution

AI (ChatGPT) was used to help brainstorm the Node.js curiosity report idea, as well as helping with markdown formatting (tables, headers).