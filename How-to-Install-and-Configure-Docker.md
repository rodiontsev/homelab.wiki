How to install Docker
* [Raspberry Pi (32-bit)](https://docs.docker.com/engine/install/raspberry-pi-os/)

* Raspberry Pi (64-bit)&nbsp;&rarr; [Debian](https://docs.docker.com/engine/install/debian/)
1. Uninstall conflicting packages
```bash
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do sudo apt-get remove $pkg; done
```
2. Set up Docker's `apt` repository
```bash
# Add Docker's official GPG key:
sudo apt-get update

sudo apt-get install ca-certificates curl

sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
```
3. Install the Docker latest packages
```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
4. Verify the installation 
```bash
sudo docker run hello-world
```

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