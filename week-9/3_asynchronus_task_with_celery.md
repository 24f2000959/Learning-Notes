# 1. Introduction

Celery is a Python library/framework used for executing tasks asynchronously.

The main purpose of asynchronous task execution is to handle **long-running tasks** without blocking the web server from handling user requests.

---

# 2. What is a Task Queue?

A **task queue** is a mechanism used to manage a large number of long-running tasks without interfering with the ability of the web server to handle user requests.

Normally, a web application receives an HTTP request from a client.

Instead of making the web server perform a long-running operation itself, the request handler can:

1. Receive the HTTP request.
2. Put the task into a queue.
3. Return a response quickly.
4. Allow a worker to execute the task separately.

### Basic Architecture

```text
Client
   |
   v
Web Server / Request Handler
   |
   | Put task into queue
   v
Task Queue
   |
   v
Worker
   |
   v
Execute Task
```

The request handler is responsible for receiving incoming web requests.

The task queue is responsible for storing tasks until they can be processed.

A worker takes tasks from the queue and executes them.

---

# 3. Priority in Task Queues

A queue may attempt to process tasks in **First-In-First-Out (FIFO)** order.

However, systems may also have different priority mechanisms.

For example, an urgent task may be sent through a high-priority queue.

```text
Normal Queue
Task 1
Task 2
Task 3

High Priority Queue
Urgent Task
```

The urgent task can be processed before normal tasks even if the normal tasks arrived earlier.

Therefore, queues do not necessarily have to follow strict FIFO ordering.

---

# 4. Separation of Concerns

The request handler does not always have to be the web frontend itself.

For example, a Flask application may need to send an email.

Instead of sending the email directly as part of the Flask request, the Flask application can create a task for sending the email.

```text
Flask Application
       |
       v
Create Email Task
       |
       v
Task Queue
       |
       v
Worker
       |
       v
Send Email
```

This is an example of **separation of concerns**.

The Flask application handles the web request, while another worker handles the email task.

---

# 5. Why Asynchronous Execution?

In a normal synchronous operation, the application waits for the task to complete before returning a response.

```text
Request
   |
   v
Execute Task
   |
   v
Wait
   |
   v
Task Complete
   |
   v
Return Response
```

This can be problematic when the task takes a long time.

With asynchronous execution:

```text
Request
   |
   v
Create Task
   |
   v
Put Task in Queue
   |
   v
Return Response

        Meanwhile

Queue
   |
   v
Worker
   |
   v
Execute Task
```

The user does not have to wait for the complete execution of the task.

---

# 6. Python Asynchronous Programming

Python provides mechanisms for asynchronous programming, including:

- `asyncio`
- `async`
- `await`

JavaScript also provides asynchronous programming using concepts such as:

- `async`
- `await`

However, simply making an operation asynchronous does not automatically provide all the functionality required for reliable task processing.

For example, an asynchronous operation by itself may not provide:

- Guaranteed completion
- Automatic retries
- Failure handling
- Retrying a task a certain number of times
- Result collection
- Result management

A task queue framework can provide mechanisms for handling these requirements.

---

# 7. Separate Runtime

Task queue processing is normally handled by a **separate runtime**.

A separate runtime is more than simply calling a function.

It has its own mechanism for:

- Handling tasks
- Executing tasks
- Handling failures
- Retrying tasks
- Getting results
- Continuing execution even when tasks take some time

Therefore, a task queue management system provides an environment for reliable execution of asynchronous tasks.

---

# 8. General Principles of Task Queues

There are some important principles to remember when designing a task queue system.

## 8.1 Adding a Task Should Be Very Fast

The operation of pushing a task onto a queue should be:

- Very fast
- Efficient
- Simple
- Preferably faster than executing the task directly

The purpose of a queue is not to introduce unnecessary overhead.

### Example

Suppose the task is:

```text
3 + 4
```

It would be inefficient to put this operation into a task queue.

The following could happen:

```text
Push task into queue
        |
        v
Another server pulls task
        |
        v
Execute 3 + 4
        |
        v
Return result
```

This would probably take longer than simply doing:

```text
3 + 4
```

directly on the primary server.

Therefore, very small operations should generally not be placed into a task queue unnecessarily.

---

# 9. CRUD Operations and Task Queues

Suppose a Flask application needs to create a new book entry in a database.

If the operation is simply a normal CRUD operation, it may be better to perform the database operation directly.

```text
Flask Application
       |
       v
Create Book in Database
       |
       v
Return Response
```

There may be no benefit in putting such a simple operation into a task queue.

The queue should be used when there is significant work that can be separated from the main request.

---

# 10. Example: Sending Notifications

Consider a book-management system.

A new book is added to the database.

After adding the book, the application may need to:

- Send emails to interested users
- Notify users who requested alerts
- Update information for users
- Update bestseller information
- Update library information
- Perform other related operations

Sending all these emails and performing all these updates during the original request could take a long time.

Therefore, the application can separate the immediate operation from the background tasks.

```text
Create New Book
       |
       +------> Send Emails
       |
       +------> Update Notifications
       |
       +------> Update Bestseller List
       |
       +------> Update Library Information
```

The database entry can be created immediately, while the additional tasks are pushed into a queue.

---

# 11. Queue Backlog

A queue is useful only if workers are available to process the tasks.

Suppose tasks are added to a queue continuously.

```text
Incoming Tasks
      |
      v
+-------------+
| Task Queue  |
+-------------+
      |
      v
   Workers
```

Workers must remove tasks from the queue and execute them.

The queue should eventually be able to **empty**.

If tasks are continuously added but workers cannot process them fast enough, a backlog will develop.

```text
Task Arrival Rate > Processing Rate
```

This results in an ever-growing queue.

Therefore, the system must have enough workers to handle the workload.

---

# 12. Potential Problems with Queueing Systems

Task queues are distributed systems.

Therefore, they can have many of the same problems that occur in distributed systems.

Some important problems include:

- Deadlock
- Queue/buffer sizing
- Buffer overflow
- Large messages
- Message size limitations
- Backlogs
- Lost information

Understanding these issues requires knowledge of distributed-system design principles.

---

# 13. Deadlock

A **deadlock** occurs when two or more systems are waiting for each other and none of them can proceed.

### Example

Suppose there are two servers:

```text
Server A
   |
   | Waiting for output from B
   v
Server B
   |
   | Waiting for something from A
   v
Server A
```

Server A is waiting for Server B.

Server B is also waiting for something that depends on Server A.

Therefore:

```text
A waits for B
B waits for A
```

Neither server can continue.

This is a deadlock.

### Characteristics of Deadlock

- It can result from poor system design.
- It can create a circular dependency.
- The systems become stuck.
- It can be difficult to detect.
- Careful system-level design is required to avoid it.

---

# 14. Queue and Buffer Size

A queueing system must consider how much information it can store.

Important questions include:

- How large should the buffer be?
- How much data should the buffer accept?
- Is there a limit on the number of messages?
- Is there a limit on the size of an individual message?
- What happens if a message is very large?

### Example: Large Images

Suppose every message contains an image that needs to be processed.

If an image is too large, it may not fit within the available buffer.

Therefore, the queue must be designed to handle the expected message sizes.

---

# 15. Buffer Overflow

Suppose tasks are being generated very quickly.

```text
Task Arrival Rate
        >
Worker Processing Rate
```

The queue will start filling up.

Eventually:

```text
+--------------------------------+
| Task | Task | Task | Task | ...|
+--------------------------------+
             FULL
```

If the buffer becomes full and more requests arrive, the system may have to drop new requests.

This results in:

```text
Buffer Overflow
       |
       v
Messages/Information Lost
```

Therefore, sufficient workers are needed to drain the queue.

---

# 16. Push Queue

A **Push Queue** is a queue where the client pushes a task onto the server queue.

The expectation is that the server should logically start processing the operation immediately.

Processing may still be delayed if resources are unavailable.

### Basic Architecture

```text
Client
   |
   | Push Task
   v
Server Queue
   |
   v
Worker/Server
   |
   v
Process Task
```

The main idea is:

> Push the task and process it as soon as possible.

---

# 17. Push Queue Example: Social Media

Suppose a user adds a new friend in a social media application.

Adding the friend may require:

- Updating the database
- Updating the number of friends
- Updating the network of friends
- Updating second-order friend information
- Replicating information in different places

These tasks can be placed into a push queue.

The expectation is that they will be processed reasonably quickly after being pushed.

---

# 18. Push Queue Example: Emails

Suppose a new book is registered in a book-management system.

Many users may have subscribed to similar books.

The application needs to send emails to those users.

Instead of sending every email during the main request:

```text
New Book
   |
   v
Email Tasks
   |
   v
Queue
   |
   v
Email Worker
```

The email tasks are pushed into the queue.

When the email server/worker is available, it can process the messages.

---

# 19. Pull Queue

A **Pull Queue** is different from a Push Queue.

In a Pull Queue:

1. Messages are placed onto the queue.
2. The server does not necessarily process them immediately.
3. The server periodically checks the queue.
4. The server pulls available messages.
5. Messages can be processed together.

```text
Clients
   |
   v
Queue
   |
   | Periodically pull
   v
Server
   |
   v
Process Tasks
```

Pull queues are especially useful for **batch-mode operations**.

---

# 20. Pull Queue Example: Leaderboard

Suppose many users are playing games.

Each game client sends the latest score:

```text
Player 1 ---> Score ---> Queue
Player 2 ---> Score ---> Queue
Player 3 ---> Score ---> Queue
Player 4 ---> Score ---> Queue
```

The server does not necessarily need to process every score immediately.

Instead, it can wait for a short period.

For example:

```text
Collect messages for 5 seconds
           |
           v
Process all messages together
           |
           v
Update leaderboard
```

This can reduce the server load.

If the server wakes up for every tiny message, there can be significant overhead.

Batching allows many small messages to be processed together.

---

# 21. Why Batch Processing Can Be Better

Suppose many small messages arrive.

Processing every message separately means:

```text
Message 1 -> Wake server -> Process
Message 2 -> Wake server -> Process
Message 3 -> Wake server -> Process
Message 4 -> Wake server -> Process
```

This can create unnecessary overhead.

Instead:

```text
Message 1 \
Message 2  \
Message 3   ---> Collect ---> Process Together
Message 4  /
```

The server can process a large number of messages quickly.

This is appropriate when the final result does not need to be updated in real time.

---

# 22. Pull Queue Example: Dashboard

Dashboards often update at a fixed interval.

For example:

```text
Every 1 second
```

or:

```text
Every 30 seconds
```

If a dashboard updates only once every 30 seconds, there may be no need to process every individual message immediately.

The server can periodically:

1. Check the queue.
2. Collect available information.
3. Process it.
4. Generate updated dashboard data.

This is another example of a Pull Queue.

---

# 23. Polling

One way of implementing a Pull Queue is **polling**.

Polling means repeatedly checking the queue to see whether data is available.

Example:

```text
Check Queue
     |
     v
Is data available?
     |
   No
     |
     v
Sleep
     |
     v
Check Queue Again
```

The server keeps checking periodically.

### Problem with Polling

Polling can be:

- CPU intensive
- Network intensive

This happens because the server continues checking the queue even when there is no data.

---

# 24. Polling vs Interrupts

In computer hardware, there is a distinction between:

- Polling
- Interrupts

With polling:

```text
CPU
 |
 +--> Check
 |
 +--> Check
 |
 +--> Check
 |
 +--> Check
```

The CPU repeatedly checks whether something has happened.

With an interrupt:

```text
CPU
 |
 | Wait
 |
 | <--- Interrupt
 |
 v
Perform Action
```

The CPU waits until it is explicitly notified.

In distributed systems, an interrupt-based approach is similar to an **event-driven system**.

---

# 25. Polling vs Event-Driven Systems

Polling is relatively easy to implement from a software perspective.

The client simply keeps checking whether data is available.

However, whether polling or an event-driven/interrupt-based mechanism should be used depends on the application.

There is no universal answer.

The developer must consider:

- Application requirements
- Frequency of updates
- Resource usage
- Network cost
- Response-time requirements

---

# 26. Long Polling

**Long Polling** is a variant of polling.

In long polling:

1. The client creates a connection.
2. The server keeps the connection open.
3. The server does not immediately send a response.
4. The server waits until data becomes available.
5. The server sends the data.
6. The connection is closed.

### Architecture

```text
Client --------------------> Server
       Connection Open

       Server waits...

Client <-------------------- Server
          Data

Connection closes
```

---

# 27. Blocking Read in Long Polling

The client has a physically open connection while waiting.

The client performs something similar to a **blocking read**.

It is waiting for data, but that does not necessarily mean that it is actively using CPU or doing other work.

This can be compared to:

```text
JavaScript async/await
```

where the client is awaiting data.

---

# 28. Long Polling vs Normal Polling

### Normal Polling

```text
Client -> Check
Server -> No data

Client -> Check
Server -> No data

Client -> Check
Server -> Data
```

The client repeatedly sends requests.

### Long Polling

```text
Client ----------------> Server

                     Wait...

                     Data available

Client <--------------- Server
```

The connection stays open until data is available.

This can make updates appear almost instantaneous from the client's perspective.

---

# 29. Examples of Task Queues

The lecture discusses several examples of task queue systems.

## High-End Examples

### Google App Engine

Google App Engine provides APIs for task queues.

### Tencent Cloud

Tencent Cloud also provides mechanisms for implementing such systems.

### AWS

Amazon Web Services provides **Simple Queue Service (SQS)**.

AWS SQS is primarily meant for messaging.

Workers can be implemented on top of the messaging system.

---

# 30. Messaging System vs Task Queue

An important distinction is the difference between a **messaging system** and a **task queue framework**.

Examples of messaging systems include:

- RabbitMQ
- Redis

These systems are largely language-independent.

They can be accessed from many programming languages.

For example, Redis can be used from:

- Python
- PHP
- C
- Go
- Java
- Many other languages

---

# 31. Python Task Queue Libraries

The lecture mentions several open-source task queue systems/frameworks for Python.

These include:

- Celery
- RQ (Redis Queue)
- Huey
- Django-Carrot

These systems provide mechanisms for handling asynchronous tasks.

---

# 32. What is Celery?

**Celery is a Python package/framework for handling asynchronous tasks.**

Celery combines:

```text
Messaging System
       +
Python/Languages Features
       +
Task Management
```

This provides useful functionality for asynchronous task execution.

---

# 33. Celery Requires a Message Broker

Celery requires a **separate broker for messaging**.

The broker is responsible for passing messages/tasks between the application and workers.

Examples include:

- Redis
- RabbitMQ

Basic architecture:

```text
Application
      |
      v
Message Broker
      |
      v
Celery Worker
```

---

# 34. Celery Requires a Result Backend

Celery also requires a **backend for collecting and storing results**.

Therefore, a Celery-based system typically contains:

```text
Application
     |
     v
Message Broker
     |
     v
Celery Worker
     |
     v
Execute Task
     |
     v
Result Backend
```

The result backend is responsible for storing or collecting task results.

---

# 35. Multiple Celery Workers

Multiple Celery instances/workers can operate together.

The messaging system is set up, and multiple workers can use it.

```text
                  Message Broker
                 /      |       \
                /       |        \
               v        v         v
           Worker 1  Worker 2  Worker 3
```

Multiple workers can execute tasks.

Celery instances can also auto-discover other workers.

This makes it possible to scale task processing by running multiple workers.

---

# 36. Celery Abstracts the Messaging System

Celery provides an abstraction over the underlying messaging system.

The application does not have to care whether the supported messaging system is:

- Redis
- RabbitMQ
- Another supported system

The developer can focus on implementing the tasks.

```text
              Celery
                 |
        +--------+--------+
        |                 |
      Redis            RabbitMQ
```

Celery handles much of the integration between task execution and the messaging system.

---

# 37. Components of a Celery-Based System

A Celery-based application requires several components.

## 1. Application

Contains the main application code and task definitions.

## 2. Message Broker

Handles messaging between the application and workers.

Examples:

- Redis
- RabbitMQ

## 3. Celery Worker

Executes the tasks.

## 4. Result Backend

Collects and stores task results.

### Complete Architecture

```text
                  Application
                       |
                       v
                Message Broker
                       |
             +---------+---------+
             |         |         |
             v         v         v
          Worker 1  Worker 2  Worker 3
             |         |         |
             +---------+---------+
                       |
                       v
                 Result Backend
```

---

# 38. Why Python Alone Is Not Enough

Normally, a Python program can simply be run using the Python interpreter.

However, a task queue framework requires additional infrastructure.

Python itself does not automatically provide:

- A separate message broker
- A messaging system between processes
- A result collector
- A task worker system

Therefore, using Celery requires more than simply writing Python code.

---

# 39. What Must Be Running?

To implement a Celery-based system, you need to manage multiple components.

Typically:

```text
Your Application
       +
Message Broker
       +
Result Backend
       +
Celery Workers
```

All these components must be functioning properly.

---

# 40. Managing Celery Infrastructure

Installing and managing a system like Celery requires care.

There are multiple processes/services involved.

If one component stops working, it may need to be:

- Restarted
- Checked
- Reconfigured
- Monitored

Other problems can also occur, such as:

- Memory issues
- Worker failures
- Broker failures
- Result backend problems

This is significantly more complicated than simply running one Python program.

---

# 41. When Should You Use a Task Queue?

The lecture emphasizes an important principle:

> Do not use a task queue just for the sake of using one.

Task queues should be used **when they are actually needed**.

A task queue introduces:

- Infrastructure
- Complexity
- Additional processes
- Monitoring requirements
- Potential distributed-system problems

Therefore, the benefits should justify the additional complexity.

---

# 42. Good Use Case: Sending Emails

One simple use case for a task queue is sending emails asynchronously.

Suppose a web application needs to send many emails.

Instead of making the user wait:

```text
User Request
     |
     v
Send Email
     |
     v
Return Response
```

the application can use:

```text
User Request
     |
     v
Create Email Task
     |
     v
Task Queue
     |
     v
Email Worker
     |
     v
Send Email
```

The email-sending operation becomes independent of the main application request.

This allows the email task to be handled reliably by a separate mechanism.

---

# 43. Celery on Replit

The lecture also discusses using Celery on platforms such as Replit.

Replit provides a virtual machine where code can run.

However, there are restrictions on what applications can be installed and run.

Running a Redis server in the background on Replit is therefore not necessarily straightforward.

It can be done, but requires additional work.

---

# 44. Important Conceptual Distinctions

## Synchronous vs Asynchronous

### Synchronous

```text
Request
   |
   v
Execute Task
   |
   v
Wait
   |
   v
Return Response
```

### Asynchronous

```text
Request
   |
   v
Queue Task
   |
   v
Return Response

Worker
   |
   v
Execute Task
```

---

# 45. Push Queue vs Pull Queue

| Feature | Push Queue | Pull Queue |
|---|---|---|
| Basic idea | Task is pushed to server/queue | Server pulls tasks periodically |
| Processing | Expected to happen quickly | Does not necessarily happen immediately |
| Suitable for | Near-immediate tasks | Batch processing |
| Example | Sending emails | Updating a leaderboard |
| Main idea | Push and process | Collect and process |

---

# 46. Polling vs Long Polling

| Feature | Polling | Long Polling |
|---|---|---|
| Connection | Repeated connections/checks | Connection remains open |
| Server behavior | Responds to each check | Waits until data is available |
| Client behavior | Repeatedly asks | Waits for server response |
| Resource usage | Can cause repeated requests | Reduces repeated checking |
| Result | Data received after a check | Data can appear almost instantaneous |

---

# 47. Message Broker vs Task Queue Framework

| Message Broker | Task Queue Framework |
|---|---|
| Handles messaging | Handles task management |
| Provides communication mechanism | Provides higher-level task functionality |
| Can be language-independent | Often provides language-specific APIs |
| Examples: Redis, RabbitMQ | Example: Celery |

### Key Idea

```text
Redis / RabbitMQ
       |
       v
Messaging System

Celery
       |
       v
Task Queue Framework
       |
       +--> Uses messaging system
       +--> Manages tasks
       +--> Provides Python functionality
```

---

# 48. Important Exam Points

- A task queue is used to manage long-running tasks.
- Task queues prevent long-running tasks from blocking web request handling.
- The request handler can push tasks into a queue.
- Workers execute tasks from the queue.
- FIFO may be used, but priority queues can also be used.
- Asynchronous execution does not automatically guarantee completion or retries.
- A task queue normally uses a separate runtime.
- Pushing a task into a queue should be fast.
- Very small tasks should generally not be unnecessarily queued.
- A queue should eventually be drained by workers.
- A continuously growing queue indicates insufficient processing capacity.
- Deadlock is a major distributed-system problem.
- Buffer overflow can cause messages to be dropped.
- Push queues are designed for tasks that should be processed quickly.
- Pull queues are useful for batch processing.
- Polling repeatedly checks for available data.
- Polling can be CPU/network intensive.
- Long polling keeps a connection open until data becomes available.
- Redis and RabbitMQ can act as messaging systems.
- Celery is a Python package/framework for asynchronous tasks.
- Celery requires a message broker.
- Celery also requires a result backend.
- Celery workers execute the actual tasks.
- Celery abstracts the underlying messaging system.
- Multiple Celery workers can operate together.
- Task queues should not be used unnecessarily.
- Sending emails is a good example of an asynchronous task.
- Running Redis/Celery on platforms such as Replit may require additional setup.

---

# 49. One-Line Definitions

**Task Queue:** A mechanism for storing tasks so that workers can execute them asynchronously.

**Worker:** A process that takes tasks from a queue and executes them.

**Asynchronous Task:** A task that can execute independently without requiring the main request to wait for its completion.

**Push Queue:** A queue where tasks are pushed and are expected to be processed as soon as possible.

**Pull Queue:** A queue where the server periodically pulls tasks for processing.

**Polling:** Repeatedly checking whether data is available.

**Long Polling:** Keeping a connection open until data becomes available.

**Deadlock:** A situation where systems wait for one another and become unable to proceed.

**Buffer Overflow:** A situation where incoming data exceeds the available buffer capacity.

**Message Broker:** A system that handles messages between different application components.

**Result Backend:** A mechanism used to collect and store task results.

**Celery:** A Python package/framework for handling asynchronous tasks.

**Redis:** A messaging/data system that can be used from multiple programming languages.

**RabbitMQ:** A messaging system that can be used as a broker for task processing.

---

# Questions and Answers

## Q1. Which of the following is true regarding point-to-point messaging?

- [x] A. There is one-to-one correspondence between message sender and message receiver.
- [x] B. Each message is consumed only once.
- [ ] C. Each message is processed multiple times.
- [ ] D. The message sender must know the receiver.

### Answer

**A and B**

### Explanation

In point-to-point messaging, a message is intended to be consumed by a single receiver/consumer.

Therefore:

- **A is correct** in the context of the question.
- **B is correct** because each message is consumed by one consumer.
- **C is incorrect** because the message is not intended to be consumed multiple times.
- **D is incorrect** because the sender does not necessarily need to directly know the specific receiver; the messaging system/queue can handle delivery.

---

## Q2. Which of the below is/are some Redis modules?

- [x] A. RedisTimeSeries
- [x] B. RedisAI
- [x] C. RedisGraph
- [ ] D. RedisSQL

### Answer

**A, B and C**

### Explanation

Redis has had modules/extensions such as:

- **RedisTimeSeries**
- **RedisAI**
- **RedisGraph**

`RedisSQL` is not one of the Redis modules listed in the question.

Therefore:

```text
A ✓
B ✓
C ✓
D ✗
```

---

## Q3. What are the different purposes for which Redis can be used?

- [x] A. Structured Database
- [x] B. Cache
- [x] C. Message broker
- [x] D. NoSQL database

### Answer

**A, B, C and D**

### Explanation

Redis can be used in several different ways, including:

- As a data store/database
- As a cache
- For messaging
- As a NoSQL database

The lecture specifically discusses Redis as an underlying messaging system and points out that Redis is language-independent and can be accessed from Python, PHP, C, Go, Java, and other languages.

---

## Q4. What does Redis stand for?

- [x] A. REmote DIctionary Server
- [ ] B. Rapid Data Server
- [ ] C. Rapid Data Solution
- [ ] D. None of the above

### Answer

**A. REmote DIctionary Server**

---

# Final Revision Sheet

```text
TASK QUEUE
    |
    +--> Handles long-running tasks
    |
    +--> Prevents web requests from being blocked
    |
    +--> Tasks are processed by workers


ASYNC EXECUTION
    |
    +--> Main application does not wait for task completion
    |
    +--> Python: asyncio, async, await
    |
    +--> Task queues can provide additional reliability features


PUSH QUEUE
    |
    +--> Client pushes task
    |
    +--> Task expected to be processed quickly


PULL QUEUE
    |
    +--> Server periodically pulls tasks
    |
    +--> Good for batch processing


POLLING
    |
    +--> Repeatedly check for data
    |
    +--> Can be CPU/network intensive


LONG POLLING
    |
    +--> Keep connection open
    |
    +--> Server responds when data is available


QUEUE PROBLEMS
    |
    +--> Deadlock
    +--> Buffer overflow
    +--> Queue backlog
    +--> Buffer sizing
    +--> Message size


MESSAGE BROKERS
    |
    +--> Redis
    +--> RabbitMQ


CELERY
    |
    +--> Python asynchronous task framework
    |
    +--> Requires message broker
    |
    +--> Requires result backend
    |
    +--> Uses workers
    |
    +--> Can have multiple workers
    |
    +--> Abstracts the underlying messaging system


CELERY ARCHITECTURE

Application
     |
     v
Message Broker
     |
     v
Celery Worker
     |
     v
Execute Task
     |
     v
Result Backend


IMPORTANT RULE

Do not use a task queue unnecessarily.

Use a task queue when:
    - Task is long-running
    - Task can execute asynchronously
    - Task should not block the web request
    - Reliable background processing is useful

Example:
    Sending emails asynchronously
```

# Quick MCQ Answers

| Question | Answer |
|---|---|
| Point-to-point messaging | **A, B** |
| Redis modules | **A, B, C** |
| Uses of Redis | **A, B, C, D** |
| Redis stands for | **A. REmote DIctionary Server** |
