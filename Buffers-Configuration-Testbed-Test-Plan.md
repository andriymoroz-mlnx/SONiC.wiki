[DRAFT]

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
- Ethernet16: speed: 100G, cable: 5m

Ethernet interfaces connected to neighbor 2:

- Ethernet20: speed: 10G,  cable: 40m
- Ethernet24: speed: 25G,  cable: 40m
- Ethernet28: speed: 40G,  cable: 40m
- Ethernet32: speed: 50G,  cable: 40m
- Ethernet36: speed: 100G, cable: 40m

Minigraph2 (300m cable):

Device properties:

- DUT: SpineRouter
- Neighbor1: LeafRouter

Ethernet interfaces connected to neighbor 1:

- Ethernet0: speed: 10G,  cable: 300m
- Ethernet4: speed: 25G,  cable: 300m
- Ethernet8: speed: 40G,  cable: 300m
- Ethernet2: speed: 50G,  cable: 300m
- Ethernet6: speed: 100G, cable: 300m

## Buffers configuration generation test cases

#### Test1* (check all mandatory buffer profiles has been generated)
`If profiles generated from the template`  

- Execute:  
 `sonic-cfggen -m minigraph1.xml -t /share/sonic/templates/msn2700.32ports.buffers.json.j2 >buffers1.json`
 `sonic-cfggen -m minigraph2.xml -t /share/sonic/templates/msn2700.32ports.buffers.json.j2 >buffers2.json`
 
-  - go to swss docker container terminal
- prepare changes in the input file(s) as described in the test case
- generate buffers profile. Execute:

- Check: There should be 15 tables declared `BUFFER_PROFILE_TABLE:Ethernet...:pg_lossless_XXX_YYY_profile`, where
	- XXX is one of [10G, 25G, 40G, 50G, 100G]
	- YYY is one of [5m, 40m, 300m]
	- All combinations of XXX and YYY should be covered







### Test flow
- go to swss docker container terminal
- prepare changes in the input file(s) as described in the test case
- generate buffers profile. Execute:
`sonic-cfggen -m /etc/sonic/minigraph.xml -t /usr/share/sonic/templates/msn2700.32ports.buffers.json.j2 >buffers.json`
- Perform checks described in the test case


#### Test2 (buffer profile is properly chosen)
- Input: Prepare minigraph with the following config:
	- Ethernet60: speed: 56G,  cable: 5m
	- Ethernet64: speed: 56G,  cable: 40m
	- Ethernet68: speed: 56G,  cable: 300m

- Check: Make sure in generated buffers.json `BUFFER_PG_TABLE` tables corresponding ports Ethernet0-Ethernet15 are associated with the appropriate profiles. For Ethernet60-68 100G profiles should be used

#### Test3 ()
- Input: remove from the default minigraph one of the mandatory profiles but use it for one of the ports.
- Check: error occurred, no buffers.json is generated

#### Test4* (pool size calculation 1)
*`If pool size is calculated by the template`
- Input: use minigraph from Test1
- Check: for table `BUFFER_POOL_TABLE:ingress_lossless_pool` in buffers.json the value of field "size". Should be the sum of sizes of the profiles used for all ports.

#### Test5* (pool size calculation 2)
*`If pool size is calculated by the template`
- Input: use minigraph where all ports have the same speed and cable length
- Check: for table `BUFFER_POOL_TABLE:ingress_lossless_pool` in buffers.json the value of field "size". Should be the sum of sizes of the profiles used for all ports.

#### Test6 (check cable length prediction 1)
- Input: set in minigraph
	- DUT as `LeafRouter`
	- Switch connected to Ethernet0 as `SpineRouter`
	- Switch connected to Ethernet4 as `ToRRouter`
- Check: profile for Ethernet0 is for cable 300m, for Ethernet4 - 40m

#### Test7 (check cable length prediction 2)
- Input: set in minigraph
	- DUT as `ToRRouter`
	- Switch connected to Ethernet0 as `Server`
	- Switch connected to Ethernet4 as `LeafRouter`
- Check: profile for Ethernet0 is for cable 5m, for Ethernet4 - 40m

#### Test8 (check cable length prediction 3)
- Input: set in minigraph
	- DUT as `SpineRouter`
	- Switch connected to Ethernet0 as `LeafRouter`
- Check: profile for Ethernet0 is for cable 300m

#### Test9 (check auxiliary tables handling)
- Apply any valid buffers.json generated for previous tests
- Check tables `BUFFER_PORT_CONFIG_TO_PG_PROFILE_TABLE` and `BUFFER_PORT_CABLE_LENGTH` present in the APP DB and contain valid data:
	- `BUFFER_PORT_CONFIG_TO_PG_PROFILE_TABLE` records in format:
		- '<speed\>\_<length\>' : '<profile\>'
	- `BUFFER_PORT_CABLE_LENGTH` records in format:
		- '<port alias\>' : '<cable length\>'





## Buffer profile update on port speed change 
###Test flow
- go to swss docker container terminal and set DUT port Ethernet64 speed as specified in test case using appropriate json file from chapter "Test files to change speed on DUT"
- go to database docker container terminal and check profile for Ethernet0:
`redis-cli hget BUFFER_PG_TABLE:Ethernet64:3-4 profile`
- Perform checks described in the test case
- make sure there were no errors in the DUT's log

### Test cases

#### Test1 (check profile updates on speed change)
- Speed: test every speed from the list: [10G, 25G, 40G, 50G, 56G, 100G] 
- Check: port speed changed and the profile selected for the port corresponds with the speed set on port (when 56G is set, profile for 100G should be used)

#### Test2 (check profile doesn't update if speed is invalid)
- Speed: set 41G 
- Check: profile didn't change
