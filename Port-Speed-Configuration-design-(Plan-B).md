# Port Speed Configuration design

## Overview
Port Speed Configuration feature allows user to specify speed for each individual switch port in the minigraph config file.  
To configure port speed, user is required specify a valid port speed value in the platform specific minigraph config file.  
If no speed specified, port will remain configured to the default value specified in SAI profile.  

## General feature design
### Port Speed Configuration Data Flow
Port speed specified in the minigraph will be processed by the interfaces-config script and added to the /etc/network/interfaces file together with the other interface options. Linux uses this file to configure interfaces and send advertising NetLink messages to subscribers. SONiC portsyncd is subscribed to those messages receives interface parameters including speed transfered to PORT_TABLE. portsorch in Orchagent is subscribed to PORT_TABLE changes. It applies settings from the PORT_TABLE to ASIC via SAI.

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

#### Updated interfaces.j2 template
 Interfaces template `sonic-buildimage/files/image_config/interfaces/interfaces.j2` updated to configure interface speed

	{% for interface in minigraph_interfaces %}
	auto {{ interface['attachto'] }}
	allow-hotplug {{ interface['attachto'] }}
	iface {{ interface['attachto'] }} {{ 'inet' if interface['addr'] | ipv4 else 'inet6' }} static
	    mtu 9216
	    address {{ interface['addr'] }}
	    netmask {{ interface['mask'] }}
        link-speed {{ interface['speed'] }}
	#
	{% endfor %}


###### Sample of the produced `interfaces` config file

	auto Ethernet32
	allow-hotplug Ethernet32
	iface Ethernet32 inet static
	    mtu 9216
	    address 10.0.0.16
	    netmask 255.255.255.254
	    link-speed 40000

#### Applying generated configuration on the switch
Json file is applied using swssconfig utility after orchagent start similar to mirror, ipinip and other configs.  

###### An example of the PORT_TABLE content after applying the json:

	127.0.0.1:6379> hgetall PORT_TABLE:Ethernet4
	...
	 7) "admin_status"
	 8) "up"
	 9) "mtu"
	10) "9216"
	11) "speed"
	12) "40000"

#### Portsync daemon update
`portsyncd` should subscribe to port speed change NetLink notifications and write new value to the corresponding `PORT_TABLE` table. If not possible to get speed via NetLink, need to read it using `SIOCETHTOOL` I/O control message. This may need interface driver to be updated to provide this interface.  
TODO: investigate whether Linux sends port speed update NetLink notification or any kind of notification when port's speed changes.

#### NIC driver update
Linux network driver(s) which serve "EthernetXX" devices needs to support ETHTOOL ioctl requests.
If ETHTOOL ioctls not yet implemented need to implement at least `ETHTOOL_GSET` command support.  

#### Orchagent update
Orchagent (portsorch) handles `PORT_TABLE` updates.  
 Function `PortsOrch::doPortTask(Consumer &consumer)` need to be updated to handle port speed updates in `PORT_TABLE` table and set speed on hardware via SAI:

	sai_port_api->set_port_attribute(port, SAI_PORT_ATTR_SPEED = speed)
