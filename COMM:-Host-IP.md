The "mirror" acts as a server and receives files and commands wirelessly. The mirror and most devices have dynamic IP addresses. That requires retrieving its host IP when the program starts running and it being available and recognized by the client before it listens and accepts connections from client(s).

The IP address of Raspberry Pi 4 cannot be obtained with
```Python3
import socket

server_ip = socket.gethostbyname(hostname)
```
It will return 127.0.1.1 (or 127.0.0.1) which only listens to local connection. 
```Python3
import os, subprocess

server_ip = subprocess.run(['hostname', '-I'], capture_output=True, text=True).stdout.strip()
print(server_ip)
```
* The first argument `['hostname', '-I']` is the command we need the terminal to run which is the command that returns the host IP in Raspberry Pi OS. 

* **`capture_output=True`**: stdout and stderr will be captured. 

* **`text=True`**: file objects for stdin, stdout and stderr are opened in text mode.

* **`.stdout`**: print the captured output, but with `'\n'`. (`stdout` is a bytes sequence, or a string if [run()](https://docs.python.org/3/library/subprocess.html#subprocess.run) was called with text=True. None if stdout was not captured.)

* **`.strip()`** removes newline after the output. 

# References
* [subprocess — Subprocess management](https://docs.python.org/3/library/subprocess.html#module-subprocess)