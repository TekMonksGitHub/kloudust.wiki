## Internet IP to VM Routing

<img width="3179" height="280" alt="image" src="https://github.com/user-attachments/assets/fd7ca7d3-f6f9-49f7-bff0-075a3ca6dc49" />

### **Scenario**

* **Host1**: 91.232.105.77
* **Host2**: 109.236.83.38
* **Public IP to assign to VM**: 109.236.83.42
* **VM** is running on **host1** but the IP **terminates on host2**.

---

### **Step 1: Create the VxLAN Tunnel for the Internet Traffic**

#### On **host1**

```bash
ip link add vxinet type vxlan id 42 dev eno2 dstport 0
ip link set up dev vxinet
```

#### On **host2**

```bash
ip link add vxinet type vxlan id 42 dev eno2 dstport 0
ip link set up dev vxinet
```

---

### **Step 2: Create the Bridge for the Internet Traffic**

#### On **both hosts**

```bash
ip link add name vxinet_br type bridge
ip link set up dev vxinet_br
ip link set vxinet master vxinet_br
```

---

### **Step 3: Add FDB Entries for VxLAN Peering**

This step explicitly tells the bridge how to reach the remote host via VxLAN.

#### On **host1**

```bash
# Add remote host2’s MAC to the bridge FDB
bridge fdb append 00:00:00:00:00:00 dev vxinet dst 109.236.83.38
```

#### On **host2**

```bash
# Add remote host1’s MAC to the bridge FDB
bridge fdb append 00:00:00:00:00:00 dev vxinet dst 91.232.105.77
```

The MAC **00:00:00:00:00:00** is a “wildcard” MAC entry – it works in VxLAN to enable traffic to any MAC address via the remote host’s VxLAN endpoint.

---

### **Step 4: Configure Public IP Routing and Proxy ARP on host2**
This assumes IP to assign to the VM i.e. 109.236.83.42 terminates on the host2's network card. 

Else run these steps on the host where the IP terminates, assuming VxLAN, FDB and Bridge were also created on that host as per the steps above.

On **host2**:

```bash
# Remove any existing route that might misroute the public IP block
ip route del 109.236.83.0/24

# Add a route for the public IP to go via the bridge 
ip route add 109.236.83.42/32 dev vxinet_br
```


Enable proxy ARP, packet forwarding etc (not needed strictly, and can be skipped)
```bash
sudo echo 1 > /proc/sys/net/ipv4/conf/all/proxy_arp
sudo echo 1 > /proc/sys/net/ipv4/ip_forward
echo 'net.ipv4.conf.eth0.proxy_arp = 1' >> /etc/sysctl.conf
echo "\nnet.ipv4.ip_forward=1\n" >> /etc/sysctl.conf
sysctl -p /etc/sysctl.conf
```

---

### **Step 5: Connect the VM on host1 to the Same Bridge**

On **host1**:

```bash
# Create a veth pair
ip link add vm_a type veth peer name vm_b

# Add one end to the bridge
ip link set vm_b master vxinet_br
ip link set up dev vm_b

# Move the other end to the VM's network namespace (or attach to VM directly)
ip link set vm_a netns <VM_PID_or_name>
```

---

### **Step 6: Assign the Public IP to the VM Interface and reduce MTU to 1200 as the tunnel's MTU will be 1500 usually**

Inside the **VM**:

```bash
ip addr add 109.236.83.42/24 dev vm_a
ip link set up dev vm_a
```

Add default route via the interface connected to the internet VxLAN bridge, this ensures the outbound traffic flows out to the internet
```bash
ip route add default via 0.0.0.0 dev vm_a
```

### **Step 7: Adjust the MTUs**
This requirement exists because Layer-2 Ethernet frames are encapsulated inside IP packets (Layer-3) when transmitted over a VxLAN tunnel. The encapsulation process adds extra headers (VxLAN, UDP, and IP) on top of the original Ethernet frame, increasing the total packet size. To prevent fragmentation or packet drops, the physical host interface (underlay) must be configured with a higher MTU than the virtual machine’s interface (overlay). This ensures the VM’s packets, once encapsulated with the additional headers, can be transmitted end-to-end without exceeding the host adaptor’s MTU.
<img width="413" height="256" alt="image" src="https://github.com/user-attachments/assets/d3b19a16-14a4-45eb-8fda-edc2798125e3" />

On **host1** and **host2**

```bash
ip link set mtu 1500 eno2
```

Inside the **VM**:
```bash
ip link set mtu 1200 dev vm_a
```

---

### **Key advantages of the approach**

✅ **Explicit control**: Only intended traffic for remote VMs uses the VxLAN tunnel.  
✅ **Efficient bridging**: Reduces flooding of unknown traffic by telling the bridge exactly how to forward frames.  
✅ **No need for NAT**: The VM directly uses the public IP, routed via the VxLAN link.  



