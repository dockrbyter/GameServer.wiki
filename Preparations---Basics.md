# Server
You will need some kind of server. I would recommed an Ubuntu VM from a cloud provider, if you don't allready have a server. For testing you could also run the game servers on your personal computer, but for productive systems thaths stupid :D

## LAN vs WAN / Server Location
Depending on where your server is located, you my have to perform some network configuration like port forewardings and stuff like that. If you want to run this machine at home just for you and your room mates your server will need an OS and an IP and you're good to go. If you want to make it accessible from the internet you have to configure port forewardings for each server instance you want to host. On a cloud priver machine you free from that.

## Data Persistence
Game server usually consist of three parts: binaries, config files and savegames. Binaries are the program files of the game server, config files define how the server should run and a savegame is a file or a directory where you game and player states are stored. The binaries could easy restored with a new installation, but you will cry if you louse your configs and savegames. **SO MAKE SHURE YOU HAVE A BACKUP FOR THESE FILES!** Some Docker container will write their binaries on their Docker host, some will keep them inside the container. But all Docker containers will write some data on their host if you start the container correctly.

## Data Structure
Keep things clean! Store your files at locationas where you could find them in a month, or a year. Try to use patterns for your locations so thats allways clear where the stuff is... Here an example:

```
  /docker/
          game1/
                instance1/
                           binaries/
                           savedata/
                           docker-compose.yml
                instance2/
                           binaries/
                           savedata/
                           docker-compose.yml
          game2/
                instance1/
                           binaries/
                           savedata/
                           docker-compose.yml
          game3/
                instance1/
                           binaries/
                           savedata/
                           docker-compose.yml
                instance2/
                           binaries/
                           savedata/
                           docker-compose.yml
                instance3/
                           binaries/
                           savedata/
                           docker-compose.yml
```


## Settings / Mods
It's nice to make a game server unique, so you could offer your players the best experience in your worlds. For the best results you shuold always view the own wiki of the game you want to host. All my game servers including the Docker images are full mod compatible. Handle mods on Docker images just like on regular installations but inside the data directory you created for the container.

### Mod Warning
**Mods could always cause problems and my damge your savegame!** Bevore you enable a mod you should always read the comments from your download source. Does other admins run this mod flawless? Is the mod up to date? How often get this mod updates? Consider these things. Best practise for mods:
1. Setup a new server and make shure its up to date
2. Make your settings in the config files
3. Install your mods
4. **Test everything**
5. Start a new savegame with these configs
6. Make a backup