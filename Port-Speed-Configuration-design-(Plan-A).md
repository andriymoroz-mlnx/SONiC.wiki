# Port Speed Configuration design

## Overview
Port Speed Configuration feature allows user to specify speed for each individual switch port in the minigraph config file.  
To configure port speed, user is required specify a valid port speed value in the platform specific minigraph config file.  
If no speed specified, port will remain configured to the default value specified in SAI profile.  

## General feature design
### Port Speed Configuration Data Flow
Port speed specified in the minigraph will be processed by the `sonic-cfggen` which using a ports configuration template will generate port configuration json file. Json file is applied using swssconfig utility after orchagent start, similar to mirror, ipinip and other configs.  
Command to be executed in the run-time to fetch port properties from the minigraph and create a ports configuration json file.  

    sonic-cfggen -m /etc/sonic/minigraph.xml -t /usr/share/sonic/templates/ports_config.json.j2 > /etc/swss/config.d/ports_config.json

### Components to be updated
#### Minigraph changes
Port speed property is specified in the corresponding platform specific xml file.  
File location: `sonic-mgmt/ansible/minigraph`  
In the XML hierarchy speed is under ```DeviceInfos/DeviceInfo/EthernetInterfaces/EthernetInterface```  
XML tag to set speed is ```Speed```.  
Speed should be specified in Mbits per second. E.g. for 100G need to specify 100000.  

###### Sample of the minigraph with the speed set for port Ethernet1:

	...
	<DeviceInfos>
	...
		<DeviceInfo>
			<EthernetInterfaces>
				...
				<EthernetInterface>
					<InterfaceName>Ethernet1/1</InterfaceName>
					...
					<Speed>40000</PortSpeed>
					...
				</EthernetInterface>
				...
			</EthernetInterfaces>
		</DeviceInfo>
	</DeviceInfos>

#### Ports configuration JSON
 Template location and name is `sonic-buildimage/dockers/docker-orchagent/ports_config.json.j2`

###### Sample of the ports configuration template:

	[
	{% for interface in interface_aux_properties %}
	    {
	        "PORT_TABLE:{{ interface['name'] }}": {
	            "speed": "{{ interface['speed'] }}",
	        },
	        "OP": "SET"
	    }
	{% endfor %}
	]



###### Sample of the produced ports_config.json

	[
	    {
	        "PORT_TABLE:Ethernet100": {
	            "speed": "100G",
	        },
	        "OP": "SET"
	    },
	    {
		...
	    }
	]


#### Applying generated configuration on the switch
Json file is applied using swssconfig utility after orchagent start similar to mirror, ipinip and other configs.  
TODO: check swssconfig does not overwrite existing table but updates it.
DONE: verified: it doesn't. Data updated.

###### An example of the PORT_TABLE content after applying the json:

	127.0.0.1:6379> hgetall PORT_TABLE:Ethernet100
	...
	 7) "admin_status"
	 8) "up"
	 9) "mtu"
	10) "9216"
	11) "speed"
	12) "40000"

#### Orchagent update
Orchagent (portsorch) handles `PORT_TABLE` updates.  
 Function `PortsOrch::doPortTask(Consumer &consumer)` need to be updated to handle port speed updates in `PORT_TABLE` table and set speed on hardware via SAI:

	sai_port_api->set_port_attribute(port, SAI_PORT_ATTR_SPEED = speed)
