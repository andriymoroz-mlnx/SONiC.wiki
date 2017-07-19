## Overview
Switch Buffers Configuration feature allows to distribute buffer memory among the ports in order to guarantee lossless traffic flow.
Current buffers configuration is predefined for the "worst case scenario" and does not take into account particular port settings and conditions.  
Suggested update to the Buffers Configuration assumes dynamic profile selection based on current port parameters to ensure the most efficient buffer memory usage and maximize switch throughput.

## General feature design

Port speed supported: 40G, 50G, 100G  
Cable length supported: 5m, 40m, 300m  

Port speed is explicitly specified in the minigraph configuration file.  
Cable length for each port is determined from the device port role and the port neighbor device role. This is also stored in the minigraph under PngDec/Devices/Device:  

      <Device i:type="ToRRouter">
        <Hostname>str-msn2700-04</Hostname>
        <HwSku>ACS-MSN2700</HwSku>
        <ManagementAddress xmlns:a="Microsoft.Search.Autopilot.NetMux">
           <a:IPPrefix>10.3.147.47</a:IPPrefix>
        </ManagementAddress>
      </Device>

Table below shows mapping of neighbor ports roles to cable length:  

 Device and Neighbor roles        | Cable length
----------------------------------|--------------
 ToRRouter(T0) - Server           |  5m
 ToRRouter(T0) - LeafRouter(T1)   |  40m
 LeafRouter(T1) - SpineRouter(T2) | 300m

Buffers Configuration profiles for all combinations of port speed + cable length should be predefined. Profile for each port is selected basing on port speed and attached cable length. Various buffer configuration is used for lossless PG profiles only.  
Buffers Configuration update will be done in two stages. The first part of the update includes changing of the data model and the buffers configuration json generation. Second part implements port buffer profile update in run time. Update is triggered by the port speed change.

## Components to be updated (Part1)

Changes in Part1 implement port buffers configuration on switch initialization.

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

Existing PG configuration in json file:

	"BUFFER_PG_TABLE:Ethernet0,Ethernet4,Ethernet8,...:3-4": {
	 	"profile" : "[BUFFER_PROFILE_TABLE:pg_lossless_profile]"
	},
	"OP": "SET"

replaced with the jinja2 template:


	{%- set portconfig2profile = {
		'40000_5m'   : 'pg_lossless_40G5m_profile',
		'40000_40m'  : 'pg_lossless_40G40m_profile',
		'40000_300m' : 'pg_lossless_40G300m_profile',

		'50000_5m'   : 'pg_lossless_40G5m_profile',
		'50000_40m'  : 'pg_lossless_40G40m_profile',
		'50000_300m' : 'pg_lossless_40G300m_profile',

		'100000_5m'  : 'pg_lossless_100G5m_profile',
		'100000_40m' : 'pg_lossless_100G40m_profile',
		'100000_300m': 'pg_lossless_100G300m_profile'
		}
	-%}

	{% set ports2cable = {
		'ToRRouter_Server'       : '5m',
		'ToRRouter_LeafRouter'   : '40m',
		'LeafRouter_ToRRouter'   : '40m',
		'LeafRouter_SpineRouter' : '300m',
		'SpineRouter_LeafRouter' : '300m'
		}
	%}

	{% macro cable_length(interface_name, role1, role2) %}
	{{ ports2cable[role1 + '_' + role2] }}
	{%- endmacro %}

	{% set ethernet_interfaces = [ {'name':'Ethernet0', 'speed':'40000'}, {'name':'Ethernet4', 'speed':'50000'}] %}
	{% set switch_role = minigraph_devices[minigraph_hostname]['type'] %}
	
	{% for interface in ethernet_interfaces %}
		{% set nei = '"'+minigraph_neighbors[interface['name']]['name']+'"' -%}
		{% set nei_role = minigraph_devices[nei]['type'] -%}
		{% set port_config = interface['speed'] + '_' + cable_length(interface['name'], switch_role, nei_role) -%}
		{
				"BUFFER_PG_TABLE:{{ interface['name'] }}:3-4": {
				        "profile" : "[BUFFER_PROFILE_TABLE:{{ portconfig2profile[port_config] }}]"
				},
				"OP": "SET"
		}{% if not loop.last %},{% endif %}
	
	{% endfor %}

## Components to be updated (Part #2)

Changes in part #2 implement port buffers configuration in run time.

### Data Model Update

#### New table BUFFER\_PORT\_CONFIG\_TO\_PG\_PROFILE_TABLE
Generated from minigraph's portconfig2profile dictionary:

	"BUFFER_PORT_CONFIG_TO_PG_PROFILE_TABLE": {
		"40000_5m" : "[BUFFER_PROFILE_TABLE:pg_lossless_400005m_profile]"
		"50000_5m" : "[BUFFER_PROFILE_TABLE:pg_lossless_400005m_profile]"
		"100000_5m" : "[BUFFER_PROFILE_TABLE:pg_lossless_100G5m_profile]"
		...
	},
	"OP": "SET"

This table is used to pick buffers profile for port by port speed and cable length.  
Port speed could be read from the PORT_TABLE table (or in update handlers).
TBD: where to get cable length (port role) in run time?
Possible solution:  
On switch configuration stage generate table:

	"BUFFER_PORT_CABLE_LENGTH_TABLE": {
		"Ethernet0" : "5m"
		"Ethernet4" : "5m"
		"Ethernet8" : "40m"
		...
	},
	"OP": "SET"

### Orchagent Update
BufferOrch component updates port buffer profile on port parameters change. Buffer profile update is done by changing "profile" parameter in the appropriate BUFFER_PG_TABLE table.  
Currently it is planned to update buffer configuration only on port speed change.  
Existing BUFFER_PG_TABLE updates handler will take care of setting new parameter on the port.  
To handle this event bufferorch uses existing Observer mechanism (PortsOrch will notify about actual speed change)

Alternative #1:  
- subscribe to the PORT_TABLE updates and on port speed change update port's buffer profile
	- pros: it is simpler(?) (it is not, actually) and no changes in other components code
	- cons: changes in APP DB happens before parameters actually applied (pro?).

Handler of BUFFER_PORT_CONFIG_TO_PG_PROFILE_TABLE table in bufferorch handling includes only storing locally (std::map) a look-up table which helps to convert speed/cable to buffer profile name.

## Open questions
- where to get port role in run time? (bad: cut from old profile name)