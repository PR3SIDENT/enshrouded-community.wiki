The following file is created when the server first runs, the file is called “enshrouded_server.json”. This is the main configuration file for your Enshrouded server... It contains the following entries:

# Default Config Template
`{

                "name": "Enshrouded Server",

                "password": "",

                "saveDirectory": "./savegame",

                "logDirectory": "./logs",

                "ip": "0.0.0.0",

                "gamePort": 15636,

                "queryPort": 15637,

                "slotCount": 16

}`

# Table of Contents
## name
The name of the dedicated server. You can change it to what you want, but please note: all players can see the names of the servers, please use a non-offensive name for the server.

## password
The password can be defined that players need to enter before being allowed to join the server.

❗ **It is highly recommended to set a password.** ❗

_Every player can see the server and can access it, if no password is set. At this point there is no rights management for the server other than the password. Keen Games will work on better admin tools and rights management in the near future._

## saveDirectory 
By default, the server will save in a subfolder “…/savegame” for the world saved on the dedicated server can be set in the “saveDirectory” setting. 

## logDirectory
If needed, a specific folder for storing log-files can be set in the “logDirectory” setting. If nothing is changed, the server will save the latest log into the directory “…/logs” and archive previous log-files automatically in the folder “…/logs/backup”

## ip
If needed for internal network configurations, the IP of the server can be set in the “ip” setting. If you are hosting on your own equipment locally, the server will be running on your global ip address. https://whatismyipaddress.com (you can find that here).

## gamePort
The default game port is 15636, however you can change this field for your network configuration options should you wish to do so.

## queryPort
The default query port is 15637, however you can change this field for your network configuration options should you wish to do so.

## slotCount
This option allows the definition of the maximum of player slots you want available in the server. The slot count must be a number between 1 and 16. Each slot (player) will increase the impact on the performance of the server.

* In idle state the server process uses ~4.4GB of physical RAM.
* Each player needs up to 100MB of additional RAM.
* In total the server should not use more than 6GB of physical RAM.