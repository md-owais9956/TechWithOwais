---
title: "VADERIS : VADER'S REDIS"
description: "A blogging break, a questionable amount of C++, and one database later."
pubDate: "2026-12-12"
heroImage: "../../assets/VADERIS.png"
---

# A blogging break, a questionable amount of C++, and one database later.

Remember my last blog, where I talked about my Winter Arc, DSA, gym, academics, and becoming a better version of myself?

Well, the Winter Arc took an unexpected turn.

I disappeared from blogging for a while. Not because I had achieved enlightenment, mastered DSA, or finally figured out what I was doing with my life.

I was building things.

And by building things, I mean spending hours debugging code, questioning my design decisions, and occasionally wondering why I voluntarily chose Computer Science.

One of those projects was [VADERIS](https://github.com/md-owais9956/Vaderis)

And no, it isn't another CRUD application with a beautiful landing page, a login button, and absolutely nothing happening underneath.

This time, I wanted to understand what happens underneath.

---

## So, What Exactly Is Vaderis?

Vaderis is a Redis-inspired, in-memory key-value database written in C++17.

In simpler terms, it is a server that stores data in memory and allows clients to communicate with it over a TCP connection using the RESP2 protocol.

You can connect to it, send commands, store values, retrieve them, delete them, and perform several other database operations.

Think of it as my attempt to understand how systems like Redis work by building a smaller version myself.

**The basic idea is simple:**

```text
Client  ───── TCP Connection ─────>  Vaderis Server
                                      |
                                      v
                                  RESP Parser
                                      |
                                      v
                                Command Dispatcher
                                      |
                                      v
                                  Storage Engine
                                      |
                                      v
                                  Response
```

Of course, the diagram looks peaceful.

The actual development process was considerably less peaceful.

---

## Why Build Another Database?

Fair question.

There are already excellent databases available. Redis exists. PostgreSQL exists. MongoDB exists. The internet is not exactly suffering from a shortage of databases.

So why build another one?

Because using something and understanding how it works internally are two very different things.

I had been working with C++, data structures, algorithms, and networking concepts. I wanted a project that forced me to connect those concepts rather than simply solve another problem and collect another green tick on LeetCode.

I wanted to understand:

- How does a server communicate with multiple clients?
- How does a database parse incoming commands?
- How are different data types stored internally?
- How does key expiration actually work?
- How do concurrent clients access shared data safely?
- How can data survive after the server shuts down?

Basically, I wanted to stop treating databases as magical boxes.

So I decided to build one.

Apparently, asking questions is expensive. Especially when you decide to answer them with C++.

---

## The Technology Behind It

I kept the technology stack relatively focused.

- **C++17:** Core implementation and database logic.
- **CMake:** Build system and project configuration.
- **TCP Sockets:** Client-server communication.
- **RESP2:** Redis Serialization Protocol version 2.
- **Winsock2:** Windows networking support.
- **POSIX Sockets:** Linux networking support.
- **Python:** Integration testing and client-side testing.
- **Docker:** Containerized deployment.
- **GitHub Actions:** Automated build and testing workflows.

I developed it across Windows and Linux using VS Code and WSL2.

The goal wasn't to use every technology I could find. The goal was to understand the system itself.

---

## 1. Networking: Giving the Database a Way to Talk

A database sitting inside an executable is interesting.

A database that can communicate with external clients is considerably more interesting.

Vaderis uses a TCP client-server architecture.

The server creates a socket, binds it to an address and port, starts listening for connections, and accepts incoming clients.

By default, it listens on:

```text
127.0.0.1:6379
```

Yes, port 6379. I wasn't going to fight Redis on its own territory by choosing a completely different port.

Vaderis uses a thread-per-connection model, where each client connection is handled by its own worker thread.

This made the initial architecture relatively straightforward to understand and implement.

But it also introduced an important challenge: multiple clients could access the same database simultaneously.

And that is where things started getting interesting.

---

## 2. RESP2: Teaching the Server to Understand Commands

Clients and servers need a common language.

Vaderis uses RESP2, the protocol commonly associated with Redis.

Instead of sending random strings and hoping the server understands them, commands are encoded into a structured format.

For example:

```text
SET name Owais
```

Can be represented as:

```text
*3\r\n
$3\r\nSET\r\n
$4\r\nname\r\n
$5\r\nOwais\r\n
```

The server parses this input, identifies the command, extracts its arguments, and passes it to the appropriate handler.

One important detail is that TCP doesn't guarantee that a complete command arrives in one read operation.

A command can arrive in fragments. Multiple commands can also arrive together.

So the parser needed to handle:

- Fragmented TCP input.
- Multiple commands in a single read.
- Pipelined requests.
- Binary data.
- Invalid or malformed input.
- Request-size limits.

I also implemented support for inline commands such as:

```text
PING
```

The parser is streaming and resumable, meaning it can retain incomplete input and continue parsing when more data arrives.

Because apparently, even receiving a sentence requires patience.

---

## 3. The Storage Engine: Where the Actual Data Lives

The heart of Vaderis is its in-memory storage engine.

The keyspace is built around:

```cpp
std::unordered_map<std::string, Entry>
```

Each key maps to an entry containing its value and associated metadata.

Instead of storing everything as a string, Vaderis supports multiple data structures using C++'s `std::variant`.

The supported types include:

- Strings, using `std::string`.
- Lists, using `std::deque<std::string>`.
- Sets, using `std::unordered_set<std::string>`.
- Hashes, using `std::unordered_map<std::string, std::string>`.

This allowed me to implement different operations depending on the type of value stored against a key.

For example:

```text
SET username Owais
GET username

LPUSH tasks coding debugging sleeping
LRANGE tasks 0 -1

SADD skills C++ Python Networking
SMEMBERS skills

HSET user name Owais
HGET user name
```

The storage engine also handles type validation.

Trying to perform an operation on an incompatible data type produces an appropriate error rather than silently doing something unexpected.

A small detail, perhaps. But small details are usually where bugs rent apartments and refuse to leave.

---

## 4. Expiration: Because Data Should Know When to Leave

One of the interesting features I implemented was key expiration.

For example:

```text
SET session active EX 60
TTL session
```

This stores a key with a 60-second expiration time.

Vaderis maintains expiration deadlines using an ordered index.

It uses two mechanisms:

**Lazy expiration:** When a key is accessed, the database checks whether it has expired. If it has, the key is removed.

**Active expiration:** A background sweeper periodically checks for expired keys and removes them.

The sweeper runs at a configurable interval, 100 milliseconds by default.

This was a good exercise in understanding time management inside a database.

Unlike my academic schedule, the database actually has a mechanism to deal with expired things.

---

## 5. Persistence: Remembering Things After Shutdown

An in-memory database has one obvious problem.

Turn it off, and your data disappears.

That is not exactly ideal.

So I implemented snapshot-based persistence.

Vaderis can save its database state to a binary snapshot file named:

```text
vaderis.vdb
```

The snapshot system includes:

- A custom binary format.
- CRC-32 checksums.
- Temporary-file writing.
- Flush and filesystem synchronization.
- Atomic file replacement.
- Snapshot validation during startup.

Snapshots can be triggered manually using `SAVE`, periodically when configured conditions are met, or during graceful shutdown.

The server validates a snapshot before loading it.

If the snapshot is corrupt or truncated, Vaderis refuses to start rather than loading potentially damaged data.

There is an important limitation: this is snapshot-based persistence, not an append-only log.

Writes made after the last successful snapshot can be lost if the process crashes unexpectedly.

It is a useful persistence mechanism for this project, but there is still plenty of room for improvement.

---

## 6. Concurrency: When Multiple Clients Want Everything at Once

Handling one client is relatively easy.

Handling multiple clients that modify the same database is a different story.

Imagine two clients trying to update the same data simultaneously.

Without proper synchronization, things can go wrong very quickly.

Vaderis uses mutex-based synchronization to protect shared database state.

I also experimented with `std::shared_mutex`.

The idea was attractive: allow multiple readers to access data simultaneously while writers get exclusive access.

But in my mixed-workload benchmarks, it performed worse than a regular `std::mutex`.

The reason was related to contention and writer behavior in that workload.

So I kept the simpler mutex-based approach.

This was one of those moments where theory suggested one thing, benchmarking suggested another, and I had to accept that the CPU does not care about my enthusiasm.

---

## 7. 54 Commands. Because Apparently, PING Wasn't Enough.

Vaderis currently supports 54 commands across different categories.

Some of them include:

**String operations**

`SET`, `GET`, `MSET`, `MGET`, `APPEND`, `STRLEN`, `INCR`, `DECR`, `INCRBY`, `DECRBY`, and more.

**Key and expiration operations**

`DEL`, `EXISTS`, `KEYS`, `TYPE`, `EXPIRE`, `PEXPIRE`, `TTL`, `PTTL`, and `PERSIST`.

**List operations**

`LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LLEN`, `LRANGE`, `LINDEX`, and `LSET`.

**Set operations**

`SADD`, `SREM`, `SMEMBERS`, `SISMEMBER`, and `SCARD`.

**Hash operations**

`HSET`, `HGET`, `HDEL`, `HEXISTS`, `HGETALL`, `HLEN`, `HKEYS`, and `HVALS`.

**Server and connection operations**

`PING`, `ECHO`, `AUTH`, `SELECT`, `DBSIZE`, `FLUSHDB`, `FLUSHALL`, `INFO`, `SAVE`, `LASTSAVE`, `SHUTDOWN`, and `QUIT`.

The command dispatcher routes commands to their respective handlers and validates their arguments.

Command names are case-insensitive, and errors follow Redis-like conventions.

I started with basic commands.

Then one feature led to another.

And another.

At some point, I realised I was no longer building a tiny key-value store.

I was maintaining a growing list of reasons to open VS Code again.

---

## 8. Testing: Trust Issues, but Make Them Engineering

Writing code is one thing.

Trusting that it works is another.

I didn't want Vaderis to be a project that worked only when I ran three commands manually and avoided touching anything else.

So I built a testing setup around it.

The project currently includes:

- **73 C++ unit tests**
- **47 Python integration tests**
- A smoke-test script with **91 checks**

The tests cover protocol parsing, fragmented requests, pipelining, binary data, malformed input, expiration, concurrency, command behaviour, persistence, corrupted snapshots, and actual TCP communication.

I also tested scenarios involving multiple simultaneous clients, large values, connection limits, server restarts, and authentication.

For concurrency testing, I included workloads involving multiple writer threads and simultaneous client connections.

The project has also been tested with sanitizers, including AddressSanitizer, UndefinedBehaviorSanitizer, and ThreadSanitizer.

Because finding a bug after deployment is exciting only if you enjoy unnecessary character development.

---

## 9. Docker, Linux, Windows, and the CI Pipeline

I wanted Vaderis to be more than something that worked on my laptop.

So I added Docker support, health checks, persistent storage configuration, and automated workflows.

The project supports:

- Native Windows builds.
- Linux builds.
- Docker-based deployment.
- Automated testing through GitHub Actions.

The Linux development and testing environment uses WSL2 with Ubuntu.

Windows support uses Winsock2, while Linux uses POSIX sockets.

The GitHub Actions workflow includes build and testing jobs for Linux, sanitizers, Windows, and Docker.

There is still room to improve the pipeline, but getting the project to build and run across different environments was an important step.

---

## 10. A Little Benchmarking: Numbers Are Fun Until You Have to Explain Them

I also added a benchmark executable and a benchmarking script.

The benchmark measures throughput and latency for different workloads, including:

- SET
- GET
- DEL
- MIXED (80% reads, 20% writes)

On my WSL2 Ubuntu environment, using an Intel Core i5-12500H, the measured throughput with 50 clients was approximately:

| Operation | Throughput |
|---|---:|
| SET | 474,637 ops/sec |
| GET | 405,979 ops/sec |
| DEL | 343,227 ops/sec |
| MIXED | 439,317 ops/sec |

These are local benchmark results using a non-pipelined request/response workload, with persistence disabled.

They are useful for understanding how Vaderis performs under this particular setup.

They are not a claim that Vaderis is faster than Redis.

Let's not get carried away. I built a database, not a reason for Redis to update its résumé.

---

## What I Learned Building Vaderis

The most valuable part of this project wasn't the number of commands or the benchmark results.

It was understanding how many different concepts come together to make something that looks simple from the outside.

I got practical experience with:

- TCP socket programming.
- Client-server architecture.
- Protocol parsing and serialization.
- C++ data structures and memory management.
- Multithreading and synchronization.
- Database storage and expiration.
- Binary file formats and persistence.
- Automated testing and debugging.
- Cross-platform development.
- Docker and CI workflows.

I also learned that implementing a feature is only one part of engineering.

You need to think about invalid input, unexpected connections, concurrency, corrupted files, resource limits, and failure scenarios.

The happy path is easy.

It is everything else that makes you question your career choices.

---

## What Vaderis Still Doesn't Have

Despite the progress, Vaderis is not a complete Redis replacement.

There are several features I haven't implemented yet:

- RESP3 support.
- Transactions (`MULTI` / `EXEC`).
- Pub/Sub.
- Lua scripting.
- Sorted sets.
- Streams.
- Replication and clustering.
- Append-only file persistence.
- TLS.
- Advanced memory eviction policies.
- Event-driven networking using epoll or IOCP.

Some of these are planned improvements.

Others are reminders that software development is an endless cycle of adding features and discovering three more things you could have done better.

---

## What's Next?

I want to continue improving Vaderis.

Some of the areas I am interested in exploring next include event-driven networking, append-only logging, sorted sets, better monitoring, and additional database features.

More importantly, I want to keep building projects that force me to understand systems at a deeper level.

Not every project needs to become a startup.

Sometimes building something simply because you want to understand how it works is a good enough reason.

Although, it would be nice if the bugs agreed with that philosophy.

---

## Final Thoughts

Vaderis started as an attempt to understand how an in-memory database works internally.

It turned into a much larger exercise involving networking, protocols, storage engines, concurrency, persistence, testing, and deployment.

There were plenty of moments when I could have chosen a simpler project.

But where is the fun in building something that doesn't occasionally make you reconsider your life decisions?

I started this project to learn, and that remains its biggest achievement.

This is still a work in progress, and there is a lot more I want to explore.

For now, Vaderis is one more reminder that the best way to understand how something works is sometimes to build a smaller version yourself.

Just make sure you have enough patience.

And perhaps a little more free time than I did.

---

## Project Details

**Project:** Vaderis  
**Language:** C++17  
**Category:** Systems Programming / Database Internals  
**License:** MIT

- **GitHub:** https://github.com/md-owais9956/Vaderis
- **Tech With Owais:** https://techwithowais.co.in/

The source code, implementation details, build instructions, and supported commands are available in the repository.

*Built to explore database internals, networking, and systems programming one feature at a time.*

**Until the next project. Hopefully, this one won't involve debugging an entire protocol.**

## The Other Imperial Projects

And Vaderis wasn't the only thing happening behind the scenes.

While the Empire was busy building its database, a few other projects were taking shape too.

[VADOS](https://github.com/md-owais9956/vados) — an attempt to explore the world of operating systems by building one from the ground up.

[NetScope](https://github.com/md-owais9956/netscope)— another systems-oriented project exploring network monitoring and analysis.

These projects have their own stories, technical decisions, challenges, and probably their own collection of bugs.

But I'll save those stories for another day.

I'll be breaking down each project in detail in upcoming blogs, covering what inspired them, how they work, the technologies behind them, and what I learned along the way.

One project at a time. The Empire has a content pipeline now.