# Write your own Docker image 📄
 **If you want to write your own Docker image feel free to use my SteamCMD base image!**  
[![Docker Pulls](https://img.shields.io/docker/pulls/dockrbyter/steamcmd.svg)](https://hub.docker.com/r/dockrbyter/steamcmd)
[![Image Size](https://img.shields.io/docker/image-size/dockrbyter/steamcmd.svg)](https://hub.docker.com/r/dockrbyter/steamcmd)  


* 🧬 [GitHub Page](https://hub.docker.com/r/dockrbyter/steamcmd) 🧬
* ⚓ [Docker Hub Page](https://hub.docker.com/r/dockrbyter/steamcmd) ⚓

### Preparations ⚙️🪛🔧💻
You will need a computer where you could work on your image. It should have an IDE like VScode installed and you will also need a place to test your image. This could be any Linux machine or on your local computer with Docker Desktop. Last you need the game ID of the game you want to dockerize. Additional you should have a place where you can store your code and image like accounts for GitHub and Docker Hub.  

### Get a template
It's always nice to start from a template. So let's use my [Satisfactory Dockerfile](https://github.com/thelamescriptkiddiemax/GameServer/tree/master/Docker/Linux/Satisfactory).

```
wget https://raw.githubusercontent.com/thelamescriptkiddiemax/GameServer/master/Docker/Linux/Satisfactory/dockerfile -outfile dockerfile
```

#### Template
```
# Satisfactory Dedicated Server
#
# https://github.com/thelamescriptkiddiemax/
#-----------------------------------------------------------------------------------------------------------------------------------------------------------
# SteamCMD Base Image
FROM dockrbyter/steamcmd
#-----------------------------------------------------------------------------------------------------------------------------------------------------------
# Label
LABEL image.authors="Max"
LABEL description="Satisfactory Dedicated Server"
LABEL "other"="https://github.com/thelamescriptkiddiemax"
#-----------------------------------------------------------------------------------------------------------------------------------------------------------

# Working Directory
WORKDIR "/home/steam"

# RUNs
RUN steamcmd +login anonymous +force_install_dir /home/steam/server +app_update 1690800 +quit
RUN chown -R "steam:steam" "/home/steam/server"

# Copy
COPY startfactory.sh /home/steam/startfactory.sh

#-----------------------------------------------------------------------------------------------------------------------------------------------------------

# Volume
VOLUME "/home/steam/server"
VOLUME "/home/steam/.config"

# Expose Ports: 
EXPOSE 15777/udp 15000/udp 7779/udp

#-----------------------------------------------------------------------------------------------------------------------------------------------------------

# Start Satisfactory Server
CMD [ "./startfactory.sh" ]
```

#### Cleanup
Remove all things you don't need from the template.  

```
# YOURGAMENAME Dedicated Server
# SteamCMD Base Image
FROM dockrbyter/steamcmd

# Working Directory
WORKDIR "/home/steam"

# RUNs
RUN steamcmd +login anonymous +force_install_dir /home/steam/server +app_update YOURGAMEID +quit
RUN chown -R "steam:steam" "/home/steam/server"

# Copy
COPY startfactory.sh /home/steam/startfactory.sh

# Persist Data
VOLUME "/home/steam/server"
VOLUME "/PATH/TO/ADDITIONAL/DATA/DEPENDING/ON/YOUR/GAME"

# Expose Ports: 
EXPOSE PORT1/PROTOCOL PORT2/PROTOCOL PORT3/PROTOCOL

# Start Satisfactory Server
CMD [ "./STARTSCRIPT.sh" ]
```

#### Edit the uppercase letters
Now compare the original with the cleaned template. You will see that the file is much smaller now and that some things are in uppercase. Read the instructions of your desired game which diretories and ports it needs and adjust your dockerfile like that.

### Start script
A game server needs some parameters to start up. The most common way to start to pass this parameters to the binary is to use a start script. So let's take my [Satisfactory start script](https://github.com/thelamescriptkiddiemax/GameServer/blob/master/Docker/Linux/Satisfactory/startfactory.sh) as template.

```
wget https://raw.githubusercontent.com/thelamescriptkiddiemax/GameServer/master/Docker/Linux/Satisfactory/startfactory.sh -outfile startfactory.sh
```

#### Start script template
```
#!/bin/bash

set -e

steamcmd +login anonymous +force_install_dir /home/steam/server +app_update 1690800 +quit
chown -R "steam:steam" "/home/steam/server"

/home/steam/server/FactoryServer.sh -multihome=0.0.0.0 -Port=7779
```

#### Clean the start script
```  
#!/bin/bash

set -e

steamcmd +login anonymous +force_install_dir /home/steam/server +app_update YOURGAMEID +quit
chown -R "steam:steam" "/home/steam/server"

/home/steam/server/PATH/TO/BINARY -PARAMETER1 -PARAMETER2 -PARAMETER3
```  

#### Edit the start script
And now edit the uppercase part according to your desired games wiki page -RTFM. Save your start script in the same directory as your dockerfile.  

### Docker build / Docker run
Now you're ready to run the docker build command from the directory where you saved your dockerfile and start script. After that you may have to run and rebuild it a few times until everything is working fine.  
`docker build -t winsteamcmd . `  
`docker run -it YOURCONTAINERNAME `  

Have fun and good luck with your images! ⚓📄🧬  
