
# 🏗️ **Section 2 · NGINX Architecture.**
<img width="1830" height="2040" alt="image" src="https://github.com/user-attachments/assets/c92fdf2e-6e63-43f8-9cb4-40a67bf0f9e8" />

# Why Nginx Is So Fast (Architecture)

Traditional web servers (like older versions of Apache) create a new thread or process for every single user connection, which quickly eats up RAM when traffic spikes. Nginx uses an event-driven, asynchronous, non-blocking architecture:
- Master Process. One main process reads your configuration files (usually located in /etc/nginx/nginx.conf), binds to ports (like 80 and 443), and manages the worker processes.
- Worker Processes. Typically set to one per CPU core, each worker handles thousands of concurrent connections inside a single thread using an event loop. If one request is waiting on a database or disk read, the worker immediately moves on to serve other users instead of sitting idle

## 🔄 How Does the Event Loop Work?

The event loop allows a single NGINX worker to handle
multiple connections efficiently.

- Receives incoming requests.
- Checks which tasks are ready.
- Handles other requests while waiting for data.
- Returns responses when data becomes available.


## 🌐 Real-World Example — ChaiLearn Application

![NGINX Event Loop](./images/nginx-event-loop.png)

While User A waits for the course list from the backend,
the same NGINX worker serves the website logo to User B.

This is called **event-driven, non-blocking architecture**.
Let's understand this using your ChaiLearn application.


# Imagine two users visiting your website at the same time.
- 👤 User A wants to see the available courses.
- 👤 User B wants to load the website logo.
- 🟢 NGINX Worker handles both requests.
- 🖥️ Backend fetches courses from the database.


## Step-by-step explanation

| Step | What happens |
|---|---|
| 1️⃣ | User A requests the course list. |
| 2️⃣ | NGINX asks the backend to fetch courses. It takes 5 seconds. |
| 3️⃣ | Meanwhile, User B requests the website logo. |
| 4️⃣ | NGINX immediately sends the logo from its local files. |
| 5️⃣ | After 5 seconds, the backend returns the course list. |
| 6️⃣ | NGINX sends the course list to User A. |



### Why is this important?
Imagine if NGINX had to wait for User A's request to finish before serving User B.
| Time | Blocking worker | Event-driven worker |
|---|---|---|
| 0 sec | Receives User A's request | Receives User A's request |
| 1 sec | Waiting for backend | Receives User B's request |
| 2 sec | Still waiting | User B receives logo ✅ |
| 3 sec | Still waiting | Available for other requests |
| 4 sec | Still waiting | Available for other requests |
| 5 sec | User A receives courses ✅ | User A receives courses ✅ |
| 6 sec | User B receives logo ✅ | Both already served ✅ |


Timings are illustrative.
What is the Event Loop?
The event loop checks which requests are ready for processing and handles them.

Remember: While one request is waiting, the same NGINX worker can serve other requests.

This is called ***event-driven***, non-blocking architecture.

- The master manages the workers. The workers handle requests from users.

## 1. Think of a restaurant.
| NGINX | Restaurant | What it does |
| --- | --- | --- |
| Master process | Manager | Reads the rules and starts the workers. |
| Worker process | Waiter | Takes requests and sends back responses. |
| Backend application | Kitchen | Prepares data, such as a list of courses. |
| **Event loop** | Waiter's routine| Runs inside each worker and handles ready network events and timers. |

### A process is a running program. NGINX usually has one master process and one or more worker processes.
-------------------------------------------------------------------------------------------------------
## 2. How can one worker help many users?
A waiter takes your order and gives it to the kitchen. While your food is cooking, the waiter serves another customer.

- An NGINX worker can do the same thing.
- Apache HTTPD – Thread-Based Architecture.
- HTTPD means Hypertext Transfer Protocol Daemon.
- It is the Apache web server program.
- In a traditional thread-based architecture, each active request is handled by a separate thread.
###
-	1 request → 1 thread
- 10 requests → 10 threads
- 100 requests → 100 threads (if available)
- More active threads generally require more memory.

###

Real-life example:
- A restaurant where each waiter serves one customer at a time.
  
#  NGINX – Event-Driven Architecture
 NGINX uses worker processes that can handle multiple connections simultaneously using an event loop.
- A worker receives multiple requests.
- While one request is waiting for data, it handles another.
- 	When data is ready, it resumes the previous request.
## Real-life example: One waiter takes orders from multiple customers while their food is being prepared.
 
## Feature	Apache	NGINX
- Architecture	Process, thread or event-based	Event-driven Memory usage	Generally higher under heavy traffic	Generally lower Static content	Good	Highly efficient
- Dynamic content	Can process through modules	Forwards to backend servers
- Reverse proxy	Supported	Supported
- Load balancing	Supported	Supported
- Best suited for	Flexible website hosting	High traffic and modern applications

# Thread-based vs event-driven
- A thread is a part of a running program that does work.

| Traditional blocking threads | NGINX event loop |
| --- | --- |
| A thread can stay busy waiting for the backend. | The worker can help another user while it waits. |
| Another available thread can handle the next request. | The same worker can handle the next request. |


## Apache supports several ways to handle connections, including an event-based option.
