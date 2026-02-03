| Category | Command | Command Mode | Description |
| :--- | :--- | :--- | :--- |
| **Layer 2 Infrastructure** | `vlan [vlan-id]` | **Global Configuration** | Creates a **VLAN** and enters configuration mode. |
| | `name [vlan-name]` | **VLAN Configuration** | Assigns a **descriptive name** to a specific VLAN. |
| | `switchport mode access` | **Interface Configuration** | Configures a port to operate as a **nontrunking** single VLAN interface. |
| | `switchport access vlan [vlan-id]` | **Interface Configuration** | Assigns an access port to a specific **data VLAN**. |
| | `switchport voice vlan [vlan-id]` | **Interface Configuration** | Configures a port to include **tagged voice frames** in a specific VLAN. |
| | `switchport mode trunk` | **Interface Configuration** | Sets an interface into **permanent trunking mode**. |
| | `switchport trunk allowed vlan [list]` | **Interface Configuration** | Defines which **VLANs are permitted** to cross a trunk link. |
| | `vtp mode {client \| server \| transparent}` | **Global Configuration** | Sets the **VTP operation mode** for VLAN management. |
| | `spanning-tree mode {pvst \| mst \| rapid-pvst}` | **Global Configuration** | Changes the **Spanning Tree Protocol** operation mode. |
| | `channel-group [number] mode [mode]` | **Interface Configuration** | Assigns an interface to an **EtherChannel** and sets the negotiation protocol. |
| **Layer 3 Infrastructure** | `router eigrp [as-number \| name]` | **Global Configuration** | Starts an **EIGRP** routing process (Classic or Named mode). |
| | `network [address] [wildcard]` | **Router / AF Configuration** | Specifies which interfaces/networks participate in **EIGRP or OSPF**. |
| | `router ospf [process-id]` | **Global Configuration** | Starts an **OSPFv2** process for IPv4 routing. |
| | `ipv6 router ospf [process-id]` | **Global Configuration** | Starts a traditional **OSPFv3** process for IPv6. |
| | `router bgp [as-number]` | **Global Configuration** | Starts a **BGP** routing process. |
| | `neighbor [ip] remote-as [as]` | **Router Configuration** | Identifies a **BGP peer** and its autonomous system. |
| | `neighbor [ip] next-hop-self` | **Router Configuration** | Forces the router to use its own IP as the **next hop** for IBGP peers. |
| **Infrastructure Services** | `ip nat inside source static [local] [global]` | **Global Configuration** | Creates a **static NAT** mapping between local and global IPs. |
| | `ip nat pool [name] [start] [end]` | **Global Configuration** | Defines a **pool of public addresses** for dynamic NAT. |
| | `ip dhcp pool [name]` | **Global Configuration** | Creates a **DHCP server pool** to lease addresses to clients. |
| | `ip helper-address [address]` | **Interface Configuration** | Configures a **DHCP relay agent** to forward broadcasts as unicast. |
| | `standby [group] ip [virtual-ip]` | **Interface Configuration** | Activates **HSRP** and sets the virtual gateway address. |
| | `vrrp [group] ip [virtual-ip]` | **Interface Configuration** | Configures a **VRRP** group and virtual gateway address. |
| **Infrastructure Security** | `access-list [number] {permit \| deny} [source]` | **Global Configuration** | Creates a **numbered IPv4 ACL** to filter traffic. |
| | `ip access-list {standard \| extended} [name]` | **Global Configuration** | Creates a **named IPv4 ACL** for filtering. |
| | `aaa new-model` | **Global Configuration** | Enables the **Authentication, Authorization, and Accounting** system. |
| | `tacacs server [name]` | **Global Configuration** | Enters modular configuration for a **TACACS+ server**. |
| | `ip verify unicast source reachable-via {rx \| any}` | **Interface Configuration** | Enables **uRPF** to prevent IP spoofing attacks. |
| **Network Assurance** | `ping [address]` | **Privileged EXEC** | Checks for **Layer 3 connectivity** with a remote device. |
| | `traceroute [address]` | **Privileged EXEC** | Displays the **hop-by-hop path** to a destination. |
| | `snmp-server community [string] {ro \| rw}` | **Global Configuration** | Configures an **SNMP community string** for management. |
| | `logging [address]` | **Global Configuration** | Sends system logs to a **remote syslog server**. |
| | `ntp server [address]` | **Global Configuration** | Synchronizes the system clock to an **external time source**. |
| | `monitor session [id] source interface [int]` | **Global Configuration** | Configures a **SPAN source** to copy traffic for analysis. |
| **Virtualization** | `interface tunnel [number]` | **Global Configuration** | Creates a **logical tunnel interface** (GRE or VTI). |
| | `tunnel source [interface \| ip]` | **Interface Configuration** | Sets the **local endpoint** for a tunnel. |
| | `tunnel destination [ip]` | **Interface Configuration** | Sets the **remote endpoint** for a tunnel. |
| | `vrf definition [name]` | **Global Configuration** | Creates a **Virtual Routing and Forwarding** instance. |
| | `vrf forwarding [name]` | **Interface Configuration** | Associates a specific interface with a **VRF instance**. |
