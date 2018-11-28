## Scope

Changes in portsyncd daemon to finish implementation of the idea described here: https://github.com/Azure/sonic-buildimage/issues/2047#issuecomment-423681870

*1. portsyncd should read lane information read from config_db directly*

*2. if config_db exists, we should not read from port_configini.*

\#1 is already implemented.
so this change is about #2

handlePortConfigFromConfigDB returned type - bool
  true - if config found (there is table PORT which has some keys)
  false - otherwise

port config usage logic change:

        if (!port_config_file.empty())
        {
            handlePortConfigFile(p, port_config_file, warm);
        }
        else 
        {
            handlePortConfigFromConfigDB(p, cfgDb, warm);
        }

Change to:

        if (!handlePortConfigFromConfigDB(p, cfgDb, warm))
        {
            // if port config is missing in ConfigDB
            // attempt to use port_config.ini
            if (!port_config_file.empty())
            {
                handlePortConfigFile(p, port_config_file, warm);
            }
        }

and update `handlePortConfigFromConfigDB`:

        bool handlePortConfigFromConfigDB(ProducerStateTable &p, DBConnector &cfgDb, bool warm)
        {
            cout << "Get port configuration from ConfigDB..." << endl;
        
            Table table(&cfgDb, CFG_PORT_TABLE_NAME);
            std::vector<FieldValueTuple> ovalues;
            std::vector<string> keys;
            table.getKeys(keys);
        
            if (keys.empty())
            {
                cout << "No port configuration in ConfigDB" << endl;
                return false;
            }
        
            ...

            return true;
        }


## Tests

Tested the change described above on the latest master. It works fine for usual sonic-to-sonic upgrade:

    sonic_installer install new-sonic-image.bin
    reboot

Configuration is broken (returns to image default) again after `'config load_minigraph'` but this is probably expected when we intentionally abandon current config and regenerate it form minigraph.

## Concerns
Issue from Jipan Yang:  
Incremental config update for port should be unified (https://github.com/Azure/sonic-swss/issues/658)  
stcheng self-assigned this 24 days ago
