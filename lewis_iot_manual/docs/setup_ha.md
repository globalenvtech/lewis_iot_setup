---
authors: 
  - Kian Wee Chen
date: 2026-12-04
---
# Installing Home Assistant (HA) on your RaspberryPi (RPI)-Based Computer

## Install Docker on your system
The guide is written based on the instructions provided by official Docker website [here](https://docs.docker.com/engine/install/debian/)

1. Remove any old Docker installations. If your RPI computer is new, this will probably tell you none of this packages are installed.
    ```
    sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-doc docker-buildx podman-docker containerd runc | cut -f1)
    ```

2. Add the Docker apt repository to your RPI OS.
    ```
    # Add Docker's official GPG key:
    sudo apt update
    sudo apt install ca-certificates curl
    sudo install -m 0755 -d /etc/apt/keyrings
    sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
    sudo chmod a+r /etc/apt/keyrings/docker.asc

    # Add the repository to Apt sources:
    sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
    Types: deb
    URIs: https://download.docker.com/linux/debian
    Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
    Components: stable
    Architectures: $(dpkg --print-architecture)
    Signed-By: /etc/apt/keyrings/docker.asc
    EOF

    sudo apt update
    ```
3. Install Docker.
    ```
    sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    ```

4. Check the version of Docker installed.
    ```
    docker -v
    ```

## Install Home Assistant (HA) on your RPI
The guide is written based on the instructions provided by official HA website [here](https://www.home-assistant.io/installation/raspberrypi-other/#install-home-assistant-container)

1. Create a folder on your home directory to store your config file.
    ```
    mkdir ~/ha_config
    ```

2. Install HA container with the following command.
    ```
    sudo docker run -d \
    --name homeassistant \
    --privileged \
    --restart=unless-stopped \
    --stop-timeout 60 \
    -e TZ=America/New_York \
    -v ~/ha_config:/config \
    -v /run/dbus:/run/dbus:ro \
    --network=host \
    ghcr.io/home-assistant/home-assistant:stable
    ```
3. Once it is installed, check if the container is running with the following command.
    ```
    sudo docker ps 
    ```
    You should see the HA container running from the result.
    ```
    CONTAINER ID   IMAGE                                          COMMAND   CREATED         STATUS              PORTS     NAMES
    54dfds1f231   ghcr.io/home-assistant/home-assistant:stable   "/init"   7 minutes ago   Up About a minute             homeassistant
    ```
4. You can access the HA through a website. First you need to know the hostname of your RPI. Launch raspi-config with the following command.
    ```
    sudo raspi-config
    ```
    Go to System Options -> Hostname you will see the hostname of the RPI. Now you can visit the HA website by going to the browser and typing in the following url. Remember to change HOSTNAME to the actual hostname of your RPI.
    ```
    http://HOSTNAME.local:8123/onboarding.html
    ```
## Onboarding your HA
The guide is written based on the instructions provided by official HA website [here](https://www.home-assistant.io/getting-started/onboarding/)

