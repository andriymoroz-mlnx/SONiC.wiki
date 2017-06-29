# Port Speed Configuration Manual Test Plan

## Test hardware setup
Required:

- switch (DUT)
- some other PC/server/switch (SWITCH2)
- one connection between DUT and SWITCH2

To unify testing on both t1 and t1-lag topologies, will assume we use testbed and port Ethernet64 on DUT connected to the port#17 on the SWITCH2 (Fanout).

	     DUT                SWITCH2
	+-------------+       +----------+
	.             .       .          .
	.             .       .          .
	|             |       |          |
	|  Ethernet64 o<----->o Port#17  |
	|             |       |          |
	.             .       .          .
	.             .       .          .
	+-------------+       +----------+


## Test Software setup
### SWITCH2
- open ssh connection to SWITCH2
- go to test port CLI sub-menu (if needed)

### DUT
- open ssh connection to DUT
- execute `ping 10.0.0.33` and let it run. This will indicate proper connection between DUT and SWITCH2
- open another ssh connection to DUT
- execute `tail -f /var/log/syslog` to watch DUT's logs
- open another ssh connection to DUT
- go to swss docker container `docker exec -it swss bash`
- create set of test files to set speed on DUT (listed below)

#### Test files to change speed on DUT
	1G.json
	[
	    {
	        "PORT_TABLE:Ethernet64": {
	            "speed": "1000"
	        },
	        "OP": "SET"
	    }
	]

--

	10G.json
	[
	    {
	        "PORT_TABLE:Ethernet64": {
	            "speed": "10000"
	        },
	        "OP": "SET"
	    }
	]

--

	25G.json
	[
	    {
	        "PORT_TABLE:Ethernet64": {
	            "speed": "25000"
	        },
	        "OP": "SET"
	    }
	]

--

	40G.json
	[
	    {
	        "PORT_TABLE:Ethernet64": {
	            "speed": "40000"
	        },
	        "OP": "SET"
	    }
	]

--

	50G.json
	[
	    {
	        "PORT_TABLE:Ethernet64": {
	            "speed": "50000"
	        },
	        "OP": "SET"
	    }
	]

--

	100G.json
	[
	    {
	        "PORT_TABLE:Ethernet64": {
	            "speed": "100000"
	        },
	        "OP": "SET"
	    }
	]

--

	101G.json
	[
	    {
	        "PORT_TABLE:Ethernet64": {
	            "speed": "101000"
	        },
	        "OP": "SET"
	    }
	]

--

	40G_invalid_port.json
	[
	    {
	        "PORT_TABLE:Ethernet640": {
	            "speed": "40000"
	        },
	        "OP": "SET"
	    }
	]

## Test flow
Repeat for all test cases from chapter "Test Cases"

- make sure ping runs
- execute test case steps
- wait ~5 sec
- make sure ping runs
- make sure there were no errors in the DUT's log

## Test cases
If no exact speed specified on the test case, it should be repeated for all speeds supported
##### List of supported speeds:
[1G, 10G, 25G, 40G, 50G, 100G]

##### Terms
- *port down on DUT* - execute ifdown <portname>
- *port up on DUT* - ifup <portname>
- *flap port* - execute "port down" then "port up"
- *set speed on DUT* - execute `swssconfig <filename>`, where filename - one of the files from chapter "Test files..."
- *set speed on SWITCH2* - depends on SWITCH2 software. Something like `speed 40G`, for example.

### Test1 (set speed when port up)
- set speed on DUT
- observe WARNING message in the log saying "WARNING orchagent: :- doPortTask: Port speed for port Ethernet64 will be applied when port goes down"
- set speed on SWITCH2
- flap test port on DUT

### Test2 (set speed when port down)
- port down on DUT
- set speed on DUT
- set speed on SWITCH2
- make sure there are no WARNING message in the log about port speed
- port up on DUT

### Test3 (speed reapply)
- port down on DUT
- set speed 10G on SWITCH2
- set speed 100G on DUT
- set speed 10G on DUT
- make sure there are no WARNING message in the log about port speed
- port up on DUT

### Test4 (postponed speed reapply. execute after Test3)
- set speed 25G on DUT
- observe WARNING message in the log saying "WARNING orchagent: :- doPortTask: Port speed for port Ethernet64 will be applied when port goes down"
- set speed 40G on DUT
- observe WARNING message in the log saying "WARNING orchagent: :- doPortTask: Port speed for port Ethernet64 will be applied when port goes down"
- set speed 40G on SWITCH2
- flap port on DUT

### Test5 (invalid speed set when port up)
- set speed 101G DUT
- observe ERROR message in the log saying "ERR orchagent: :- doPortTask: Failed to set speed 101000 for port Ethernet64. The value is not supported"
- set speed 40G DUT (or what was previously set on DUT)

### Test6 (invalid speed set when port down)
- port down on DUT
- set speed 101G on DUT
- observe ERROR message in the log saying "ERR orchagent: :- doPortTask: Failed to set speed 101000 for port Ethernet64. The value is not supported"
- port up on DUT
- make sure ping still runs
- set speed 40G DUT (or what was previously set on DUT)

### Test7 (invalid port reference)
- set speed on DUT using file 40G_invalid_port.json
- observe ERROR message in the log saying "ERR orchagent: :- doPortTask: Failed to get port id by alias:Ethernet640"

### Test8 (speed set order - may have no sense)
- Execute test 1 and 2 but set speed on SWITCH2 first and then on DUT

