get latest server file from:  https://feed-the-beast.com/modpacks/server-files

mkae a new folder for the version.  eg: mkdir direwolf180
cd to that folder and execute the server download:  eg:  curl -JLO "https://api.modpacks.ch/public/modpack/119/11393/server/linux" && chmod +x serverinstall_119_11393

remove unwanted mods:
* cyclic
* growthcraft

start the server.   ./start.sh
replace/edit server.properties file
* difficulty: hard

gamerule announceAdvancements false

