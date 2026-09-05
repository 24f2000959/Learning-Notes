# Modern Application Development - II

# Web Servers

## 1. Introduction

This lecture introduces **Web Servers** as a foundation for understanding how to handle **asynchronous tasks** in web applications.

A web application may need to perform tasks that take a long time. Therefore, we first need to understand how web servers work and why long-running tasks can create problems.

### Topics Covered

- How a basic web server works
- Listening on a port
- Flask as a web server
- Blocking / non-threaded servers
- Threaded servers
- Limitations of threads
- Concurrency vs parallelism
- Blocking servers and interactivity
- Long-running tasks
- Compute-intensive tasks
- Task servers
- Asynchronous task frameworks
- Message queues and brokers
- Execution systems
- Threads, coroutines and greenlets
- Using different programming languages for workers
- Celery

---

# 2. Simplest Possible HTTP Server

At the most basic level, an HTTP server performs the following operations:

1. Opens a TCP connection in **listen mode**
2. Waits for incoming connections
3. Reads the incoming request
4. Interprets the request
5. Generates a response
6. Sends the response back to the client

### Basic Flow

```text
Client / Browser
       |
       | HTTP Request
       v
   Web Server
       |
       | Process Request
       v
 HTTP Response
       |
       v
Client / Browser
```

The simplest HTTP server can therefore be thought of as:

```text
Listen
  ↓
Receive Request
  ↓
Read Request
  ↓
Process Request
  ↓
Generate Response
  ↓
Send Response
```

---

# 3. Listening on a Port

A server application listens on a particular **port**.

For example:

- Port `80` is commonly associated with HTTP.
- Flask examples can run on ports such as `5000`, `8000`, or another specified port.

The operating system receives network packets and checks their destination information.

If a packet is targeted at a particular port, the operating system sends that packet to the application that is listening on that port.

### Simple Analogy

Think of a port as a **numbered door** into a computer.

```text
                 SERVER
        +---------------------+
        |                     |
        | Port 80  → Web app  |
        | Port 22  → SSH      |
        | Port ...            |
        |                     |
        +---------------------+
```

The port helps the operating system determine **which application should receive the communication**.

---

# 4. Networking Stack

The operating system contains a networking stack that receives packets from a network.

The network could be:

- Ethernet
- Wi-Fi
- A telephone/dial-up network
- Other networking mechanisms

The packets received by the operating system contain Internet Protocol information.

They can also contain additional headers indicating that they belong to **TCP (Transmission Control Protocol)**.

A TCP connection contains information about the application/port that the connection is trying to reach.

For example:

```text
Network Packet
      |
      v
TCP Information
      |
      v
Destination Port = 80
      |
      v
Operating System
      |
      v
Application Listening on Port 80
```

---

# 5. What Does the Web Server Do?

Once the web server receives a connection, it:

1. Reads the data sent by the client.
2. Interprets the data as an HTTP request.
3. Checks whether the request makes sense.
4. Processes the request.
5. Generates an appropriate response.
6. Sends the response back to the client.

### Basic Flow

```text
Incoming Connection
        |
        v
Read Request
        |
        v
Interpret HTTP Request
        |
        v
Process Request
        |
        v
Generate Response
        |
        v
Send Response
```

---

# 6. Flask as a Web Server

Flask is used in the course as a way to implement a basic web server.

A Flask application:

- Is written in Python.
- Listens on a particular port.
- Receives incoming requests.
- Interprets those requests.
- Generates responses.

The response could be:

- Plain text
- Rendered HTML
- A template
- A file

### Basic Architecture

```text
Browser
   |
   | HTTP Request
   v
Flask Application
   |
   | Process Request
   v
Response
   |
   v
Browser
```

---

# 7. Flask Routing

Flask uses routes to determine which Python function should handle a particular request.

Example:

```python
@app.route("/")
def home():
    return "Hello"
```

When the browser sends:

```text
GET /
```

Flask invokes:

```text
home()
```

The value returned by the function becomes the response sent to the browser.

### Flow

```text
GET /
  |
  v
Flask Route
  |
  v
home()
  |
  v
"Hello"
  |
  v
Browser
```

---

# 8. Example Flask Application

The lecture demonstrates a simple Flask application containing:

- Flask
- Python's `time` module
- A global variable `x`
- A route for `GET /`

A simplified version is:

```python
from flask import Flask
import time

app = Flask(__name__)

x = 1

@app.route("/")
def hello_repler():
    global x

    x += 1

    print(time.asctime())

    time.sleep(2)

    return "Hello, Repler! " + str(x) + " " + time.asctime()
```

The function performs several operations:

1. Accesses the global variable `x`.
2. Increments `x`.
3. Prints the current time.
4. Sleeps for 2 seconds.
5. Returns a string to the browser.

---

# 9. Server Console vs Browser

An important distinction is between output printed by the server and data returned to the browser.

For example:

```python
print(time.asctime())
```

prints the time on the **server console**.

It does not send that output to the browser.

On the other hand:

```python
return "Hello"
```

produces the HTTP response sent to the browser.

### Flow

```text
Python Function
      |
      +---- print() ----> Server Console
      |
      +---- return -----> Browser
```

---

# 10. `time.sleep()`

The example contains:

```python
time.sleep(2)
```

This causes the current execution to wait for **2 seconds**.

The lecture uses this deliberately to demonstrate the behavior of blocking and threaded servers.

Conceptually:

```text
Request
   |
   v
Execute Function
   |
   v
sleep(2)
   |
   | Wait 2 seconds
   v
Return Response
```

During `sleep()`, the request has not completed.

---

# 11. Running the Flask Application

The application can be started using:

```python
if __name__ == "__main__":
    app.run(
        host="0.0.0.0",
        port=8080,
        threaded=False
    )
```

### `host`

```python
host="0.0.0.0"
```

means the application listens on all IP addresses that the system is connected to.

### `port`

```python
port=8080
```

specifies the port on which the Flask application listens.

### `threaded`

```python
threaded=False
```

specifies that the server should run in non-threaded mode.

The lecture uses `threaded=False` to demonstrate blocking behavior.

---

# 12. Non-Threaded / Blocking Server

A **non-threaded server** handles requests one at a time.

Suppose Request 1 takes 2 seconds:

```text
Request 1
    |
    v
Processing
    |
    | 2 seconds
    v
Response
```

If Request 2 arrives during this time:

```text
Request 1 → [==========] → Response
Request 2 → waits
```

Request 2 has to wait until Request 1 is finished.

---

# 13. Multiple Requests in Non-Threaded Mode

Suppose the browser sends three requests quickly:

```text
Request 1
Request 2
Request 3
```

The requests are handled sequentially:

```text
Request 1 → Processing → Response
                              |
                              v
                         Request 2
                              |
                         Processing
                              |
                              v
                           Response
                              |
                              v
                         Request 3
```

The server handles the next request only after finishing the current one.

---

# 14. Demonstration of Blocking Behavior

In the lecture, the browser sends several requests quickly.

Each request contains:

```python
time.sleep(2)
```

In non-threaded mode, the requests do not all execute simultaneously.

Instead:

```text
Request 1 → sleep(2) → Response
                           |
                           v
                      Request 2
                           |
                       sleep(2)
                           |
                           v
                       Response
                           |
                           v
                      Request 3
```

This is why multiple requests take longer when processed sequentially.

---

# 15. Why Does the Server Block?

The important setting is:

```python
threaded=False
```

While the server is busy responding to one request, it cannot accept another request in the same way.

Therefore:

```text
Request 1
   |
   | Server busy
   |
Request 2 → Wait
Request 3 → Wait
```

The lecture demonstrates that the server becomes ready to listen for the next request only after the current request has finished.

---

# 16. Threaded Web Server

A threaded web server can handle multiple requests concurrently.

When:

```python
threaded=True
```

is used, the server can accept a new request even while another request is still being processed.

Conceptually:

```text
Request 1 → Thread 1 → Processing
Request 2 → Thread 2 → Processing
Request 3 → Thread 3 → Processing
Request 4 → Thread 4 → Processing
```

---

# 17. How a Threaded Web Server Works

A threaded server generally:

1. Accepts an incoming request.
2. Starts a new thread to handle that request.
3. Immediately goes back to listening for the next request.

### Architecture

```text
                 Web Server
                     |
              Listen for Request
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
   Request 1     Request 2     Request 3
       |             |             |
    Thread 1      Thread 2      Thread 3
       |             |             |
       v             v             v
   Response       Response       Response
```

The web server's main responsibility is to accept requests and hand them off for processing.

---

# 18. Receptionist Analogy

A threaded web server can be compared to a receptionist.

The receptionist:

1. Receives a person/request.
2. Determines who should handle the request.
3. Directs the person to the appropriate worker.
4. Immediately becomes available for the next person.

Similarly:

```text
Incoming Request
       |
       v
Web Server
       |
       | Hand off
       v
Worker / Thread
       |
       v
Process Request
```

The web server does not need to perform all the work itself.

---

# 19. Flask Threaded Mode

In the setup discussed in the lecture, Flask operates in threaded mode by default.

When threaded mode is enabled, multiple requests can be accepted even when previous requests are still pending.

For example:

```text
Request 1 → sleep(2)
Request 2 → sleep(2)
Request 3 → sleep(2)
Request 4 → sleep(2)
```

These requests can all be active during approximately the same 2-second period.

---

# 20. Multiple Requests in Threaded Mode

Suppose four requests arrive quickly:

```text
Request 1
Request 2
Request 3
Request 4
```

The server can create separate threads:

```text
Request 1 → Thread 1 → sleep(2)
Request 2 → Thread 2 → sleep(2)
Request 3 → Thread 3 → sleep(2)
Request 4 → Thread 4 → sleep(2)
```

All four requests can progress concurrently.

The responses therefore arrive close together rather than waiting for one another sequentially.

---

# 21. Blocking vs Threaded

| Non-Threaded / Blocking | Threaded |
|---|---|
| Handles one request at a time | Can handle multiple requests |
| Later requests wait | New requests can be accepted |
| One long request can block others | Other requests can continue |
| Poorer interactivity | Better interactivity |
| Does not create a new thread per request | Uses separate threads to handle requests |
| Lower thread resource usage | Each thread consumes resources |

### Non-Threaded

```text
R1 ██████████
             R2 ██████████
                         R3 ██████████
```

### Threaded

```text
R1 ██████████
R2 ██████████
R3 ██████████
```

---

# 22. Threads Consume Resources

Threading is not free.

Each thread consumes system resources.

These include:

- Memory
- CPU time
- Operating-system scheduling resources

If a large number of threads are active simultaneously:

```text
Many Requests
      |
      v
Many Threads
      |
      v
More Memory Usage
      |
      v
More CPU Scheduling
      |
      v
Possible Slowdown
```

---

# 23. Problems with Thousands of Threads

Suppose there are thousands of active threads:

```text
1000+ Threads
     |
     +----> Memory consumption
     |
     +----> CPU scheduling
     |
     +----> Context switching
```

The system may:

- Run out of memory
- Spend too much CPU time switching between threads
- Become slower
- Experience degraded performance

Therefore, threading improves concurrency but has limits.

---

# 24. Scaling Across Multiple Servers

If one server cannot handle the number of threads required, the workload can potentially be distributed across multiple servers.

Conceptually:

```text
             Incoming Requests
                    |
          +---------+---------+
          |                   |
          v                   v
      Server 1             Server 2
          |                   |
       Threads             Threads
```

This allows the workload to be distributed.

The question becomes whether tasks can be:

- Kept on the same server
- Distributed among different servers
- Scaled across multiple servers

---

# 25. Concurrency

**Concurrency** means that multiple tasks are logically happening during overlapping periods.

They do not necessarily execute physically at the exact same instant.

For example:

```text
Task A → 1 ms
Task B → 1 ms
Task A → 1 ms
Task B → 1 ms
```

The CPU can switch rapidly between the tasks.

This can make it appear to a human that both tasks are happening at the same time.

---

# 26. Time Multiplexing

Consider:

```text
Task A → 1 ms
Task B → 1 ms
Task A → 1 ms
Task B → 1 ms
```

The CPU is rapidly switching between tasks.

This is called **time multiplexing**.

The CPU can switch so rapidly that humans perceive the tasks as happening simultaneously.

This is an example of **concurrent execution**.

---

# 27. Parallelism

**Parallelism** means that multiple tasks are physically executing at the same time using multiple processors or cores.

For example:

```text
CPU 1 → Task A
CPU 2 → Task B
```

Here, Task A and Task B are actually being executed simultaneously.

---

# 28. Concurrency vs Parallelism

```text
Concurrency != Parallelism
```

### Concurrency

Multiple tasks can make progress during overlapping periods.

### Parallelism

Multiple tasks physically execute at the same time.

### Important Exam Point

> **Threads imply concurrency, but threads do not automatically imply parallelism.**

---

# 29. Threads Do Not Require One CPU Core Each

Suppose a computer has:

```text
4 CPU cores
```

It can still run:

```text
Thousands of threads
```

because the operating system can rapidly switch between threads.

Therefore:

```text
Number of Threads != Number of CPU Cores
```

A system with only a few cores can still support many concurrent threads.

---

# 30. Why Threaded Web Servers Are Powerful

Threaded web servers can handle large numbers of incoming requests because many requests can be active concurrently.

For example:

```text
Request 1 → Thread 1
Request 2 → Thread 2
Request 3 → Thread 3
...
Request N → Thread N
```

The operating system manages the concurrent execution of these threads.

However, the number of threads is still limited by available resources.

---

# 31. Blocking Server

A blocking server causes the client to wait until the server responds.

This can be poor for interactivity.

```text
Client
  |
  | Request
  v
Server
  |
  | Processing
  |
  | Client waits
  |
  v
Response
```

If the request takes a long time, the client has to wait for the entire operation.

---

# 32. Bank Counter Analogy

A blocking server is similar to a bank with only one cash counter.

```text
Customer 1 → Cashier
Customer 2 → WAIT
Customer 3 → WAIT
Customer 4 → WAIT
```

If Customer 1 takes a long time, everyone else has to wait.

With multiple cash counters:

```text
Customer 1 → Counter 1
Customer 2 → Counter 2
Customer 3 → Counter 3
Customer 4 → Counter 4
```

other customers can continue even if one customer's transaction takes longer.

---

# 33. Long-Running Tasks

A **long-running task** is a task that takes significant time to complete.

Example from the lecture:

> A user uploads a photograph and the server performs face detection and face recognition.

The server may need to:

1. Receive the photograph.
2. Detect faces.
3. Match faces against a known database.
4. Alert the user when a match is found.

This can be a computationally intensive task.

---

# 34. Long-Running Task + Blocking Server

Suppose the web server directly performs face recognition in blocking mode.

```text
User uploads photo
       |
       v
Web Server
       |
       v
Face Recognition
       |
       | Long processing
       v
Result
```

The user must wait until the computation finishes.

The browser may display something such as:

```text
Loading...
Loading...
Loading...
Loading...
```

The user has little or no useful interactivity during this period.

---

# 35. Long-Running Task + Non-Threaded Server

If the server is also non-threaded:

```text
User 1 → Long Face Recognition
                 |
                 | Server blocked
                 |
User 2 → WAIT
User 3 → WAIT
User 4 → WAIT
```

Only one request can effectively be handled at a time.

A large request can therefore affect all other users.

---

# 36. Long-Running Task + Threaded Server

Threading allows multiple users to submit requests.

However, suppose many users upload photographs simultaneously:

```text
1000 Users
    |
    v
1000 Long-Running Tasks
    |
    v
1000 Threads
```

The server may experience:

- High memory usage
- High CPU usage
- Too much thread scheduling
- Slow performance
- Sluggish responses

Therefore, simply using threads is not necessarily the best solution for computationally intensive tasks.

---

# 37. Why Are Long-Running Tasks a Problem?

The main problem is that some tasks are:

- Computationally intensive
- Time-consuming
- Resource-intensive

Examples include:

- Face recognition
- Image processing
- Other heavy computations

The important question is:

> **Should a web server directly run compute-intensive tasks?**

---

# 38. Separating Web Servers and Compute Servers

Instead of making the web server perform heavy computation directly, separate the responsibilities.

### Direct Approach

```text
User
  |
  v
Web Server
  |
  v
Heavy Computation
```

### Better Approach

```text
User
  |
  v
Web Server
  |
  | Dispatch Task
  v
Compute / Task Server
  |
  v
Heavy Computation
```

The web server focuses on application logic while another server performs the expensive computation.

---

# 39. Role of the Web Server

The web server can focus on:

- Receiving HTTP requests
- Handling application logic
- Returning HTML
- Handling uploaded data
- Dispatching long-running tasks

Instead of doing the heavy computation itself.

---

# 40. Role of the Compute Server

The compute server focuses on:

- Computationally intensive operations
- Specialized processing
- Long-running tasks

For example:

```text
Web Server
     |
     +----> Face Recognition Server
     |
     +----> Image Processing Server
     |
     +----> Other Compute Server
```

---

# 41. Specialized Compute Servers

A specialized compute server may have:

- Large amounts of memory
- Specialized hardware
- Resources optimized for a particular computation

For example:

```text
Web Server
     |
     v
Face Recognition Server
     |
     v
Specialized Hardware
```

This allows the computation to be performed more efficiently.

---

# 42. Independent Scaling

The web front end and compute servers can be scaled independently.

Suppose many users suddenly upload photographs.

Instead of adding many front-end servers, we may increase the number of compute workers:

```text
                Web Server
                    |
                    v
                Task System
              /      |      \
             v       v       v
         Worker 1 Worker 2 Worker 3
```

The web server can remain focused on accepting requests and dispatching tasks.

---

# 43. Task Server

This leads to the concept of a **task server**.

A task server is separate from the web server and is responsible for performing tasks.

```text
Web Server
    |
    | Task
    v
Task Server
    |
    v
Computation
```

Important questions include:

- How should the web server communicate with compute servers?
- How should they coordinate their activities?
- How should tasks be distributed?
- How can the system automatically scale?

---

# 44. Asynchronous Task Frameworks

This leads to the idea of **asynchronous task frameworks**.

The goals are:

1. Allow the user/application to define a set of tasks.
2. Allow the web server to dispatch tasks for execution later.
3. Allow tasks to complete asynchronously.
4. Allow results to be updated or collected later.

### Basic Architecture

```text
Web Server
    |
    | Dispatch Task
    v
Task System
    |
    v
Worker
    |
    v
Long-Running Task
    |
    v
Result Later
```

The important idea is that the web server does not have to wait for the long-running task to finish.

---

# 45. Asynchronous Completion

Suppose the web server receives a task:

```text
"Process this image."
```

Instead of waiting:

```text
Web Server
    |
    v
Process Image
    |
    | Wait
    v
Return Response
```

it can dispatch the task:

```text
Web Server
    |
    v
Dispatch Task
    |
    v
Continue / Respond
```

Meanwhile:

```text
Worker
    |
    v
Process Image
    |
    v
Complete Later
```

---

# 46. When Should Asynchronous Tasks Be Used?

The main rule is:

> **Use asynchronous tasks when the response to the user does not depend on the execution of the task.**

In other words, the application should be able to respond or continue without immediately needing the task's result.

---

# 47. Example: Sending an Email

Suppose a user submits a form.

The application needs to send a confirmation email.

The web server can dispatch the email task:

```text
User submits form
       |
       v
Web Server
       |
       v
Queue Email Task
       |
       +--------------------> Immediate Response
       |
       v
Email / SMTP System
       |
       v
Email Sent
```

The email may first sit in a queue.

The SMTP server can later determine:

- Where to send the email
- How to send it
- Other details required for delivery

---

# 48. Why Email Is a Good Example

The user does not necessarily need to wait for the actual SMTP operation to finish before the web page responds.

The application can display:

```text
"Email has been sent."
```

and the actual delivery can happen in the background.

Later, the application may indicate that the transaction failed if the email could not be sent.

---

# 49. When Should Asynchronous Tasks NOT Be Used?

Suppose the application needs an API response to update something on the screen.

```text
Request
   |
   v
API Fetch
   |
   v
Wait for Data
   |
   v
Update Screen
```

Here, the application needs the result before it can continue.

Therefore, simply handing the operation off as an independent background task does not solve the problem.

---

# 50. Frontend `async` vs Backend Asynchronous Tasks

The lecture emphasizes that the asynchronous task concept discussed here is **not the same as using `async` on the frontend**.

Frontend frameworks such as Vue can perform asynchronous operations.

For example:

```text
Browser
   |
   v
API Fetch
   |
   v
Data Arrives
   |
   v
Update UI
```

The purpose is often to maintain UI interactivity while waiting for the API response.

---

# 51. Backend Asynchronous Tasks

The asynchronous tasks discussed in this lecture are **backend tasks**.

They can be much longer-running and more computationally intensive.

```text
Web Server
    |
    v
Dispatch Task
    |
    v
Continue
    |
    v
Worker
    |
    v
Long-Running Computation
    |
    v
Result Collected Later
```

### Key Difference

```text
Frontend async
→ Often used to avoid blocking UI interaction.

Backend asynchronous task
→ Used to hand off potentially long-running backend work.
```

---

# 52. API Fetch vs Long-Running Backend Task

### Frontend API Fetch

```text
API Request
    |
    v
Wait for Response
    |
    v
Update UI
```

The data is expected to return reasonably quickly.

### Long-Running Backend Task

```text
Submit Task
    |
    v
Task Worker
    |
    v
Long Computation
    |
    v
Result Later
```

The computation may take much longer.

---

# 53. Message Queues

Once the web server and compute servers are separated, they need a way to communicate.

This introduces **message queues** and **brokers**.

A message queue can transfer tasks from the web server to task-processing servers.

```text
Web Server
     |
     | Task Message
     v
+----------------+
| Message Queue  |
| / Broker       |
+-------+--------+
        |
        v
   Task Worker
```

A message could contain information such as:

```text
"Process this image."
```

---

# 54. Message Broker

A **message broker** is responsible for transferring messages between:

- The requester
- Servers capable of performing the requested task

Conceptually:

```text
Requester
    |
    | Task Message
    v
Message Broker
    |
    | Task Message
    v
Worker
```

The broker acts as an intermediary between the components.

---

# 55. Collecting Results

The system must also deal with the results produced by workers.

```text
             TASK
Web Server ----------> Queue ----------> Worker
                                           |
                                           v
                                      Computation
                                           |
                                           v
                                         Result
                                           |
                                           v
Web Server <---------- Queue <---------- Worker
```

The overall system therefore needs to manage:

- Task submission
- Task execution
- Communication
- Result collection
- Coordination

---

# 56. Execution Systems

Another question is:

> How should the tasks actually be executed?

The lecture mentions:

- **Threads**
- **Coroutines**
- **Greenlets**

Coroutines and greenlets can be lighter than operating-system threads in the contexts discussed in the lecture.

The overall goal is to introduce some form of:

> **Concurrency**

into the execution system.

---

# 57. Threads

A thread is an execution unit that can allow a task to run concurrently with other tasks.

Conceptually:

```text
Request 1 → Thread 1
Request 2 → Thread 2
Request 3 → Thread 3
```

The operating system manages the execution of these threads.

---

# 58. Coroutines

A **coroutine** is another mechanism for managing concurrent execution.

In the context of this lecture, coroutines are mentioned as an alternative execution technique that can be lighter than creating operating-system threads.

---

# 59. Greenlets

**Greenlets** are also mentioned as a lightweight execution mechanism.

They can be lighter and easier to set up and tear down than operating-system threads in the contexts discussed.

The important overall idea is:

```text
Threads
Coroutines
Greenlets
     |
     v
Concurrency
```

---

# 60. Different Programming Languages

The component performing the actual task does not have to use the same programming language as the web server.

For example:

```text
Python + Flask
      |
      v
Task System
      |
      v
C++ Worker
```

Another possibility:

```text
Python + Flask
      |
      v
Java Worker
```

Another:

```text
Python + Flask
      |
      v
Go Worker
```

The computational task can therefore be implemented in a language that is suitable for the task.

---

# 61. Why Use Different Languages?

Different programming languages can be chosen based on the requirements of the computation.

For example:

```text
Web Application
→ Python / Flask

Compute Worker
→ C++ / Java / Go / etc.
```

The important point is that the web server and task-processing component do **not** need to be written in the same language.

---

# 62. Celery

The lecture introduces **Celery** as an example of a task-management system for Python.

Conceptually:

```text
Flask Web Application
        |
        | Submit Task
        v
    Task Queue
        |
        v
   Celery Worker
        |
        v
 Long-Running Task
```

Celery is an example of a system used to manage tasks outside the normal request-handling flow of a Python web application.

The lecture indicates that Celery will be studied in more detail later.

---

# 63. Overall Architecture

The complete idea can be represented as:

```text
                         USER
                           |
                           | HTTP Request
                           v
                    +-------------+
                    | Web Server  |
                    |   Flask     |
                    +------+------+
                           |
              +------------+------------+
              |                         |
         Quick Operation          Long-Running Task
              |                         |
              v                         v
          Response                Message Queue
                                        |
                                        v
                                 Task Worker(s)
                                        |
                                        v
                                Heavy Computation
                                        |
                                        v
                                  Result Later
```

---

# 64. Complete Request Processing

For a normal quick request:

```text
User
 |
 v
Web Server
 |
 v
Process Request
 |
 v
Response
```

For a long-running task:

```text
User
 |
 v
Web Server
 |
 v
Dispatch Task
 |
 v
Immediate Response / Continue
 |
 v
Task Queue
 |
 v
Worker
 |
 v
Long Computation
 |
 v
Result Later
```

---

# 65. Important Comparison: Non-Threaded vs Threaded

### Non-Threaded

```text
Request 1 → Finish
              |
              v
          Request 2 → Finish
                        |
                        v
                    Request 3
```

### Threaded

```text
Request 1 → Thread 1
Request 2 → Thread 2
Request 3 → Thread 3
```

### Main Difference

```text
Non-threaded
→ Requests are handled sequentially.

Threaded
→ Multiple requests can be handled concurrently.
```

---

# 66. Important Comparison: Concurrency vs Parallelism

### Concurrency

```text
Task A → 1 ms
Task B → 1 ms
Task A → 1 ms
Task B → 1 ms
```

Tasks make progress during overlapping periods.

### Parallelism

```text
CPU 1 → Task A
CPU 2 → Task B
```

Tasks are physically executing at the same time.

### Remember

```text
Concurrency != Parallelism
```

---

# 67. Important Comparison: Frontend Async vs Backend Async

### Frontend Async

```text
Browser
   |
   v
API Request
   |
   v
Wait
   |
   v
Data
   |
   v
Update UI
```

### Backend Async Task

```text
Web Server
   |
   v
Dispatch Task
   |
   v
Continue
   |
   v
Worker
   |
   v
Long Computation
   |
   v
Result Later
```

---

# 68. Important Comparison: Web Server vs Task Worker

### Web Server

Responsible for:

- HTTP requests
- Application logic
- Returning responses
- Dispatching tasks

### Task Worker

Responsible for:

- Long-running tasks
- Computationally intensive work
- Processing tasks received from the task system
- Producing results

---

# 69. Important Comparison: Blocking vs Asynchronous Task

### Blocking

```text
Request
   |
   v
Long Task
   |
   | Wait
   v
Response
```

### Asynchronous

```text
Request
   |
   v
Dispatch Long Task
   |
   v
Continue / Respond
```

Meanwhile:

```text
Worker
   |
   v
Long Task
   |
   v
Result Later
```

---

# 70. Exam-Focused Points

## ⭐ Point 1: Basic Web Server

A basic web server:

```text
Listen
   ↓
Receive Request
   ↓
Process Request
   ↓
Generate Response
   ↓
Send Response
```

---

## ⭐ Point 2: Port

A port identifies the destination for network communication so that the operating system can deliver the communication to the appropriate application.

---

## ⭐ Point 3: Non-Threaded Server

A non-threaded server effectively handles requests one at a time.

One request can block other requests.

---

## ⭐ Point 4: Threaded Server

A threaded server can accept and handle multiple requests concurrently using separate threads.

---

## ⭐ Point 5: Threads Consume Resources

Threads consume:

- Memory
- CPU time
- Operating-system scheduling resources

---

## ⭐ Point 6: Concurrency

Concurrency means multiple tasks can make progress during overlapping periods.

---

## ⭐ Point 7: Parallelism

Parallelism means multiple tasks physically execute at the same time using multiple processing resources.

---

## ⭐ Point 8: Most Important Distinction

> **Threads imply concurrency, but threads do not automatically imply parallelism.**

---

## ⭐ Point 9: Long-Running Tasks

Long-running computational tasks can block or overload a web server.

---

## ⭐ Point 10: Why Threading Alone Is Not Enough

Threading allows multiple tasks to run concurrently, but a large number of computationally intensive tasks can consume too many resources.

---

## ⭐ Point 11: Separate Compute Servers

Heavy computation can be moved from the web server to specialized task/compute servers.

---

## ⭐ Point 12: Asynchronous Tasks

Asynchronous tasks are useful when the immediate response to the user does not depend on the completion of the task.

---

## ⭐ Point 13: Message Queues

Message queues and brokers provide a way for the web server and task-processing workers to communicate.

---

## ⭐ Point 14: Different Languages

The web server and task workers do not have to use the same programming language.

---

## ⭐ Point 15: Celery

Celery is introduced as an example of a **task-management system for Python**.

---

# 71. One-Minute Revision

Remember this complete chain:

```text
Web Server
    |
    v
Multiple Requests
    |
    v
Blocking Problem
    |
    v
Threaded Server
    |
    v
Concurrency
    |
    v
Threads Consume Resources
    |
    v
Long-Running Tasks
    |
    v
Web Server Can Become Overloaded
    |
    v
Separate Task Workers
    |
    v
Asynchronous Tasks
    |
    v
Message Queues / Brokers
    |
    v
Task Execution
    |
    v
Celery
```

---

# 72. Final Takeaways

The central idea of this lecture is:

> **A web server should not unnecessarily perform long-running computational tasks itself.**

Instead, the web server can dispatch the task to a separate task-processing system.

```text
Web Server
    |
    v
Accept Request
    |
    v
Dispatch Long Task
    |
    v
Respond / Continue
    |
    v
Task Queue
    |
    v
Worker
    |
    v
Heavy Computation
    |
    v
Result Collected Later
```

### Key Concepts to Remember

- **Web Server**
- **Port**
- **TCP**
- **HTTP Request**
- **HTTP Response**
- **Flask**
- **Blocking Server**
- **Non-Threaded Server**
- **Threaded Server**
- **Threads**
- **Concurrency**
- **Parallelism**
- **Time Multiplexing**
- **Long-Running Tasks**
- **Compute-Intensive Tasks**
- **Task Server**
- **Compute Server**
- **Asynchronous Tasks**
- **Message Queue**
- **Message Broker**
- **Workers**
- **Coroutines**
- **Greenlets**
- **Celery**

### Core Idea

```text
Fast / Normal Work
→ Web Server handles it directly

Long / Heavy Work
→ Web Server dispatches it
→ Worker performs it
→ Result is collected later
```
