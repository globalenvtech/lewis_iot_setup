---
authors: 
  - Kian Wee Chen
date: 2026-12-10
---
# Thread Integration with Sonoff Dongle Plus MG24
This guide is written based on these resources:
- [Running OpenThread Border Router & Matter Server in Docker for Home Assistant](https://tutorialfactory.org/en/tutorial/complete-guide-running-openthread-border-router-matter-server-docker-home-assistant)
- [Home Assistant: Docker OpenThread Border Router](https://github.com/ownbee/hass-otbr-docker)
    - [Integrating Thread with HA container](https://blog.maxaller.name/engineering/2025/08/10/thread-matter-home-assistant-docker.html)
- [Instruction to integrate Thread in HA with Sonoff Dongle](https://forum.ewelink.cc/t/matter-over-thread-on-home-assistant-with-sonoff-dongle/207864)
- [Aqara Climate Sensor HA Zigbee Integration](https://privatehomelab.com/aqara-climate-sensor-w100-zigbee2mqtt-home-assistant/)


1. Go to the Sonoff Web App to flash OpenThread firmware. Make sure you are using Google Chrome. Access the webapp [here](https://dongle.sonoff.tech/sonoff-dongle-flasher/). Plug in your Sonoff Dongle Plus MG24 (PMG24) into your computer.
    - The original Sonoff Dongle PMG24 should be flashed with Zigbee NCP 9.1.1
    - Flash the OpenThread RCP -> Sonoff -> 2.4.4 # or any version that is currently the most up to date and stable

2. Configure your RPI to support IPv6. Execute these commands accordingly.
    ```
    sudo sysctl -w net.ipv6.conf.all.disable_ipv6=0
    sudo sysctl -w net.ipv6.conf.all.forwarding=1
    sudo sysctl -w net.ipv6.conf.default.forwarding=1
    sudo sysctl -w net.ipv6.conf.all.accept_ra=2
    sudo sysctl -w net.ipv6.conf.all.accept_ra_rt_info_max_plen=64
    ```

3. Create a config file so that the modification is permanent.
    ```
    sudo tee /etc/sysctl.d/99-otbr-ipv6.conf <<EOF
    net.ipv6.conf.all.disable_ipv6=0
    net.ipv6.conf.all.forwarding=1
    net.ipv6.conf.default.forwarding=1
    net.ipv6.conf.all.accept_ra=2
    net.ipv6.conf.all.accept_ra_rt_info_max_plen=64
    EOF
    ```
    Reload the configuration.
    ```
    sudo sysctl --system
    ```

4. List all the network interfaces with the following command the name after dev will be your primary interface:
    ```
    ip route show default
    ```
    Find your network interface thats UP and not lo, docker*, or veth*. It will typically be eth0 (traditional naming), enlps0 (ubuntu), ens18 (VMware/cloud instance). You will need to know this for later configuration. Check the interface addresses with the following command.
    ```
    ip -6 addr show dev enp1s0 # YOUR MAIN INTERFACE
    ```

5. Check which USB port the adapter is plugged into by executing this command on the RPI. Take a note of the result that look something like this e.g. usb-SONOFF_SONOFF_Dongle_Plus_MG24_... ... ...-if00-port0
    ```
    ls -l /dev/serial/by-id/
    ```

6. Create OpenThread Border Router (OTBR) environment list configuration file as otbr-env.list. Create a otbr_config directory:
    ```
    mkdir ~/otbr_config
    ```
    - cd into the directory and paste the content into it which will be used by the OTBR docker container later.
    ```
    cd ~/otbr_config
    ``` 
    ```
    OT_RCP_DEVICE=spinel+hdlc+uart:///dev/radio?uart-baudrate=115200
    OT_INFRA_IF=enp1s0 # change the variable according to what you find out in step 4 
    ```

7. Create the docker compose file in a new directory name otbr_install. 
    ```
    mkdir ~/otbr_install
    ```
    - cd into the directory and create a compose.yaml file. Copy and paste the following content into the file and change the parameter accordingly.
    ```
    cd ~/otbr_install
    nano compose.yaml
    ```
    ```
    services:
        otbr:
            image: openthread/border-router:latest
            container_name: otbr
            restart: unless-stopped
            network_mode: host
            privileged: true
            cap_add:
            - NET_ADMIN
            - NET_RAW
            environment:
            - OT_WEB_LISTEN_PORT=8050
            - OT_WEB_LISTEN_ADDR=0.0.0.0
            env_file:
            - /YOUR_OTBR_CONFIG_FOLDER/otbr-env.list
            volumes:
            - /dev/net/tun:/dev/net/tun
            - /YOUR_OTBR_CONFIG_FOLDER/otbr-data:/data
            devices:
            - /dev/serial/by-id/WHAT_YOU_FOUND_IN_STEP5:/dev/radio

        matterjs-server:
            container_name: matterjs-server
            image: ghcr.io/matter-js/matterjs-server:latest
            read_only: true
            environment:
            - LISTEN_ADDRESS=127.0.0.1
            network_mode: host
            restart: unless-stopped
            volumes:
            - /YOUR_OTBR_CONFIG_FOLDER/matterjs-data:/data
    ```

8. Run the containers. Go to http://<your-host-ip>:8050 to check if the router is up.
    ```
    sudo docker compose up -d
    ```

9. In the web UI. At the side panel go to Status. You will see that RCP Status: disabled and WPAN service: offline. Go to Side Panel -> Form. Change the variables as required and click on 'FORM'. A Thread network will be form. Now go back to Status there will be many more parameters. Look for RCP State: leader and WPAN Service: associated.

10. Integrate with HA. Go to HA web interface. Go to Settings -> Devices and settings -> Add integration. Search for OpenThread Border Router. Enter the following URL and you will create an OpenThread Border Router configuration. Your OTBR container must be on the same RPI as your HA container.
    ```
    http://127.0.0.1:8081
    ```

11. Add Thread integration. Go to Settings -> Devices and settings -> Thread in the configured panel. If not in the panel go to Add integration to add Thread integration. Click on Thread -> Gear Icon. Set the Thread network you form with your OTBR as your preferred network. 

12. Add Matter integration. Go to Settings -> Devices and settings -> Add integration -> Matter. When prompted enter 'ws://localhost:5580/ws'. It should connect. If it does not connect, check the matterjs-server container:
    ```
    sudo docker logs matterjs-server
    ```
    - If there this error it means that the user do not have permission to create folder permission:
    ```
    FATAL  MatterServer         Server failed to start /data/config: EACCES: permission denied, mkdir '/data/config'
    ```
    - Check host directory 
    ```
    sudo docker inspect matterjs-server --format '{{range .Mounts}}{{if eq .Destination "/data"}}{{.Source}}{{end}}{{end}}'
    ```
    - check the user id that is running the container
    ```
    docker inspect matterjs-server --format '{{.Config.User}}'
    ```
    - Grant ownership to the user with the following command. Replace /path/to/host/data to the actual path from previous step. Replace 1000:1000 with the user id gotten from the previous step.
    ```
    sudo chown -R 1000:1000 /path/to/host/data
    ```
    - restart the container and check the log and make sure the server is running successfully.
    ```
    sudo docker restart matterjs-server
    ```