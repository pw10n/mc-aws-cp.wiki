* https://github.com/andrewrk/node-minecraft-protocol
* http://wiki.vg/Protocol
* http://wiki.vg/Authentication
* http://wiki.vg/Server_List_Ping#Ping_Process
* http://wiki.vg/Protocol_FAQ#What.27s_the_normal_login_sequence_for_a_client.3F

### Notes
Offline Mode:
* update dns record to point to minecontrol server (happens on server shutdown)
* minecontrol advertises the server
* when logon request is received, boot the server and dns record will be updated.
* proxy requests to the server until things work themselves out