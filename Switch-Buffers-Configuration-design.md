# Switch Buffers Configuration design

## Overview
Switch Buffers Configuration feature allows to distribute buffer memory among the ports in order to guarantee lossless traffic flow.
Current buffers configuration is predefined for the "worst case scenario" and does not take into account particular port settings and conditions.  
Suggested update to the Buffers Configuration assumes dynamic profile selection based on current port parameters to ensure the most efficient buffer memory usage and maximize switch throughput.

## General feature design

Cable length which is supported: 5m, 40m, 300m (determined from the port type)  
Port speed which is supported: 40G, 50G, 100G

Pools:

- was lossless, lossy
- now: lossless\_TOR/T1, lossy\_TOR/T1

Profiles:

- was: ingress\_lossless/lossy, egress\_lossless/lossy, pg\_lossless/lossy, q\_lossless/lossy
- now: add: pg\_lossless\_(speed)\_(cable)

On port speed change buffer profile is updated to match new port parameters. Only PG buffer profile is updated.

Fail-over:  
Use "default" (or closest?) profile if there is no one which exactly matching port parameters.

## Components to be updated

### Data Model Update
#### Update buffers configuration in json file
 Files `*buffers.json` (e.g. `msn2700.32ports.buffers.json`) located at `sonic-buildimage/src/sonic-swss/swssconfig/sample/` contain buffers related switch configuration (pools, profiles, binding of profiles to ports, etc).  
#### New pools

 Pool Name             | Size |   Type  |  Mode
-----------------------|------|---------|--------
ingress\_lossless\_tor |  4M  | ingress | dynamic
egress\_lossless\_tor  | 16M  |  egress | dynamic
ingress\_lossless\_t1  |  2M  | ingress | dynamic
egress\_lossless\_t1   | 16M  |  egress | dynamic
ingress\_lossy\_tor    |  7M  | ingress | dynamic
egress\_lossy\_tor     |  7M  |  egress | dynamic
ingress\_lossy\_t1     |  5M  | ingress | dynamic
egress\_lossy\_t1      |  5M  |  egress | dynamic

#### New profiles

 Profile Name                   | Size | threshold |  Pool Name             | Xon | Xoff
--------------------------------|------|-----------|------------------------|-----|------
pg\_lossless\_40G_5m_profile    |  34K |     1     | ingress\_lossless\_??? | 18K |  16K
pg\_lossless\_100G_5m_profile   |  36K |     1     | ingress\_lossless\_??? | 18K |  18K
pg\_lossless\_40G_40m_profile   |  41K |     ?     | ingress\_lossless\_??? | 18K |  23K
pg\_lossless\_100G_40m_profile  |  53K |     ?     | ingress\_lossless\_??? | 18K |  35K
pg\_lossless\_40G_300m_profile  |  92K |     1     | ingress\_lossless\_??? | 18K |  74K
pg\_lossless\_100G_300m_profile | 180K |     1     | ingress\_lossless\_??? | 18K | 162K
50G?

#### BUFFER\_PG\_TABLE update

Existing PG configuration:

	"BUFFER_PG_TABLE:Ethernet0,Ethernet4,Ethernet8,...:3-4": {
	 	"profile" : "[BUFFER_PROFILE_TABLE:pg_lossless_profile]"
	},
	"OP": "SET"

Is changed to:

        {% set portconfig2profile = OrderedDict([
            ('40000_40m', 'pg_lossless_40G40m_profile'),
            ('40000_5m', 'pg_lossless_40G5m_profile'),
            ('40000_300m', 'pg_lossless_40G300m_profile'),

            ('50000_5m', 'pg_lossless_40G5m_profile'),
            ('50000_40m', 'pg_lossless_40G40m_profile'),
            ('50000_300m', 'pg_lossless_40G300m_profile'),

            ('100000_5m', 'pg_lossless_100G5m_profile'),
            ('100000_40m', 'pg_lossless_100G40m_profile'),
            ('100000_300m', 'pg_lossless_100G300m_profile')
           ])
           set cable_length = xxxx
           set port_config = {{ interface['speed'] }}_{{ cable_length }}
        %}


	{% for interface in ethernet_interfaces %}
	"BUFFER_PG_TABLE:interface['name']:3-4": {
		"profile" : "[BUFFER_PROFILE_TABLE:pg_lossless_{{ portconfig2profile[port_config] }}{{ cable_length }}_profile]"
	},
	"OP": "SET"
	{% endfor %}

This allows to configure each port separately

#### New table BUFFER\_PORT\_CONFIG\_TO\_PG\_PROFILE_TABLE
	"BUFFER_PORT_CONFIG_TO_PG_PROFILE_TABLE": {
		"40G:5m" : "[BUFFER_PROFILE_TABLE:pg_lossless_40G_5m_profile]"
		"50G:5m" : "[BUFFER_PROFILE_TABLE:pg_lossless_40G_5m_profile]"
		"100G:5m" : "[BUFFER_PROFILE_TABLE:pg_lossless_100G_5m_profile]"
		... or
		"40000:TOR" : "[BUFFER_PROFILE_TABLE:pg_lossless_100G_5m_profile]"
	},
	"OP": "SET"


For each ethernet port the value of `interface['speed']` is taken from the minigraph and the cable_length is evaluated from the port role (TOR/Spine/??) or can be specified in the minigraph as well (? TBD) 


#### Orchagent
BufferOrch component updates port buffer profile on port parameters change. Buffer profile update is done by changing "profile" parameter in the appropriate BUFFER_PG_TABLE table.  
Currently it is planned to update buffer configuration only on port speed change.  
Existing BUFFER_PG_TABLE updates handler will take care of setting new parameter on the port.  
To handle this event bufferorch uses existing Observer mechanism (PortsOrch will notify about actual speed change)

Alternative #1:  
- subscribe to the PORT_TABLE updates and on port speed change update port's buffer profile
	- pros: it is simpler(?) (it is not, actually) and no changes in other components code
	- cons: changes in APP DB happens before parameters actually applied (pro?). 

In bufferorch handling of BUFFER_PORT_CONFIG_TO_PG_PROFILE_TABLE table includes only storing locally (std::map) a look-up table which helps to convert speed/cable to buffer profile name.

## Open questions
- how to determine cable len? mapping 5/40/300:?/?/?  
  "port type" to cable look-up table? port role? port-to-cable?  
   T0<->Server: 5m  
   T0<->T1: 40m  
   T1<->T2: 300m  
- table to map speed+cable to profile?  
  OK  
- 3-4:lossless is hard coded
- update profile before/after port speed change?
- "default" lossless PG profile?
