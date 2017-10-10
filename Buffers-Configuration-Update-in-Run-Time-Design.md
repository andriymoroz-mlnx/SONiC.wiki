




Initial configuration:
CONFIG_DB:
- speed (minigraph->template->json)
- cable length (minigraph->template->json)
- speed+cable:profile mapping (template/json)
- profiles (template/json)


TODO on speed change:

- release/delete old used PG profile, create/reference new PG profile
- [1] recalculate/update PG pool size
- [2] set new profile on port; [1] create/update BUFFER_PG_TABE in STATE_DB
- [3] recalculates lossless WRED threshold (should be per port?)


[1] Buffer Config Daemon #1

- subscribed to STATE_DB:PORT|<port>. Checks port speed set
- On speed set:
	- determines new PG buffer profile
	- recalculates PG pool size
	- updates port PG profile in STATE_DB


[2] Buffer Config Daemon #2 (bufferorch.cpp?)
- subscribed to STATE_DB

[3] QoS

Since run-time buffer profile update will actually repeat init-time functionality
Suggested:
- buffers.json will add cable length and speed+cable:profile mapping to CONFIG_DB
- remove buffer select logic from buffers.json and move it to orchagent/bufferorch.cpp [3]
- initialization of BUGGER_PG_TABLE:<port> tables will happen when when speed is set. The same code will work every time speed is changed.

