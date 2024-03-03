For two clients to communicate directly, they typically need to be connected to the same network and be able to reach each other's IP addresses. Here are the basic requirements for two clients to communicate:

* **Network Connectivity**: Both clients must be connected to the same network (e.g., local area network or LAN). This can be a wired or wireless network.

* **IP Addressing**: Each client must have a unique IP address within the network. The clients need to know each other's IP addresses to establish a connection.

* **Firewall Configuration**: Firewalls or network security settings on either client or on the network itself should permit communication between the clients on the specified ports.

* **Port Forwarding** (if applicable): If the clients are on different networks separated by a router or firewall, port forwarding may be required to allow incoming connections to reach the appropriate client.

* **Protocol and Port**: Both clients need to agree on a communication protocol (e.g., TCP/IP or UDP) and a port number to establish the connection.

* **Network Address Translation** (NAT): If one or both clients are behind a NAT device (e.g., a router), NAT traversal techniques may be needed to establish a direct connection. Techniques like UDP hole punching or using a relay server can help in such scenarios.

* **Security Considerations**: Ensure that communication is secure, especially if sensitive data is being transmitted. Consider using encryption protocols like TLS/SSL.

In summary, while connecting to the same network is a prerequisite, additional configuration may be necessary depending on the network setup and requirements of the communication protocol. For simple communication within a local network, as long as the clients can reach each other's IP addresses and the necessary ports are open, direct communication should work.

The two client devices in this project are named gui_client and end_client

### gui_client.py
```
    end_device_hostname = end_device_client.end_device_hostname()

    # create an Entry widget
    entry_hostname = tk.Entry(window) # create an Entry widget
    entry_hostname.pack()

    # the line below is for quicker connection. It auto fills the end device hostname to the Entry box
    entry_hostname.insert(0, end_device_hostname)

    # User is able to input a desired hostname until they click on the button below
```

### end_device_client.py
```


```
