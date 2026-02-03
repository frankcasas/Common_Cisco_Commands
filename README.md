# Common_Cisco_Commands
Commonly Used Cisco Commands

| Category | Command | Command Mode | Description |
| :--- | :--- | :--- | :--- |
| **VLANs** | `vlan [vlan-id]` | **Global Configuration** | Creates a **VLAN** and enters configuration mode. |
| | `name [vlan-name]` | **VLAN Configuration** | Assigns a **descriptive name** to the VLAN. |
| | `switchport mode access` | **Interface Configuration** | Configures a port as a **nontrunking** access interface. |
| | `switchport access vlan [id]` | **Interface Configuration** | Assigns an access port to a **data VLAN**. |
| | `switchport voice vlan [id]` | **Interface Configuration** | Includes **tagged voice frames** in a specific VLAN. |
| | `interface range [type/id]` | **Global Configuration** | Configures **multiple ports** simultaneously. |
| | `switchport mode trunk` | **Interface Configuration** | Sets a port to **permanent trunking mode**. |
| | `switchport trunk allowed vlan [list]` | **Interface Configuration** | Specifies **permitted VLANs** on a trunk. |
| | `vtp mode {client \| server \| transparent}` | **Global Configuration** | Sets the **VTP operation mode**. |
| | `vtp domain [name]` | **Global Configuration** | Sets the **VTP administrative domain**. |
| | `vtp password [string]` | **Global Configuration** | Sets a **password** for VTP synchronization. |
| | `vtp version {1 \| 2 \| 3}` | **Global Configuration** | Selects the **VTP version** to use. |
| | `vtp primary [vlan \| mst \| force]` | **Privileged EXEC** | Promotes a switch to **Primary Server** (VTPv3). |
| | `show vlan brief` | **Privileged EXEC** | Displays a summary of **VLAN status**. |
| **EtherChannel** | `channel-group [id] mode [mode]` | **Interface Configuration** | Assigns a port to an **EtherChannel bundle**. |
| | `interface port-channel [id]` | **Global Configuration** | Creates a **logical port-channel** interface. |
| | `port-channel load-balance [method]` | **Global Configuration** | Sets the **distribution method** for traffic. |
| | `lacp system-priority [value]` | **Global Configuration** | Sets the **LACP priority** for the switch. |
| | `lacp port-priority [value]` | **Interface Configuration** | Sets the **LACP priority** for a specific port. |
| | `show etherchannel summary` | **Privileged EXEC** | Provides **status information** for all bundles. |
| **STP** | `spanning-tree vlan [id]` | **Global Configuration** | Enables **Spanning Tree** for a specific VLAN. |
| | `spanning-tree mode [mode]` | **Global Configuration** | Sets the mode (e.g., **PVST**, **Rapid PVST**, **MST**). |
| | `spanning-tree vlan [id] root primary` | **Global Configuration** | Forces switch to become the **Root Bridge**. |
| | `spanning-tree vlan [id] priority [val]` | **Global Configuration** | Manually sets the **Bridge Priority**. |
| | `spanning-tree cost [value]` | **Interface Configuration** | Sets the **STP path cost** for a port. |
| | `spanning-tree portfast` | **Interface Configuration** | Enables **immediate transition** to forwarding state. |
| | `spanning-tree bpduguard enable` | **Interface Configuration** | **Disables a port** if it receives a BPDU. |
| | `spanning-tree guard root` | **Interface Configuration** | Prevents a port from becoming a **root port**. |
| | `spanning-tree guard loop` | **Interface Configuration** | Prevents **looping** caused by unidirectional links. |
| | `udld enable` | **Global Configuration** | Enables **Unidirectional Link Detection**. |
| **Inter-VLAN** | `encapsulation dot1q [vlan]` | **Subinterface Configuration** | Defines **802.1Q tagging** for router-on-a-stick. |
| | `ip routing` | **Global Configuration** | Enables **Layer 3 forwarding** on a device. |
| | `interface vlan [id]` | **Global Configuration** | Creates a **Switch Virtual Interface (SVI)**. |
| | `no switchport` | **Interface Configuration** | Converts a Layer 2 port into a **routed port**. |
| **EIGRP** | `router eigrp [as \| name]` | **Global Configuration** | Initializes the **EIGRP process**. |
| | `address-family ipv4 unicast as [as]` | **Router Configuration** | Configures **Named EIGRP** for IPv4. |
| | `network [net] [wildcard]` | **Router / AF Config** | Specifies **participating interfaces**. |
| | `passive-interface [interface]` | **Router / AF Config** | Stops sending **Hellos** out an interface. |
| | `summary-address [net/mask]` | **AF-Interface Config** | Configures **manual route summarization**. |
| | `variance [value]` | **Topology Config** | Enables **unequal-cost load balancing**. |
| | `eigrp stub [connected \| static \| etc]` | **Router / AF Config** | Configures a router as an **EIGRP stub**. |
| | `neighbor [ip] [interface]` | **Router / AF Config** | Configures **unicast neighbor** updates. |
| | `ip authentication mode eigrp [as] md5`| **Interface Configuration** | Enables **MD5 authentication**. |
| **OSPF** | `router ospf [process-id]` | **Global Configuration** | Starts an **OSPFv2** process. |
| | `router ospfv3 [process-id]` | **Global Configuration** | Starts an **OSPFv3** process. |
| | `ip ospf [id] area [area]` | **Interface Configuration** | Enables OSPF directly on an **interface**. |
| | `area [id] stub [no-summary]` | **Router Config** | Configures a **Stub** or **Totally Stubby** area. |
| | `area [id] range [prefix/length]` | **Router Config** | **Summarizes routes** at an ABR. |
| | `default-information originate` | **Router Config** | Propagates a **default route**. |
| | `ip ospf priority [value]` | **Interface Configuration** | Influences **DR/BDR elections**. |
| | `ip ospf cost [value]` | **Interface Configuration** | Manually sets the **link cost**. |
| | `auto-cost reference-bandwidth [val]` | **Router Config** | Recalculates cost for **high-speed links**. |
| | `router-id [ip]` | **Router Config** | Manually sets the **OSPF identifier**. |
| **BGP** | `router bgp [as-number]` | **Global Configuration** | Starts the **BGP process**. |
| | `neighbor [ip] remote-as [as]` | **Router Config** | Defines a **BGP peer**. |
| | `neighbor [ip] update-source [int]` | **Router Config** | Sets the **source interface** for BGP packets. |
| | `neighbor [ip] next-hop-self` | **Router / AF Config** | Updates the **Next-Hop** attribute for IBGP. |
| | `neighbor [ip] ebgp-multihop [ttl]` | **Router Config** | Allows peering with **non-adjacent** EBGP peers. |
| | `address-family ipv4/ipv6` | **Router Config** | Enters **Multiprotocol BGP** mode. |
| | `neighbor [ip] activate` | **Address Family Config** | Enables the exchange of **specific prefixes**. |
| | `aggregate-address [net] [mask]` | **Router Config** | Creates a **summary route** in BGP. |
| | `neighbor [ip] route-map [name] {in\|out}`| **Router / AF Config** | Applies a **policy** to BGP updates. |
| **NAT / DHCP** | `ip nat inside source static [loc] [glob]`| **Global Configuration** | Configures **Static NAT**. |
| | `ip nat pool [name] [start] [end]` | **Global Configuration** | Defines a **pool** for Dynamic NAT. |
| | `ip nat inside source list [acl] int [i] overload`| **Global Configuration** | Configures **PAT (Overload)**. |
| | `ip dhcp pool [name]` | **Global Configuration** | Creates a **DHCP server pool**. |
| | `network [net/mask]` | **DHCP Configuration** | Defines the **lease range**. |
| | `default-router [ip]` | **DHCP Configuration** | Sets the **Default Gateway** for clients. |
| | `ip helper-address [ip]` | **Interface Configuration** | Forwards **DHCP requests** to a server. |
| **FHRP** | `standby [group] ip [virtual-ip]` | **Interface Configuration** | Enables **HSRP** and sets the virtual IP. |
| | `standby [group] priority [value]` | **Interface Configuration** | Sets **HSRP priority** (default 100). |
| | `standby [group] preempt` | **Interface Configuration** | Allows a router to **reclaim Active status**. |
| | `standby [group] track [obj] [dec]` | **Interface Configuration** | **Lowers priority** based on object status. |
| | `vrrp [group] ip [virtual-ip]` | **Interface Configuration** | Configures **VRRP** and the virtual IP. |
| **Security** | `aaa new-model` | **Global Configuration** | Enables **AAA services**. |
| | `radius-server host [ip] key [key]` | **Global Configuration** | Defines a **RADIUS** server. |
| | `tacacs server [name]` | **Global Configuration** | Configures a **TACACS+** server instance. |
| | `access-list [id] {permit\|deny} ...` | **Global Configuration** | Creates a **Numbered ACL**. |
| | `ip access-list extended [name]` | **Global Configuration** | Creates a **Named Extended ACL**. |
| | `ip verify unicast source reachable-via rx`| **Interface Configuration** | Enables **uRPF Strict Mode**. |
| | `control-plane` | **Global Configuration** | Enters **CoPP** configuration mode. |
| **Assurance** | `ip sla [id]` | **Global Configuration** | Defines an **IP SLA** operation. |
| | `icmp-echo [ip]` | **IP SLA Configuration** | Configures a **Ping-based** SLA probe. |
| | `track [id] ip sla [id] state` | **Global Configuration** | **Tracks** the results of an SLA operation. |
| | `snmp-server community [string] ro/rw` | **Global Configuration** | Sets the **SNMP community**. |
| | `logging [ip]` | **Global Configuration** | Defines a **remote Syslog server**. |
| | `ntp server [ip]` | **Global Configuration** | Synchronizes clock to a **Time Server**. |
| | `monitor session [id] source int [int]`| **Global Configuration** | Sets the **SPAN source** port. |
| | `monitor session [id] destination int [int]`| **Global Configuration** | Sets the **SPAN destination** port. |
| **Virtualization** | `interface tunnel [id]` | **Global Configuration** | Creates a **GRE/VTI tunnel**. |
| | `tunnel source [int/ip]` | **Interface Configuration** | Sets the **local end** of a tunnel. |
| | `tunnel destination [ip]` | **Interface Configuration** | Sets the **remote end** of a tunnel. |
| | `vrf definition [name]` | **Global Configuration** | Creates a **Multiprotocol VRF**. |
| | `vrf forwarding [name]` | **Interface Configuration** | Assigns an interface to a **VRF**. |
