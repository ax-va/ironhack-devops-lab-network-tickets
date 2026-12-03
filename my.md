### Part 0

```console
$ sudo ./setup.sh
Gateway listening on port 8080. Try:  curl http://orders.clippy.test:8080
orders: hello from the orders service
```

```console
$ cat /etc/clippy-lab/routes.conf
# host = which backend answers, and how long the gateway waits for it
[orders.clippy.test]
upstream = 127.0.0.1:9101

[blog.clippy.test]
upstream = 127.0.0.1:9112

[reports.clippy.test]
upstream = 127.0.0.1:9103
timeout = 2

[admin.clippy.test]
upstream = 127.0.0.2:9104

[shop.clippy.test]
upstream = 127.0.0.1:9105
```

### Part 1: Before the tickets: learn what "healthy" looks like

```console
$ getent hosts orders.clippy.test
127.0.0.1       orders.clippy.test
```

```console
$ curl -v http://orders.clippy.test:8080
* Host orders.clippy.test:8080 was resolved.
* IPv6: (none)
* IPv4: 127.0.0.1
*   Trying 127.0.0.1:8080...
* Established connection to orders.clippy.test (127.0.0.1 port 8080) from 127.0.0.1 port 50810 
* using HTTP/1.x
> GET / HTTP/1.1
> Host: orders.clippy.test:8080
> User-Agent: curl/8.18.0
> Accept: */*
> 
* Request completely sent off
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Server: BaseHTTP/0.6 Python/3.14.4
< Date: Wed, 02 Dec 2026 16:26:41 GMT
< Content-Type: text/plain
< Content-Length: 38
< 
orders: hello from the orders service
* shutting down connection #0
```

->

```
TCP Connection
ESTABLISHED

Source IP: 127.0.0.1
Source Port: 50810
Destination IP: 127.0.0.1
Destination Port: 8080
```
->

```
- curl
  - Connected Socket:
    - Local Address: 127.0.0.1:50810
    - Remote Address: 127.0.0.1:8080

- Gateway
  - Listening Socket:
    - Local Address: 127.0.0.1:8080

  - Connected Socket 1:
    - Local Address: 127.0.0.1:8080
    - Remote Address: 127.0.0.1:50810

  - Connected Socket 2:
    - Local Address: 127.0.0.1:Ethemeral Port
    - Remote Address: 127.0.0.1:9101

- Orders Backend:
  - Connected Socket:
    - Local Address: 127.0.0.1:9101
    - Remote Address: 127.0.0.1:Ethemeral Port
```

```console
$ curl http://127.0.0.1:8080
gateway: no route for host '127.0.0.1'
```

#### List listening ports

The `ss` (Socket Statistics) command retrieves information 
about actual network sockets from the Linux kernel via Netlink. 
It does not read application configuration files.

In troubleshooting, `ss -ltnp` helps identify 
which TCP ports are actually listening 
and which processes own the corresponding sockets.

Comparing the configured state with the actual state 
helps identify configuration errors, 
such as an incorrect upstream port.

```console
$ sudo ss -ltnp
[sudo: authenticate] Password:       
State             Recv-Q            Send-Q                       Local Address:Port                          Peer Address:Port            Process                                                                                                                                   
LISTEN            0                 5                                  0.0.0.0:8080                               0.0.0.0:*                users:(("python3",pid=21172,fd=3))                                                                                                       
...                                                                                                
LISTEN            0                 5                                127.0.0.1:9104                               0.0.0.0:*                users:(("python3",pid=21170,fd=3))                                                                                                       
...          
LISTEN            0                 5                                  0.0.0.0:9101                               0.0.0.0:*                users:(("python3",pid=21167,fd=3))                                                                                                       
LISTEN            0                 5                                  0.0.0.0:9103                               0.0.0.0:*                users:(("python3",pid=21169,fd=3))                                                                                                       
LISTEN            0                 5                                  0.0.0.0:9102                               0.0.0.0:*                users:(("python3",pid=21168,fd=3))                                                                                                       
LISTEN            0                 5                                  0.0.0.0:9105                               0.0.0.0:*                users:(("python3",pid=21171,fd=3))                                                                                                       
...
```

```console
$ cat /tmp/clippy-lab/gateway.log
17:11:24 200 orders.clippy.test -> 127.0.0.1:9101
17:26:41 200 orders.clippy.test -> 127.0.0.1:9101
17:39:52 404 unknown host '127.0.0.1'
```

#### Think

Q: What would happen if two websites shared one IP address and one port, 
and the server did not look at the Host header?

A: The server would not be able to distinguish between the two websites 
because they share the same IP address and port. 
It needs the Host header to determine which website the client is requesting.

### Part 2: The four tickets

#### Dara: "shop link is dead"

```console
$ curl -v http://shop.clippy.test:8080
* Could not resolve host: shop.clippy.test
* Store negative name resolve for shop.clippy.test:8080
* shutting down connection #0
curl: (6) Could not resolve host: shop.clippy.test
```

```console
$ getent hosts shop.clippy.test
getent hosts orders.clippy.test
127.0.0.1       orders.clippy.test
```

```console
$ cat /etc/hosts
...
# clippy-lab begin
127.0.0.1 orders.clippy.test
127.0.0.1 blog.clippy.test
127.0.0.1 reports.clippy.test
127.0.0.1 admin.clippy.test
# clippy-lab end
```

```console
$ sudo nano /etc/hosts
```

Add `127.0.0.1 shop.clippy.test`.

```console
$ getent hosts shop.clippy.test
127.0.0.1       shop.clippy.test
```

```console
$ curl -v http://shop.clippy.test:8080
* Host shop.clippy.test:8080 was resolved.
* IPv6: (none)
* IPv4: 127.0.0.1
*   Trying 127.0.0.1:8080...
* Established connection to shop.clippy.test (127.0.0.1 port 8080) from 127.0.0.1 port 44846 
* using HTTP/1.x
> GET / HTTP/1.1
> Host: shop.clippy.test:8080
> User-Agent: curl/8.18.0
> Accept: */*
> 
* Request completely sent off
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Server: BaseHTTP/0.6 Python/3.14.4
< Date: Wed, 02 Dec 2026 19:27:23 GMT
< Content-Type: text/plain
< Content-Length: 34
< 
shop: hello from the shop service
* shutting down connection #0
```

#### Ben: "the blog says bad gateway"

```console
$ curl http://blog.clippy.test:8080
gateway: could not reach upstream 127.0.0.1:9112 ([Errno 111] Connection refused)
```

```console
$ sudo ss -ltnp
State                Recv-Q               Send-Q                               Local Address:Port                                Peer Address:Port               Process                                                                                                                                                          
LISTEN               0                    5                                          0.0.0.0:8080                                     0.0.0.0:*                   users:(("python3",pid=21172,fd=3))                                                                                                                              
...
LISTEN               0                    5                                        127.0.0.1:9104                                     0.0.0.0:*                   users:(("python3",pid=21170,fd=3))                                                                                                                              
...                                 
LISTEN               0                    5                                          0.0.0.0:9101                                     0.0.0.0:*                   users:(("python3",pid=21167,fd=3))                                                                                                                              
LISTEN               0                    5                                          0.0.0.0:9103                                     0.0.0.0:*                   users:(("python3",pid=21169,fd=3))                                                                                                                              
LISTEN               0                    5                                          0.0.0.0:9102                                     0.0.0.0:*                   users:(("python3",pid=21168,fd=3))                                                                                                                              
LISTEN               0                    5                                          0.0.0.0:9105                                     0.0.0.0:*                   users:(("python3",pid=21171,fd=3))                                                                                                                              
... 
```

```console
$ cat /etc/clippy-lab/routes.conf
# host = which backend answers, and how long the gateway waits for it
[orders.clippy.test]
upstream = 127.0.0.1:9101

[blog.clippy.test]
upstream = 127.0.0.1:9112

[reports.clippy.test]
upstream = 127.0.0.1:9103
timeout = 2

[admin.clippy.test]
upstream = 127.0.0.2:9104

[shop.clippy.test]
upstream = 127.0.0.1:9105
```

```console
$ curl http://127.0.0.1:9102
blog: hello from the blog service
```

```console
sudo nano /etc/clippy-lab/routes.conf
```

Change 9112 to 9102.

```console
$ curl -v http://blog.clippy.test:8080
* Host blog.clippy.test:8080 was resolved.
* IPv6: (none)
* IPv4: 127.0.0.1
*   Trying 127.0.0.1:8080...
* Established connection to blog.clippy.test (127.0.0.1 port 8080) from 127.0.0.1 port 48512 
* using HTTP/1.x
> GET / HTTP/1.1
> Host: blog.clippy.test:8080
> User-Agent: curl/8.18.0
> Accept: */*
> 
* Request completely sent off
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Server: BaseHTTP/0.6 Python/3.14.4
< Date: Wed, 02 Dec 2026 19:51:31 GMT
< Content-Type: text/plain
< Content-Length: 34
< 
blog: hello from the blog service
* shutting down connection #0
```

```console
$ tail -n 1 /tmp/clippy-lab/gateway.log
20:51:31 200 blog.clippy.test -> 127.0.0.1:9102
```

#### Lucia: "reports takes forever and then dies"

```console
$ time curl -s -o /dev/null -w '%{http_code}\n' http://reports.clippy.test:8080
504

real    0m2.029s
user    0m0.010s
sys     0m0.013s
```

```console
$ time curl -s http://127.0.0.1:9103
reports: hello from the reports service

real    0m4.019s
user    0m0.009s
sys     0m0.009s
```

```console
$ grep -F -A3 'reports.clippy.test' /etc/clippy-lab/routes.conf
[reports.clippy.test]
upstream = 127.0.0.1:9103
timeout = 2
```

Quick Fix: Change the timeout to 6 seconds

```console
$ sudo nano /etc/clippy-lab/routes.conf
```

```console
$ time curl -s -o /dev/null -w '%{http_code}\n' http://reports.clippy.test:8080
200

real    0m4.024s
user    0m0.012s
sys     0m0.008s
```

#### Tomas: "admin unreachable, works on my machine"

```console
$ curl http://admin.clippy.test:8080
gateway: could not reach upstream 127.0.0.2:9104 ([Errno 111] Connection refused)
```

```console
$ sudo ss -ltnp 'sport = :9104'
State             Recv-Q            Send-Q                       Local Address:Port                       Peer Address:Port            Process                                       
LISTEN            0                 5                                127.0.0.1:9104                            0.0.0.0:*                users:(("python3",pid=5603,fd=3))
```

```console
$ grep -F -A3 'admin.clippy.test' /etc/clippy-lab/routes.conf
[admin.clippy.test]
upstream = 127.0.0.2:9104

[shop.clippy.test]
```

```console
$ curl http://127.0.0.1:9101
curl http://127.0.0.2:9101

curl http://127.0.0.1:9104
curl http://127.0.0.2:9104
orders: hello from the orders service
orders: hello from the orders service
admin: hello from the admin service
curl: (7) Failed to connect to 127.0.0.2 port 9104 after 0 ms: Could not connect to server
```

Change to 127.0.0.1

```console
sudo nano /etc/clippy-lab/routes.conf
```

```console
$ curl -v http://admin.clippy.test:8080
* Host admin.clippy.test:8080 was resolved.
* IPv6: (none)
* IPv4: 127.0.0.1
*   Trying 127.0.0.1:8080...
* Established connection to admin.clippy.test (127.0.0.1 port 8080) from 127.0.0.1 port 50976 
* using HTTP/1.x
> GET / HTTP/1.1
> Host: admin.clippy.test:8080
> User-Agent: curl/8.18.0
> Accept: */*
> 
* Request completely sent off
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Server: BaseHTTP/0.6 Python/3.14.4
< Date: Thu, 03 Dec 2026 07:20:42 GMT
< Content-Type: text/plain
< Content-Length: 36
< 
admin: hello from the admin service
* shutting down connection #0
```

### Final Verification

```console
$ sudo ./verify.sh
== The tickets ==
PASS  orders still works (you did not break the control)
PASS  Ticket: shop resolves and answers
PASS  Ticket: blog answers
PASS  Ticket: reports answers (slow, but answers)
PASS  Ticket: admin answers
== Fair play ==
PASS  the gateway program itself was not modified
PASS  admin is still bound to localhost only (no cheating by opening the backend to the world)
PASS  reports timeout is not absurd (under 30s)
== Your write-up ==
PASS  tickets.md has a section for all four tickets
PASS  tickets.md is filled in, not just the template (>= 200 words)

ALL CHECKS PASSED (10/10)
```

### Teardown

```console
$ sudo ./teardown.sh
Lab environment removed.
```

```console
$ sudo diff -u /etc/hosts.before-lab5 /etc/hosts
```
