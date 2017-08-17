# Buffers Configuration Testbed Test Plan

## Test hardware setup
Required:

- testbed with topology t0 or t1
- switch (DUT)
- PFC host/docker
- Access to Fanout switch(?)

To unify testing on both t0 and t1 topologies, will assume we use testbed and port Ethernet64 on DUT connected to the port#17 on the PTF host.

	     DUT                 Fanout              PTF
	+-------------+       +----------+       +----------+
	.             .       .          .       .          |
	.             .       .          .       .          |
	|             |       |          |       |          |
	|  Ethernet64 o<----->o          o<----->o port17   |
	|             |       |          |       |          |
	.             .       .          .       .          |
	.             .       .          .       .          |
	+-------------+       +----------+       +----------+


## Test Software
Ansible
crete: sonic-mgmt/roles/test/tasks/buffer_profile.yml
update: sonic-mgmt/roles/test/tasks/sonic.yml - include buffer_profile.yml
tags: buffer_profile

#### Test files
##### JSONs to change speed on DUT

Need JSONs to set speed 40G, 56G and 100G

	40G.json
	[
	    {
	        "PORT_TABLE:Ethernet64": {
	            "speed": "40000"
	        },
	        "OP": "SET"
	    }
	]

---

	56G.json
	[
	    {
	        "PORT_TABLE:Ethernet64": {
	            "speed": "56000"
	        },
	        "OP": "SET"
	    }
	]

---

	100G.json
	[
	    {
	        "PORT_TABLE:Ethernet64": {
	            "speed": "100000"
	        },
	        "OP": "SET"
	    }
	]

##### Minigraphs

Two input minigraph files needed to cover all cases of cable length and speeds:

Minigraph1:

Device properties:

- DUT: ToRRouter
- Neighbor1: Server
- Neighbor2: LeafRouter

Ethernet interfaces connected to neighbor 1:

- Ethernet0:  speed: 10G,  cable: 5m
- Ethernet4:  speed: 25G,  cable: 5m
- Ethernet8:  speed: 40G,  cable: 5m
- Ethernet12: speed: 50G,  cable: 5m
- Ethernet16: speed: 56G,  cable: 5m
- Ethernet20: speed: 100G, cable: 5m

Ethernet interfaces connected to neighbor 2:

- Ethernet24: speed: 10G,  cable: 40m
- Ethernet28: speed: 25G,  cable: 40m
- Ethernet32: speed: 40G,  cable: 40m
- Ethernet36: speed: 50G,  cable: 40m
- Ethernet40: speed: 56G,  cable: 40m
- Ethernet44: speed: 100G, cable: 40m

Minigraph2 (300m cable):

Device properties:

- DUT: SpineRouter
- Neighbor1: LeafRouter

Ethernet interfaces connected to neighbor 1:

- Ethernet0:  speed: 10G, cable: 300m
- Ethernet4:  speed: 25G, cable: 300m
- Ethernet8:  speed: 40G, cable: 300m
- Ethernet12: speed: 50G, cable: 300m
- Ethernet16: speed: 56G, cable: 300m
- Ethernet20: speed: 100G, cable: 300m


## Test cases

#### Test1 (Buffers configuration generation)
 Test check whether:

- all mandatory buffer profiles has been generated
- profiles properly chosen for all speed+cable
- pool size calculated properly
- auxiliary tables generated

- Execute:  
 `sonic-cfggen -m minigraph1.xml -t /share/sonic/templates/msn2700.32ports.buffers.json.j2 >buffers1.json`
 `sonic-cfggen -m minigraph2.xml -t /share/sonic/templates/msn2700.32ports.buffers.json.j2 >buffers2.json`
 
- Check:
  Compare buffers1.json with buffers1_exp.json and buffers2.json with buffers2_exp.json

#### Test2 (Buffer profile update on port speed change)
Test checks whether buffer profile properly updated when port speed changes to one of the valid speeds: [10G, 25G, 40G, 50G, 56G, 100G]

- Execute:
  Apply different jsons from the chapter "JSONs to change speed on DUT"

- Check:
  Port profile changed accordingly

#### Test3 (Buffer profiles created on demand)
Test checks whether only minimal necessary number of buffer profiles exist

- Execute:
  Change speed on port which exclusively uses some buffer profile.

- Check:
  Buffer profile became inactive after port switched to different buffer profile.