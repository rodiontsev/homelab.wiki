[How to install Docker on Raspberry Pi](https://docs.docker.com/engine/install/raspberry-pi-os/)

[How to manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)
1. Create the docker group
```bash
sudo groupadd docker
```
2. Add the user to the docker group 
```bash
sudo usermod -aG docker $USER
```
3. Activate the changes to groups
```bash
newgrp docker
```
4. Verify that the docker commands can be run without sudo
```bash
docker run hello-world
```