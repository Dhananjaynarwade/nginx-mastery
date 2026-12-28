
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
