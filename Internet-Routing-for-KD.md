### Internet IP to Host Routing

* **Host VxLAN to route public IP from one host to another**
  (This is covered in a separate topic, typically involving inter-host VxLAN bridging and dynamic routing protocols like BGP or static routes.)

* **Host assumption**
  The host assumes that the public IP assigned to the VM always terminates on the host itself - either through BGP, a directly connected router, or inter-host VxLAN switching.

---

### Host IP to VM VxLAN Design

* **IP Pool for VMs**
  Use `10.255.0.0/16` as the internal network for routing internet traffic to and from VMs.

  * This subnet supports up to 65,536 VM IPs on a single host.
  * These IPs are not shared across hosts.

* **IP Address Management**

  * When a VM is added, assign an IP from this pool to the bridge interface.
  * When a VM is deleted, release the IP back to the available pool.
  * This IP allocation table should be maintained per host in the Kloudust Database (`KD DB`).

* **Commands for Managing IP Assignments**

  * **Assigning an IP when creating a VM:**

    ```
    # Example pseudo-command to get a free IP for a new VM
    assigned_ip=dbLayer.getHostFreeInetBridgeIP(host)
    ```
  * **Releasing an IP when deleting a VM:**

    ```bash
    # Example pseudo-command to release the IP
    assigned_ip=dbLayer.releseHostInetBridgeIP(host, deleted_ip)
    ```

* **Integration with `createVM` Command**
  The `createVM` command should:

  * Fetch a free bridge IP for public routing by querying the host’s IP pool table.
  * Assign this IP to the VM’s bridge interface as part of the provisioning process.

---

### Next Steps: NAT Setup

For host-to-VM public IP routing, follow the detailed NAT setup guide:
[NAT Setup Guide Using nftables for Kloudust Cloud](NAT-Setup-Guide-Using-nftables-for-Kloudust-Cloud).
