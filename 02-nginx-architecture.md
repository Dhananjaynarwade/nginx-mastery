
# 🏗️ **Section 2 · NGINX Architecture.**

-The master manages the workers. The workers handle requests from users.

## 1.Think of a restaurant.
| NGINX | Restaurant | What it does |
| --- | --- | --- |
| Master process | Manager | Reads the rules and starts the workers. |
| Worker process | Waiter | Takes requests and sends back responses. |
| Backend application | Kitchen | Prepares data, such as a list of courses. |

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
2. NGINX – Event-Driven Architecture
 NGINX uses worker processes that can handle multiple connections simultaneously using an event loop.
•	A worker receives multiple requests.
•	While one request is waiting for data, it handles another.
•	When data is ready, it resumes the previous request.
Real-life example: One waiter takes orders from multiple customers while their food is being prepared.
 
Feature	Apache	NGINX
Architecture	Process, thread or event-based	Event-driven
Memory usage	Generally higher under heavy traffic	Generally lower
Static content	Good	Highly efficient
Dynamic content	Can process through modules	Forwards to backend servers
Reverse proxy	Supported	Supported
Load balancing	Supported	Supported
Best suited for	Flexible website hosting	High traffic and modern applications
