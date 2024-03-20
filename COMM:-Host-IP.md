The "mirror" acts as a server and receives files and commands wirelessly. The mirror and most devices have dynamic IP addresses. That requires retrieving its host IP when the program starts running and it being available and recognized by the client before it listens and accepts connections from client(s).

```
import os, subprocess

server_ip = subprocess.run(['hostname', '-I'], capture_output=True, text=True).stdout.strip()
print(server_ip)
```

Without `.stdout`, the program would not print the captured output. Without `.strip()`, the output would end with newline. 