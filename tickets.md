# Tickets

Fill in one section per ticket. Write the hypothesis BEFORE you run the command that tests it.

## shop.clippy.test

- Symptom: "curl: (6) Could not resolve host: shop.clippy.test"
- My hypothesis: The hostname shop.clippy.test is missing from /etc/hosts, so the client cannot resolve it to an IP address.
- Command that proved it, and what it showed:
  - `getent hosts shop.clippy.test` returned no output, while `getent hosts orders.clippy.test` returned `127.0.0.1`. 
  - The command `cat /etc/hosts` confirmed that the entry for `shop.clippy.test` was missing.
- Cause: The hostname `shop.clippy.test` was not mapped to an IP address in `/etc/hosts`, causing name resolution to fail.
- Fix:
  - Added `127.0.0.1 shop.clippy.test` to `/etc/hosts`. 
  - Verified that `getent hosts shop.clippy.test` resolves the hostname correctly 
  and that curl successfully returns the shop service response.

## blog.clippy.test

- Symptom: "gateway: could not reach upstream 127.0.0.1:9112 ([Errno 111] Connection refused)"
- My hypothesis: 
  - The gateway is configured to connect to the wrong backend port. 
  - There is probably no listening socket on port 9112.
- Command that proved it, and what it showed:
  - `sudo ss -ltnp` showed a listening socket on port 9102, but none on port 9112. 
  - The command `cat /etc/clippy-lab/routes.conf` confirmed that the gateway was configured to use port 9112. 
  - A direct request with `curl http://127.0.0.1:9102` returned the correct blog service response.
- Cause: 
  - An incorrect upstream port in the gateway configuration. 
  - The blog backend listens on port 9102, but the gateway attempts to connect to port 9112.
- Fix:
  - Changed the upstream port from 9112 to 9102 in `/etc/clippy-lab/routes.conf`. 
  - Verified the fix with `curl -v http://blog.clippy.test:8080`, which returned HTTP 200 OK. 
  - The gateway log confirmed that requests were forwarded to the correct backend at 127.0.0.1:9102. 

## reports.clippy.test

- Symptom: HTTP 504 Gateway Timeout" after 2.029 seconds
- My hypothesis: The reports backend takes longer to respond than the gateway's configured timeout allows.
- Command that proved it, and what it showed:
  - `time curl -s http://127.0.0.1:9103` returned the correct reports service response after 4.019 seconds. 
  - The command `grep -F -A3 'reports.clippy.test' /etc/clippy-lab/routes.conf` showed that the gateway timeout was set to 2 seconds.
- Cause: The reports backend requires approximately 4 seconds to respond, but the gateway stops waiting after 2 seconds, resulting in HTTP 504 Gateway Timeout.
- Fix (now), and the better long-term fix:
  - Increased the gateway timeout from 2 to 6 seconds in `/etc/clippy-lab/routes.conf`. 
  - The request now returns HTTP 200 OK after 4.024 seconds. 
  - However, increasing the timeout does not improve backend performance. 
  - A better long-term solution would be to identify and optimize slow operations, cache report results, or move report generation to background processing.

## admin.clippy.test

- Symptom: The gateway cannot connect to upstream 127.0.0.2:9104 (Connection refused).
- My hypothesis: The admin backend is listening on a different IP address than the one configured in the gateway's routing configuration.
- Command that proved it, and what it showed:
  - `sudo ss -ltnp 'sport = :9104'` showed that the admin backend was listening on 127.0.0.1:9104. 
  - The command `grep -F -A3 'admin.clippy.test' /etc/clippy-lab/routes.conf` showed that the gateway was configured to connect to 127.0.0.2:9104.
- Cause:
  - The upstream IP address in the gateway configuration does not match the backend's listening address. 
  - Although both IP addresses belong to the loopback range, the backend is bound specifically to 127.0.0.1.
- Fix, and why not 0.0.0.0:
  - Changed the admin upstream address from 127.0.0.2:9104 to 127.0.0.1:9104 in `/etc/clippy-lab/routes.conf`. 
  - The request through the gateway now returns HTTP 200 OK. 
  - Binding the admin backend to 0.0.0.0 would unnecessarily expose it on all local IPv4 interfaces, 
  potentially allowing external clients to bypass the gateway. 
  - Keeping the backend bound to 127.0.0.1 reduces the attack surface and follows the principle of least privilege.
