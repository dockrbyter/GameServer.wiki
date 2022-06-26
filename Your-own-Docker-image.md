# Write your own Docker image 📄
 **If you want to write your own Docker image feel free to use my SteamCMD base image!**  
[![Docker Pulls](https://img.shields.io/docker/pulls/dockrbyter/steamcmd.svg)](https://hub.docker.com/r/dockrbyter/steamcmd)
[![Image Size](https://img.shields.io/docker/image-size/dockrbyter/steamcmd.svg)](https://hub.docker.com/r/dockrbyter/steamcmd)  


* 🧬 [GitHub Page](https://hub.docker.com/r/dockrbyter/steamcmd) 🧬
* ⚓ [Docker Hub Page](https://hub.docker.com/r/dockrbyter/steamcmd) ⚓

## Preparations ⚙️🪛🔧💻
You will need a computer where you could work on your image. It should have an IDE like VScode installed and you will also need a place to test your image. This could be any Linux machine or on your local computer with Docker Desktop. Last you need the game ID of the game you want to dockerize. Additional you should have a place where you can store your code and image like accounts for GitHub and Docker Hub.  

### Get a template
It's always nice to start from a template. So let's use my Satisfactory Dockerfile.

`wget https://raw.githubusercontent.com/thelamescriptkiddiemax/GameServer/master/Docker/Linux/Satisfactory/dockerfile -outfile dockerfile`  

### Cleanup
Remove all things you don't need from the template.  

`# YOURGAMENAME Dedicated Server
# SteamCMD Base Image
FROM dockrbyter/steamcmd

# Working Directory
WORKDIR "/home/steam"

# RUNs
RUN steamcmd +login anonymous +force_install_dir /home/steam/server +app_update 1690800 +quit
RUN chown -R "steam:steam" "/home/steam/server"

# Copy
COPY startfactory.sh /home/steam/startfactory.sh

# Volume
VOLUME "/home/steam/server"
VOLUME "/home/steam/.config"

# Expose Ports: 
EXPOSE 15777/udp 15000/udp 7779/udp

# Start Satisfactory Server
CMD [ "./startfactory.sh" ]`
