# 1. Web Server

A **web server** receives requests from clients and sends responses back.

### Basic Flow

```text
Client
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
Client
```

A web server can perform application logic and generate the response required by the client.

---

# 2. Listening on a Port

A server application listens on a particular **port**.

For example:

- Port `80` → commonly associated with HTTP
- Port `5000` → commonly used in Flask examples
- Port `8000` → another commonly used development port

The operating system receives network packets and uses destination information to determine which application should receive them.

### Simple Analogy

Think of a port as a **numbered door** into a computer.

```text
                 SERVER
        +---------------------+
        |                     |
        | Port 80  → Web App  |
        | Port 22  → SSH      |
        | Port ...            |
        |                     |
        +---------------------+
```

---

# 3. Flask Web Server

```python
@app.route("/")
def home():
    return "Hello"
```
**By default threaded mode is onn in flask server.**

# 4. Blocking / Non-Threaded Server

In a non-threaded server, requests are handled sequentially.

Conceptually:

```text
Request 1
   |
   v
Processing
   |
   v
Response
   |
   v
Request 2
   |
   v
Processing
   |
   v
Response
```

If Request 1 takes a long time, Request 2 has to wait.

### Important

> A long-running request can block other requests in non-threaded server.

---

# 5. Threaded Server

A threaded server can use separate threads to handle different requests.

```text
Request 1 → Thread 1
Request 2 → Thread 2
Request 3 → Thread 3
Request 4 → Thread 4
```

Multiple requests can therefore be active **concurrently**.

### Example

```text
Request 1 → Thread 1 → Processing
Request 2 → Thread 2 → Processing
Request 3 → Thread 3 → Processing
```

This improves the ability of the server to handle multiple requests at the same time.

---

# 6. Problem with Too Many Threads

Threads consume system resources.

Each thread can require:

- Memory
- CPU time
- Operating-system scheduling
- Context switching

If a very large number of requests arrive:

```text
Many Requests
      |
      v
Many Threads
      |
      v
High Resource Usage
```

Therefore:

> Threading improves concurrency, but creating an unlimited number of threads is not practical.

---

# 7. Concurrency

**Concurrency** means that multiple tasks can make progress during overlapping periods.

Concurrency does **not** necessarily mean that the tasks are physically executing at exactly the same time.

### Example: Single Core

Consider a single-core CPU:

```text
CPU
 |
 +-- Task A
 |
 +-- Task B
```

The CPU can switch between the tasks:

```text
Task A → Task B → Task A → Task B → Task A
```

This switching is called **context switching**.

Therefore, concurrency is possible even in a **single-core environment**.

---

# 8. Context Switching

**Context switching** means switching the CPU's execution from one task/thread to another.

Example:

```text
Time →

Task A |████|
Task B       |████|
Task A             |████|
Task B                   |████|
```

The CPU rapidly switches between tasks.

This allows multiple tasks to make progress even when there is only one CPU core.

### Important

> **Concurrency can be achieved using context switching in a single-core environment.**

This is an important quiz concept.

---

# 9. Concurrency Does NOT Mean Sequential Completion

A common mistake is to think:

> "In concurrency, one thread must finish before another thread starts."

This is **not correct**.

In concurrency:

```text
Thread 1 → Start
Thread 2 → Start
Thread 1 → Continue
Thread 2 → Continue
Thread 1 → Finish
Thread 2 → Finish
```

The execution of the tasks can overlap.

One thread does **not** have to completely finish before another thread starts.

### MCQ Trap

```text
"In concurrency, one thread must be completed before another thread starts."
```

**False.**

That describes sequential execution rather than concurrency.

---

# 10. Parallelism

**Parallelism** means that multiple tasks are physically executed at the same time.

This requires multiple processing resources.

For example:

```text
CPU 1 → Thread A
CPU 2 → Thread B
```

Both threads can execute simultaneously.

---

# 11. Concurrency vs Parallelism

| Concurrency | Parallelism |
|---|---|
| Multiple tasks can make progress during overlapping periods | Multiple tasks execute simultaneously |
| Can happen on a single-core CPU | Requires multiple processing resources for true simultaneous execution |
| Can use context switching | Can use multiple processors/cores |
| Focuses on managing multiple tasks | Focuses on simultaneous execution |

### Simple Diagram

#### Concurrency

```text
Single CPU

Task A → Task B → Task A → Task B
```

#### Parallelism

```text
CPU 1 → Task A
CPU 2 → Task B
```

---

# 12. Most Important Difference

```text
CONCURRENCY
    ≠
PARALLELISM
```

### Remember

> **Concurrency is about multiple tasks being in progress.**

> **Parallelism is about multiple tasks executing at the same time.**

---

# 13. Quiz Concept: Concurrency on a Single Core

### Statement

> Concurrency is achieved using context switching in a single-core environment.

### Correct

**TRUE**

A single CPU core can switch between multiple threads/tasks.

```text
Task A
  ↓
Context Switch
  ↓
Task B
  ↓
Context Switch
  ↓
Task A
```

Therefore, concurrency does not require multiple CPU cores.

---

# 14. Quiz Concept: Threads in Concurrency

### Statement

> In concurrency, one thread must be completed before another thread starts.

### Correct

**FALSE**

Concurrent tasks can overlap in their execution.

```text
Thread A → ████████
Thread B →     ████████
```

Thread B can start before Thread A has completed.

---

# 15. Quiz Concept: Parallelism

### Statement

> In parallelism, multiple threads can be executed at the same time on multiple processors.

### Correct

**TRUE**

For example:

```text
Processor 1 → Thread A
Processor 2 → Thread B
Processor 3 → Thread C
```

These threads can execute simultaneously.

---

# 16. Long-Running Tasks

Some backend operations can take a significant amount of time.

Examples include:

- Computationally intensive processing
- Image processing
- Face recognition
- Other heavy computations

Example:

```text
User uploads image
       |
       v
Face Detection
       |
       v
Face Recognition
       |
       v
Database Matching
       |
       v
Result
```

Such tasks can take much longer than a normal web request.

---

# 17. Problem with Long-Running Tasks

Suppose the web server directly performs a computationally intensive task.

```text
Client
  |
  v
Web Server
  |
  v
Long Computation
  |
  v
Response
```

The web server has to spend time performing the computation.

This can cause:

- Long response times
- Poor user experience
- Other requests waiting
- High resource usage

---

# 18. Long-Running Tasks with Threads

Threading can allow multiple long-running tasks to execute concurrently.

```text
Request 1 → Thread 1 → Heavy Task
Request 2 → Thread 2 → Heavy Task
Request 3 → Thread 3 → Heavy Task
```

However, if thousands of users submit computationally intensive tasks:

```text
1000 Requests
      |
      v
1000 Threads
      |
      v
High Resource Usage
```

Therefore, simply adding more threads may not be the best solution.

---

# 19. Asynchronous Backend Tasks

An **asynchronous backend task** allows a long-running task to be handled separately from the immediate request-response operation.

Instead of:

```text
Client
  |
  v
Web Server
  |
  v
Long Task
  |
  v
Response
```

we can use:

```text
Client
  |
  v
Web Server
  |
  | Submit Task
  v
Task Server
  |
  v
Long Task
```

The web server can continue handling other work rather than waiting for the long-running task to finish.

---

# 20. Why Use Asynchronous Backend Tasks?

Asynchronous backend tasks are usually used to run **computationally intensive or long-running tasks asynchronously**.

### Basic Architecture

```text
Client
  |
  v
Front-End / Web Server
  |
  | Task
  v
Task Server
  |
  v
Computationally Intensive Task
```

The task server performs the expensive operation separately.

---

# 21. Front-End Server and Task Server

A system can have:

```text
             Client
                |
                v
         Front-End Server
                |
                v
           Task Server
                |
                v
        Heavy Computation
```

The front-end server handles the user's request.

The task server handles computationally intensive work.

---

# 22. Asynchronous Notification

The client does not necessarily have to wait for the task to finish.

For example:

```text
Client
  |
  | Request
  v
Front-End Server
  |
  | Hand Task
  v
Task Server
  |
  | Task running...
  |
  +--------------------+
                       |
                       v
                 Notify Client
```

The client can be notified asynchronously after the task is completed.

---

# 23. Important Quiz Concept: Does the Client Always Wait?

### Incorrect statement

> The user/client only gets the response back after the task is completed.

**FALSE** for the asynchronous backend task architecture being discussed.

The purpose of asynchronous processing is that the client does not necessarily need to wait for the long-running task to complete.

The task can be handed over to a task server.

---

# 24. Synchronous vs Asynchronous

## Synchronous

The client waits for the operation to complete.

```text
Client
  |
  v
Server
  |
  v
Long Task
  |
  v
Response
```

The response comes after the task finishes.

---

## Asynchronous

The task can be handed off and completed later.

```text
Client
  |
  v
Web Server
  |
  v
Submit Task
  |
  +-------> Immediate Response
  |
  v
Task Server
  |
  v
Long Task
  |
  v
Result / Notification Later
```

---

# 25. Important Condition for Asynchronous Tasks

Asynchronous processing is especially useful when the immediate response does **not** depend on the result of the long-running task.

For example:

```text
Submit Request
      |
      v
Queue Task
      |
      v
Tell Client "Task Submitted"
      |
      v
Worker Performs Task
```

The user does not need to wait for the entire computation.

---

# 26. Example: Sending an Email

Suppose a user submits a form and an email needs to be sent.

The application can:

```text
User
 |
 v
Web Server
 |
 v
Submit Email Task
 |
 +------> Respond to User
 |
 v
Task Worker
 |
 v
Send Email
```

The email operation can happen asynchronously.

---

# 27. Front-End Server and Task Server Can Be Separate

The architecture can have:

```text
               Client
                  |
                  v
          +---------------+
          | Front-End     |
          | Server        |
          +-------+-------+
                  |
                  v
          +---------------+
          | Task Server   |
          +-------+-------+
                  |
                  v
          Computational
             Task
```

This allows the front-end server to focus on serving clients while the task server focuses on computationally intensive work.

---

# 28. Different Programming Languages

The **Web Server and Task Server do not need to be implemented in the same programming language**.

For example:

```text
Python Web Server
       |
       v
C++ Task Server
```

Another possibility:

```text
Python Web Server
       |
       v
Java Task Server
```

Another:

```text
Python Web Server
       |
       v
Go Task Server
```

The components communicate through an appropriate communication mechanism.

---

# 29. Important Quiz Concept: Same Language?

### Statement

> The Web Server and the task server need to be implemented in the same language.

### Correct Answer

**FALSE**

They can be implemented in different programming languages.

For example:

```text
Web Server → Python
Task Server → C++
```

---

# 30. Message Queues

The web server and task server need a mechanism to communicate.

A **message queue** can be used for this purpose.

```text
Web Server
     |
     | Task Message
     v
Message Queue
     |
     v
Task Server
```

A message might contain information such as:

```text
"Process this image."
```

---

# 31. Message Broker

A **message broker** acts as an intermediary between components.

```text
Web Server
     |
     | Message
     v
Message Broker
     |
     | Message
     v
Task Worker
```

The broker can receive messages from the web server and deliver them to workers.

---

# 32. Task Queue

A task queue stores tasks waiting to be processed.

For example:

```text
Web Server
    |
    v
+----------------+
| Task Queue     |
+----------------+
| Task 1         |
| Task 2         |
| Task 3         |
| Task 4         |
+----------------+
       |
       v
    Worker
```

The worker processes tasks from the queue.

---

# 33. Multiple Workers

Multiple workers can process tasks.

```text
              Task Queue
                  |
       +----------+----------+
       |          |          |
       v          v          v
   Worker 1   Worker 2   Worker 3
       |          |          |
       v          v          v
    Task A     Task B     Task C
```

This allows the task-processing system to handle more work.

---

# 34. Distributed Systems

When different components of an application run on different machines or systems, we can have a **distributed system**.

For example:

```text
                Web Server
                    |
                    v
              Message Broker
               /          \
              v            v
          Worker 1      Worker 2
              |            |
              v            v
           Task A       Task B
```

The components communicate over a network.

---

# 35. Challenges of Distributed Systems

Distributed systems introduce additional challenges.

Important challenges include:

- Deadlocks
- Handling failures
- Real-time failure handling
- Security

---

# 36. Deadlocks

A **deadlock** can occur when components wait for each other in such a way that none of them can continue.

Conceptually:

```text
Process A
   |
   | Waiting for B
   v
Process B
   |
   | Waiting for A
   v
Process A
```

Both are waiting.

Therefore, neither can proceed.

---

# 37. Failure Handling

Distributed systems can experience failures.

For example:

```text
Web Server
    |
    v
Task Server
    X
   FAILED
```

The system needs to deal with situations such as:

- A worker becoming unavailable
- A server crashing
- A network failure
- A task failing

Handling failures is therefore an important challenge in distributed systems.

---

# 38. Security

Distributed systems communicate over networks.

Therefore, security becomes important.

Possible concerns include:

- Unauthorized access
- Authentication
- Communication security
- Protecting messages
- Protecting services

Security is therefore another challenge of distributed systems.

---

# 39. Quiz Concept: Distributed System Challenges

### Question

> What are the potential challenges of a distributed system?

Possible challenges include:

- Deadlocks
- Handling failures in a real-time distributed system
- Security

Therefore:

```text
Deadlocks
     +
Failure Handling
     +
Security
     ↓
Distributed System Challenges
```

### MCQ Answer

**All of the above**

---

# 40. Execution Mechanisms

The task-processing system can use different mechanisms to execute tasks.

Examples include:

- Threads
- Coroutines
- Greenlets

These mechanisms can be used to achieve concurrent execution.

---

# 41. Threads

Threads provide a way to execute multiple tasks concurrently.

```text
Thread 1 → Task A
Thread 2 → Task B
Thread 3 → Task C
```

The operating system can schedule these threads.

---

# 42. Coroutines

A **coroutine** is another mechanism for managing concurrent execution.

Coroutines can allow execution to be suspended and resumed.

Conceptually:

```text
Coroutine A
     |
     | Pause
     v
Coroutine B
     |
     | Pause
     v
Coroutine A
```

This can provide concurrency without requiring a separate operating-system thread for every task.

---

# 43. Greenlets

**Greenlets** are another lightweight execution mechanism.

They are used for cooperative execution and can be lighter than operating-system threads in appropriate contexts.

The lecture introduces threads, coroutines, and greenlets as mechanisms related to concurrent task execution.

---

# 44. Celery

**Celery** is introduced as an example of a task-management system for Python.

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

Celery allows tasks to be processed separately from the normal request-handling flow.

---

# 45. Overall Architecture

The complete architecture can be represented as:

```text
                         CLIENT
                           |
                           | HTTP Request
                           v
                    +-------------+
                    | Web Server  |
                    |   Flask     |
                    +------+------+
                           |
                           | Task
                           v
                    +-------------+
                    |   Message   |
                    | Queue/Broker|
                    +------+------+
                           |
                +----------+----------+
                |                     |
                v                     v
           Task Worker 1         Task Worker 2
                |                     |
                v                     v
          Heavy Task A           Heavy Task B
                |                     |
                +----------+----------+
                           |
                           v
                    Result / Notification
```

---

# 46. Important Quiz Statements

## Statement 1

> Concurrency is achieved using context switching in a single-core environment.

**TRUE**

```text
Single Core
    |
    +--> Task A
    |
    +--> Context Switch
    |
    +--> Task B
```

---

## Statement 2

> In concurrency, one thread must be completed before another thread starts.

**FALSE**

Concurrent threads can overlap in execution.

---

## Statement 3

> In parallelism, multiple threads can be executed at the same time on multiple processors.

**TRUE**

```text
Processor 1 → Thread A
Processor 2 → Thread B
```

---

## Statement 4

> Asynchronous backend tasks are usually used to run computationally intensive tasks asynchronously.

**TRUE**

---

## Statement 5

> One front-end server can hand computationally intensive tasks over to a task server and notify the client asynchronously.

**TRUE**

---

## Statement 6

> The client always gets the response only after the asynchronous task is completed.

**FALSE**

The task can be processed asynchronously.

---

## Statement 7

> The Web Server and Task Server must use the same programming language.

**FALSE**

They can use different languages.

---

## Statement 8

> Deadlocks, failure handling, and security can be challenges in distributed systems.

**TRUE**

---

# 47. Common MCQ Traps

## Trap 1: Concurrency = Parallelism

**Wrong**

```text
Concurrency = Parallelism
```

Correct:

```text
Concurrency != Parallelism
```

---

## Trap 2: Concurrency Requires Multiple Cores

**Wrong**

Concurrency can happen on a single core through context switching.

---

## Trap 3: Concurrent Threads Must Run at Exactly the Same Time

**Wrong**

That describes parallelism more closely.

---

## Trap 4: One Thread Must Finish Before Another Starts

**Wrong**

Concurrent threads can overlap.

---

## Trap 5: Asynchronous Means the Client Always Waits

**Wrong**

The purpose of asynchronous task processing is to allow the task to execute separately.

---

## Trap 6: Web Server and Task Server Must Use the Same Language

**Wrong**

They can be implemented in different languages.

---

## Trap 7: Distributed Systems Only Have Network Problems

**Wrong**

Distributed systems can face:

- Deadlocks
- Failures
- Security issues
- Other coordination problems

---

# 48. High-Priority Concepts for Quiz

If you are revising quickly, prioritize these concepts:

### 1. Concurrency

```text
Multiple tasks can make progress.
```

### 2. Context Switching

```text
CPU switches between tasks.
```

### 3. Single-Core Concurrency

```text
A single core can still provide concurrency.
```

### 4. Parallelism

```text
Multiple tasks execute simultaneously.
```

### 5. Concurrency vs Parallelism

```text
Concurrency → overlapping progress
Parallelism → simultaneous execution
```

### 6. Asynchronous Backend Tasks

```text
Long / computationally intensive work
        ↓
Task Server
        ↓
Execute asynchronously
```

### 7. Task Server

```text
Web Server → Task Server
```

### 8. Different Languages

```text
Web Server → Python
Task Server → C++ / Java / Go
```

### 9. Distributed System Challenges

```text
Deadlocks
Failures
Security
```

---

# 49. Quick Revision Table

| Concept | Meaning |
|---|---|
| Web Server | Handles HTTP requests and responses |
| Port | Identifies where network communication should be delivered |
| Non-threaded Server | Handles requests sequentially |
| Threaded Server | Handles multiple requests using threads |
| Thread | Unit of execution |
| Concurrency | Multiple tasks can make progress during overlapping periods |
| Context Switching | Switching CPU execution between tasks |
| Parallelism | Multiple tasks execute simultaneously |
| Task Server | Handles long-running/computationally intensive tasks |
| Asynchronous Task | Task executed separately from the immediate request-response flow |
| Message Queue | Holds/transfers tasks between components |
| Message Broker | Acts as an intermediary for messages |
| Worker | Executes tasks |
| Distributed System | System whose components communicate across machines/networks |
| Celery | Python task-management system |

---

# 50. One-Minute Revision

```text
WEB SERVER
    |
    v
Receives Requests
    |
    v
Blocking Problem
    |
    +----------------------+
    |                      |
    v                      v
Non-Threaded           Threaded
    |                      |
    v                      v
Sequential            Concurrent
                           |
                           v
                    Threads / Context
                       Switching
                           |
                           v
                     Concurrency
                           |
                           +----------------+
                           |                |
                           v                v
                     Single Core       Multiple Cores
                           |                |
                           v                v
                     Concurrency       Parallelism
```

For long-running tasks:

```text
Client
   |
   v
Web Server
   |
   v
Task Queue / Broker
   |
   v
Task Server / Worker
   |
   v
Computationally Intensive Task
   |
   v
Result / Notification
```

---

# 51. Final Exam Checklist

Before attempting the quiz, make sure you can answer these without hesitation:

- What is a web server?
- What does it mean for a server to listen on a port?
- What is a non-threaded server?
- What is a threaded server?
- Why can a blocking server cause problems?
- Why do threads consume resources?
- What is concurrency?
- What is context switching?
- Can concurrency happen on a single-core CPU?
- What is parallelism?
- What is the difference between concurrency and parallelism?
- What are long-running computational tasks?
- Why can threading alone be insufficient for heavy tasks?
- What is an asynchronous backend task?
- Why use a task server?
- Does the client always have to wait for an asynchronous task?
- Can the web server and task server use different programming languages?
- What is a message queue?
- What is a message broker?
- What is a distributed system?
- What are the challenges of distributed systems?
- What are deadlocks?
- Why is failure handling important?
- Why is security important?
- What are threads, coroutines, and greenlets?
- What is Celery?

---

# 52. Most Important Statements to Memorize

> **Concurrency can be achieved using context switching even in a single-core environment.**

> **In concurrency, one thread does not have to complete before another thread starts.**

> **Parallelism allows multiple threads to execute at the same time on multiple processors.**

> **Concurrency and parallelism are not the same.**

> **Asynchronous backend tasks are useful for long-running or computationally intensive work.**

> **A front-end server can hand computationally intensive tasks over to a task server and notify the client asynchronously.**

> **The client does not necessarily have to wait for the task to complete before receiving a response.**

> **The Web Server and Task Server do not need to be implemented in the same programming language.**

> **Distributed systems can face challenges such as deadlocks, failure handling, and security.**
