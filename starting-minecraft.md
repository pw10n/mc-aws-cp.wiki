### better way ... 
http://minecraft.gamepedia.com/Tutorials/Server_startup_script

### less than idea way of doing it...

see http://minecraft.gamepedia.com/Tutorials/Ubuntu_startup_script
Upstart: http://upstart.ubuntu.com/cookbook/#startup

```
# description "start and stop the minecraft server"

start on runlevel [2345]
stop on runlevel [^2345]

console log
chdir /srv/cloudcraft
setuid minecraft
setgid minecraft

respawn
respawn limit 20 5

exec /usr/bin/java -Xms1024M -Xmx2048M -jar minecraft_server.jar nogui
```
