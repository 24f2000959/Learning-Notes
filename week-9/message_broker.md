# Message Queues

## 1. Why Do We Need Messaging?

In a simple client-server model, multiple clients communicate with a server.

```text
Client 1 ──┐
Client 2 ──┼──→ Server
Client 3 ──┘
```

This works well when there is a single server handling requests.

However, in a **distributed system**, there may be many servers, each responsible for a different task.

For example:

```text
Web Server
Database Server
Image Processing Server
Email Server
```

These servers may need to communicate with each other.

The question is:

> How should these different servers communicate efficiently?

One possible solution is direct **point-to-point communication**, but this becomes difficult to manage as the number of servers increases.

---

# 2. Point-to-Point Communication

In point-to-point communication, servers communicate directly with each other.

```text
Server A ←→ Server B
   ↕           ↕
Server C ←→ Server D
```

If there are many servers, many connections may be required.

For `n` servers, the number of possible connections can grow approximately as:

```text
O(n²)
```

So, adding more servers can make the communication architecture increasingly complicated.

### Another Problem

Not every server needs to communicate with every other server.

For example:

```text
Web Server → Image Server
Web Server → Email Server
```

There may be no reason for:

```text
Database Server → Email Server
```

Therefore, direct connections can become inefficient and difficult to maintain.

---

# 3. Message-Based Communication

Instead of making every server directly communicate with another server, we can introduce a messaging system.

```text
Server A
   ↓
Message Queue / Broker
   ↓
Server B
```

The sender puts a message into the messaging system.

The receiver can obtain the message and process it.

This creates a separation between:

```text
Sending the message
        ↓
Processing the message
```

---

# 4. Message Queue

A **message queue** is a mechanism that stores messages/tasks until they can be processed by the appropriate consumer.

Basic structure:

```text
Producer
   ↓
Message Queue
   ↓
Consumer
```

### Producer

The producer creates or sends the message.

### Consumer

The consumer receives and processes the message.

### Example

Suppose a web server receives an image that needs to be processed.

```text
Web Server
    ↓
Message: "Process this image"
    ↓
Message Queue
    ↓
Image Processing Server
```

The web server does not have to directly communicate with the image-processing server.

---

# 5. Separation of Concerns

One of the main ideas behind messaging is **separation of concerns**.

Each server can concentrate on its own responsibility.

```text
Web Server
→ Handles web requests

Image Server
→ Performs image recognition

Email Server
→ Sends emails
```

For example, the web server can simply send:

```text
"Send an email to this user."
```

The email server is responsible for actually sending the email.

The web server does not need to worry about how the email is sent.

### Key Idea

> Messaging decouples the sending of a message from the execution of the task.

---

# 6. Asynchronous Communication

Message-based communication is useful because it can be **asynchronous**.

In synchronous communication:

```text
Send Request
     ↓
   WAIT
     ↓
Processing
     ↓
Response
```

The sender waits for the operation to complete.

In asynchronous communication:

```text
Send Message
     ↓
Continue Working

Meanwhile:

Message Queue
     ↓
Consumer
     ↓
Process Task
```

The sender does not need to wait for the consumer to finish the task.

### Example

A web server wants an email to be sent.

Instead of:

```text
Web Server
    ↓
Send Email
    ↓
WAIT
    ↓
Email Sent
    ↓
Response
```

it can do:

```text
Web Server
    ↓
Put "Send Email" message in queue
    ↓
Continue / Respond
```

The email server can process the message later.

### Remember

> Message queues allow the sender and processing of the message to be decoupled.

---

# 7. Why Asynchronous Processing Is Useful

Suppose a task takes a long time.

Examples:

- Image recognition
- Large computations
- Sending emails
- Other background processing

If the web server performs the task itself:

```text
Client
  ↓
Web Server
  ↓
Long Task
  ↓
Response
```

the web server remains occupied.

Instead:

```text
Client
  ↓
Web Server
  ↓
Message Queue
  ↓
Task Server
  ↓
Long Task
```

The task can be processed separately.

---

# 8. Ordered Processing

A queue can provide ordered processing.

The common ordering mechanism is:

```text
FIFO
```

FIFO means:

> **First In, First Out**

The first message placed in the queue is processed first.

```text
Message A → Message B → Message C
     ↓          ↓          ↓
    First      Second      Third
```

### Example

Suppose three people place orders:

```text
Person A → first
Person B → second
Person C → third
```

A FIFO queue processes them as:

```text
A → B → C
```

This can be useful when the order of transactions matters.

### Quiz Trap

```text
Message Queue → LIFO
```

❌ Incorrect

The lecture discusses **FIFO** for ordered transactions.

---

# 9. Data Flow Processing

Message queues also support a concept called **data flow processing**.

The basic idea is:

> A system reacts when the required data/message becomes available.

For example:

```text
Message Queue
      ↓
"Send Email"
      ↓
Email Server reacts
      ↓
Email is sent
```

The email server does not need to continuously perform work when there are no messages.

It can wait for messages to arrive.

---

# 10. Scaling Using Queues

One important advantage of queues is that they make **scaling easier**.

Suppose a queue contains many image-processing tasks:

```text
Image Queue

Task 1
Task 2
Task 3
Task 4
Task 5
Task 6
```

The queue is growing because one server cannot process tasks fast enough.

We can add another worker:

```text
              Queue
             /     \
            ↓       ↓
        Worker 1  Worker 2
```

Now two workers can process tasks.

We can add even more workers if necessary:

```text
                 Queue
              /    |    \
             ↓     ↓     ↓
         Worker 1 Worker 2 Worker 3
```

This is one reason message queues are useful for **scalability**.

---

# 11. Handling Traffic Spikes

A traffic spike occurs when the number of requests suddenly increases for a short period.

For example:

```text
Normal:
2 requests/second

Sudden spike:
20 requests/second
```

Without a queue, many requests may result in many threads being created.

```text
Traffic Spike
      ↓
Many Requests
      ↓
Many Threads
      ↓
High Memory Usage
```

With a queue:

```text
Traffic Spike
      ↓
Messages enter Queue
      ↓
Workers process them
```

The system may become temporarily slower, but the queue acts as a **buffer**.

The requests do not necessarily overwhelm the workers immediately.

### Important

> A queue can smooth out short-term traffic spikes by allowing work to wait until processing capacity is available.

---

# 12. Monitoring the Queue

The queue can also help us understand the workload.

Suppose:

```text
Queue Size = 10
```

There may not be a serious problem.

But if:

```text
Queue Size = 10,000
```

it may indicate that the consumers cannot process tasks quickly enough.

Therefore, monitoring the queue gives us information about the system's **backlog**.

We can then decide where additional servers are needed.

```text
Image Queue is growing
          ↓
Add another Image Server
```

This allows **selective scaling** instead of adding servers everywhere.

---

# 13. Batch Processing

Another benefit of queues is **batch processing**.

Sometimes we do not need to process every message immediately.

Instead, we can collect several messages and process them together.

```text
Message 1 ─┐
Message 2 ─┤
Message 3 ─┼──→ Batch → Process Together
Message 4 ─┘
```

### Example

Suppose a game receives many score updates.

Instead of:

```text
Score 1 → Update leaderboard
Score 2 → Update leaderboard
Score 3 → Update leaderboard
```

we can collect several updates:

```text
Score 1
Score 2
Score 3
Score 4
   ↓
Process together
   ↓
Update leaderboard
```

This can be more efficient when immediate processing is unnecessary.

---

# 14. Message Broker

A **Message Broker** acts as an intermediary between different systems.

Instead of:

```text
Server A ←→ Server B
Server A ←→ Server C
Server B ←→ Server C
```

we can use:

```text
Server A
    ↓
            Message Broker
           /      |       \
          ↓       ↓        ↓
      Server B Server C Server D
```

The broker receives messages and routes them to the appropriate destination.

---

# 15. Why Is a Message Broker Useful?

The broker replaces many direct point-to-point connections with a centralized messaging mechanism.

Instead of every server needing to know how to communicate with every other server:

```text
Server
   ↓
Broker
   ↓
Destination
```

This makes the system easier to scale.

The number of connections can be reduced from approximately:

```text
O(n²)
```

to roughly:

```text
O(n)
```

because servers mainly communicate with the broker.

---

# 16. Single Point of Failure

There is an important disadvantage of a centralized Message Broker.

It can become a **single point of failure**.

This means:

> If the broker stops working, communication between the different components may stop.

```text
Server A ─┐
Server B ─┼──→ Broker ❌
Server C ─┘
```

Even if all the individual servers are working, they may not be able to exchange messages.

Therefore, the messaging system itself needs to be designed carefully.

---

# 17. Benefits of Message Queues

The lecture highlights several benefits.

## 1. Scalability

More workers can be added when the queue grows.

```text
Queue
 ↓
Worker 1
Worker 2
Worker 3
```

## 2. Handling Traffic Spikes

The queue can temporarily store incoming work.

## 3. Monitoring

The queue size provides information about the current backlog.

## 4. Batch Processing

Messages can be collected and processed together.

### Quiz Question

**What are the benefits of message queues?**

```text
A. Scalability
B. Batch processing
C. Easy monitoring
D. All of the above
```

✅ **Answer: D. All of the above**

---

# 18. Point-to-Point Messaging

The simplest messaging model is **point-to-point messaging**.

```text
Producer
    ↓
Queue
    ↓
Consumer
```

The producer puts a message into the queue.

The consumer takes the message and processes it.

### Example

```text
Web Server
    ↓
Image Processing Queue
    ↓
Image Processing Server
```

The web server is the producer.

The image-processing server is the consumer.

---

# 19. Publish/Subscribe (Pub/Sub)

Another important messaging model is **Publish/Subscribe**, commonly called **Pub/Sub**.

In this model, a publisher sends information without needing to know exactly who will consume it.

```text
             Publisher
                 ↓
              Message
                 ↓
               Broker
            /    |    \
           ↓     ↓     ↓
       Subscriber Subscriber Subscriber
```

There can be many subscribers interested in the same information.

---

# 20. Fan-Out

One important feature of Pub/Sub is **fan-out**.

Fan-out means:

> One published message can reach multiple interested subscribers.

For example:

```text
Stock Price Update
        ↓
      Broker
    /    |    \
   ↓     ↓     ↓
Fund A Fund B Fund C
```

The publisher does not need to individually send the message to Fund A, Fund B, and Fund C.

The messaging system handles the distribution.

---

# 21. Pub/Sub Example

Consider stock market updates.

A stock exchange produces:

```text
Stock A = ₹500
```

Many systems may be interested:

```text
Trading Manager
Fund Manager
Analytics System
```

Instead of the producer directly contacting each consumer, it publishes the update.

Subscribers receive the information they are interested in.

This makes the system easier to scale when the number of subscribers becomes large.

---

# 22. Publisher Does Not Need to Know Subscribers

This is one of the most important ideas in Pub/Sub.

```text
Publisher
    ↓
   Broker
  /  |  \
 ↓   ↓   ↓
 S1  S2  S3
```

The publisher does not need to maintain direct knowledge of every subscriber.

The broker maintains information about the subscribers.

### Quiz Point

> In Pub/Sub, publishers need not be aware of individual subscribers.

✅ **True**

---

# 23. Selective Subscribers and Filtering

Different subscribers may be interested in different information.

For example:

```text
Publisher
    ↓
Stock Updates
    ↓
Broker
   / \
  ↓   ↓
S1    S2

S1 → Interested in Stock A
S2 → Interested in Stock B
```

Subscribers can receive the information relevant to them.

### Quiz Point

> Publishers can broadcast messages to selective subscribers.

✅ **True**

> Message filtering can be possible on the subscriber's end.

✅ **True**

---

# 24. Message Bus

A **message bus** is another mechanism for communication between different entities.

Instead of directly connecting:

```text
Server A ─────→ Server B
```

the communication can happen through a bus:

```text
Server A
    ↓
Message Bus
    ↓
Server B
```

The bus can route the message to the appropriate destination.

The idea is similar to a physical bus carrying information between different locations.

---

# 25. APIs and Web Services

Another way for servers to communicate is through an **API or web service**.

```text
Server A
    ↓
HTTP Request
    ↓
Server B API
```

Server B exposes an endpoint, and Server A directly sends a request to that endpoint.

### Advantage

It is relatively simple to implement.

### Disadvantage

It is less resilient than a queue.

If Server B is:

- overloaded
- unavailable
- crashed

the request may fail.

There is no queue automatically storing the message for later processing.

---

# 26. Database for Messaging

A database can also technically be used to store messages.

```text
Server A
    ↓
Database
    ↓
Server B
```

However, databases are primarily designed for storing structured information.

Messaging systems are more concerned with:

```text
How quickly can messages move?
How quickly can they be processed?
```

Therefore, using a database purely as a messaging mechanism may not be the best solution.

---

# 27. AMQP

**AMQP** stands for:

> **Advanced Message Queuing Protocol**

AMQP is a **protocol/standard for messaging**.

It defines rules for things such as:

- Establishing connections
- Transferring messages
- Logical connections
- Headers
- Requests
- Responses

It is similar in the sense that HTTP and SMTP are communication protocols with defined rules.

---

# 28. RabbitMQ

**RabbitMQ** is a well-known implementation associated with AMQP.

```text
AMQP
 ↓
Protocol / Standard

RabbitMQ
 ↓
Implementation / Broker
```

RabbitMQ functions as a message broker and manages the transfer and routing of messages.

It is particularly useful for systems requiring **complex message routing**.

---

# 29. AMQP vs RabbitMQ

Do not confuse these:

```text
AMQP
→ A protocol / standard

RabbitMQ
→ An implementation / message broker
```

### Quiz Question

**A. AMQP is an acronym for Advanced Message Queuing Protocol.**

✅ True

**B. It standardizes messaging using producer, broker and consumer.**

✅ True

**C. RabbitMQ is an implementation of AMQP.**

✅ True

Therefore:

```text
Answer → A, B and C
```

---

# 30. Redis

Redis is another technology that can appear in the context of messaging.

However:

> Redis is primarily an **in-memory database**, not a message queue.

Redis mainly works as a **key-value store**.

```text
Key → Value
```

For example:

```text
"user1" → "Alice"
"user2" → "Bob"
```

---

# 31. Redis and Publish/Subscribe

Although Redis was not primarily designed as a messaging system, it can implement the **Publish/Subscribe pattern**.

```text
Publisher
    ↓
  Redis
    ↓
Subscribers
```

Redis provides channels through which publishers can publish information and subscribers can receive it.

Therefore:

```text
Redis
→ In-memory database
→ Key-value store
→ Can support Pub/Sub
```

---

# 32. Why Redis Is Fast

Redis operates primarily in memory.

```text
Application
     ↓
    RAM
```

Memory access is much faster than accessing data from disk.

Therefore, Redis can provide very high performance.

It is particularly suitable for **small messages**.

---

# 33. Redis Limitations

One important concern is persistence.

If data exists in memory and the server crashes, data can potentially be lost depending on the persistence configuration.

```text
Redis
  ↓
Memory
  ↓
Server Crash
  ↓
Potential Data Loss
```

Redis does provide persistence mechanisms, but its main strength is high-speed in-memory operation.

The lecture also notes that performance can degrade when very large amounts of information are sent through Redis.

---

# 34. Client and Server in Distributed Systems

In a distributed system, the traditional distinction between client and server is not always strict.

A system can act as both:

```text
Server
→ Receives and performs tasks

Client
→ Requests information/tasks
```

For example, a server may perform a task while also acting as a client of a message exchange.

Therefore, in distributed systems, it can be more useful to focus on **what functionality a component performs** rather than simply calling it a client or server.

---

# 35. Different Messaging Patterns

The lecture introduces several ways to implement communication:

```text
Point-to-Point
        ↓
Producer → Queue → Consumer
```

```text
Publish/Subscribe
        ↓
Publisher → Broker → Multiple Subscribers
```

```text
Message Bus
        ↓
Server → Bus → Destination
```

Other approaches include:

```text
APIs / Web Services
Databases
```

Each approach has different advantages and disadvantages.

---

# 36. When Are Message Queues Useful?

Message queues are especially useful when:

- The system is distributed.
- There are multiple servers.
- Tasks are long-running.
- Tasks are computationally intensive.
- The system needs to scale.
- Traffic can have sudden spikes.
- Work can be processed asynchronously.
- Tasks need to be queued.

For a small application, however, introducing a messaging system may be **overkill**.

A messaging system is another service that needs to be:

```text
Installed
Configured
Monitored
Maintained
```

So it should be used when it actually solves a problem.

---

# 37. Overall Architecture

A typical distributed application using a message queue can look like:

```text
                    Client
                       |
                       ↓
                 Web Server
                       |
                       ↓
                Message Queue
                       |
                       ↓
                 Task Worker
                       |
                       ↓
                Long-Running Task
```

With multiple workers:

```text
                    Web Server
                         |
                         ↓
                  Message Queue
                  /     |      \
                 ↓      ↓       ↓
             Worker 1 Worker 2 Worker 3
                 |      |       |
                 ↓      ↓       ↓
              Task A  Task B  Task C
```

---

# 38. Message Queue vs Pub/Sub

| Message Queue | Pub/Sub |
|---|---|
| Producer sends message to a queue | Publisher publishes information |
| Consumer receives/processes message | Multiple subscribers can receive information |
| Often used for task processing | Often used for broadcasting information |
| Producer → Queue → Consumer | Publisher → Broker → Subscribers |
| Useful for background tasks | Useful for fan-out |

---

# 39. Important Quiz Traps

### Trap 1

> Message queues use LIFO.

❌ False

The lecture discusses **FIFO** ordering.

---

### Trap 2

> Sending a message and processing the message must happen synchronously.

❌ False

Messaging can decouple sending from processing and support asynchronous communication.

---

### Trap 3

> A message queue cannot help with scalability.

❌ False

Queues make it easier to add workers when workload increases.

---

### Trap 4

> Pub/Sub means there can only be one consumer.

❌ False

Multiple subscribers can receive published information.

---

### Trap 5

> The publisher must know every subscriber.

❌ False

One advantage of Pub/Sub is that the publisher does not need to know the individual subscribers.

---

### Trap 6

> Redis is primarily a message queue.

❌ False

Redis is primarily an **in-memory database/key-value store**, although it can support messaging patterns such as Pub/Sub.

---

### Trap 7

> AMQP and RabbitMQ are the same thing.

❌ False

```text
AMQP → Protocol
RabbitMQ → Implementation/Broker
```

---

# 40. Quiz Answers

## Question 1

**Which of the following hold true for messaging queues?**

```text
A. Last-in-first-out
B. Sending is decoupled from processing
C. Communication is synchronous
D. None
```

### Answer

**B**

Reason:

- A ❌ FIFO is the ordering discussed.
- B ✅ Sending and processing are decoupled.
- C ❌ Messaging supports asynchronous communication.
- D ❌ B is correct.

---

## Question 2

**What are the benefits of message queues?**

```text
A. Scalability
B. Batch processing
C. Easy monitoring
D. All of the above
```

### Answer

**D. All of the above**

---

## Question 3

**Which are true regarding Pub/Sub messaging?**

```text
A. Also known as Publish/Subscribe
B. Publishers can broadcast to selective subscribers
C. Filtering can be done by subscribers
D. Publishers need not know subscribers
```

### Answer

**A, B, C and D**

---

## Question 4

**Which statements about AMQP are true?**

```text
A. AMQP = Advanced Message Queuing Protocol
B. It standardizes messaging
C. RabbitMQ is an implementation of AMQP
D. None of the above
```

### Answer

**A, B and C**

---

# 41. Final Revision Sheet

## Message Queue

```text
Producer
   ↓
Queue
   ↓
Consumer
```

Main purpose:

> **Decouple sending a message from processing it.**

---

## FIFO

```text
First In → First Out
```

The first message entering the queue is processed first.

---

## Asynchronous Communication

```text
Send Message
     ↓
Continue
```

The sender does not necessarily wait for processing to finish.

---

## Scalability

```text
Queue grows
    ↓
Add workers
    ↓
More processing capacity
```

---

## Traffic Spikes

```text
Sudden Requests
      ↓
Queue stores work
      ↓
Workers process gradually
```

---

## Batch Processing

```text
Many Messages
      ↓
Collect
      ↓
Process Together
```

---

## Message Broker

```text
Server A ─┐
Server B ─┼→ Broker → Destination
Server C ─┘
```

Acts as an intermediary and routes messages.

---

## Pub/Sub

```text
Publisher
    ↓
 Broker
 /  |  \
↓   ↓   ↓
S1  S2  S3
```

One publisher can reach multiple subscribers.

---

## AMQP

```text
AMQP
↓
Advanced Message Queuing Protocol
↓
Protocol / Standard
```

---

## RabbitMQ

```text
RabbitMQ
↓
Message Broker / Implementation
↓
Supports AMQP
```

---

## Redis

```text
Redis
↓
In-memory key-value database
↓
Can support Pub/Sub
```

It is **not primarily a message queue**.

---

# 42. Most Important Concepts for the Quiz

If you are short on revision time, make sure you understand these:

1. **Why point-to-point communication does not scale well**
2. **Message Queue**
3. **Producer and Consumer**
4. **Decoupling sending from processing**
5. **Asynchronous communication**
6. **FIFO**
7. **Scalability**
8. **Handling traffic spikes**
9. **Monitoring queue backlog**
10. **Batch processing**
11. **Message Broker**
12. **Single point of failure**
13. **Point-to-point vs Pub/Sub**
14. **Fan-out**
15. **Publisher does not need to know subscribers**
16. **AMQP vs RabbitMQ**
17. **Redis vs a dedicated message queue**
