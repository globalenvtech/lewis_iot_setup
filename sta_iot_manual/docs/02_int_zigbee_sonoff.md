---
authors: 
  - Kian Wee Chen
date: 2026-12-10
---
# Zigbee Integration with Sonoff Zigbee Adapter and Sonoff AirGuard TH Pressure Sensor

## Install Sonoff Zigbee Adapter with Zigbee Home Automation (ZHA) Integration
- Useful guides for Sonoff Dongle Plus MG24 [Link](https://dongle.sonoff.tech/support/dongle-pmg24/)

1. Plug in the Zigbee adapter to the usb port of your RPI controller. We are using the [SONOFF Zigbee/Thread USB Dongle | Dongle Plus MG24](https://sonoff.tech/en-us/products/sonoff-zigbee-thread-usb-dongle-dongle-plus-mg24).

2. Check which USB port the adapter is plugged into by executing this command on the RPI that is running your HA container.
    ```
    ls -l /dev/serial/by-id/
    ```
    You should see something like this:
    ```
    lrwxrwxrwx 1 root root 13 Dec  7 21:38 usb-SONOFF_SONOFF_Dongle_Plus_MG24_xxxxnx -> ../../ttyUSB0
    ```
3. Go to your ha_install/compose.yml file when you setup your HA. Add in the following line.
    ```
    devices:
      - /dev/serial/by-id/YOUR_SONOFF_ID_SHOWN_IN_PREVIOUS_STEP:/dev/ttyUSB0
    ```
    Your final ha_install/compose.yml should look like this.
    ```                                                   M     
    services:
        homeassistant:
            container_name: homeassistant
            image: "ghcr.io/home-assistant/home-assistant:stable"
            privileged: true
            restart: unless-stopped
            stop_grace_period: 60s
            environment:
                - TZ=America/New_York
            volumes:
                - YOUR_DIRECTORY/ha_config:/config
                - /run/dbus:/run/dbus:ro
            devices:
                - /dev/serial/by-id/YOUR_SONOFF_ID_SHOWN_IN_PREVIOUS_STEP:/dev/ttyUSB0
            network_mode: host
    ```

4. Remove the container and start it up with the new compose.yml file.
    ```
    sudo docker compose down
    sudo docker compose up -d
    ```

5. Once you restart, HA should detect the Zigbee adapter. Go to Settings -> Device and services. You should be able to see the it on the page. Click on Add and follow the instruction to configure the adapter. Choose 'Set up automatically (recommended)'
:::{figure} ../_static/ha_zigbee_discover.png
:width: 100%
:::

6. Once configured. You will see the the adapter listed under the Configured category. Click on it and you will see the Sonoff device listed under it.
:::{figure} ../_static/ha_zigbee_configured.png
:width: 100%
:::

## Connect Zigbee Sonoff AirGuard TH Pressure sensor through ZHA

We will be integrating this sensor: [Sonoff AirGuard TH Pressure sensor](https://sonoff.tech/en-us/products/sonoff-airguard-th-pressure-zigbee-temperature-humidity-air-pressure-sensor-snzb-02m)

1. Turn on the sensor. Press on the pairing button for 5 seconds, the LED should be flashing slowly. Refer to its manual for more information [Link](https://cdn.shopify.com/s/files/1/0742/9963/8001/files/User_Manual_SNZB-02M_EN_V1.0.pdf?v=1784087983).

2. Once the sensor is in pairing mode go to your HA homepage -> Settings -> Devices & services -> Zigbee Home Automation -> SONOFF Dongle Plus MG24 -> Add devices via this device.
:::{figure} ../_static/ha_add_devs.png
:width: 100%
:::

3. It should be able to find the device and pair with it. 
:::{figure} ../_static/ha_dev_success.png
:width: 100%
:::

4. Check out the sensor at HA homepage -> Settings -> Devices & services -> Zigbee Home Automation -> SONOFF SNZB-02M. Under the sensor tab you will see Humidity, Pressure and Temperature. Click on each to look at the trending data.
:::{figure} ../_static/ha_temp.png
:width: 100%
:::

## Changing the reporting interval for Zigbee Sonoff AirGuard TH Pressure sensor
This guide is written based on this [post](https://discuss.3reality.com/d/261-adjusting-reporting-interval-for-smart-plug-gen2-zha)

1. On your HA Homepage go to Settings -> Marketplace. Search for 'ZHA Toolkit'. Click on 'ZHA Toolkit - Service for advanced Zigbee Usage' and install the integration. After you install ZHA Toolkit restart your HA.

2. You need to enable your ZHA Toolkit. Go to the configuration.yaml file stored in your config folder when you install HA from the previous section: [](./01_setup_ha.md#install-home-assistant-ha-on-your-rpi). Open the file and add an extra line to the file as shown in the instruction [here](https://github.com/mdeweerd/zha-toolkit#enabling-zha-toolkit). Restart HA.
    ```
    zha_toolkit:
    ```
    Your configuration.yaml file should look like this as a whole.
    ```
    # Loads default set of integrations. Do not remove.
    default_config:

    # Load frontend themes from the themes folder
    frontend:
    themes: !include_dir_merge_named themes

    automation: !include automations.yaml
    script: !include scripts.yaml
    scene: !include scenes.yaml
    zha_toolkit:
    ```
3. Get the IDs of the temperature sensor so that we can check its reporting interval. 
- First go to Settings -> Devices & services -> Zigbee Home Automation -> Sonoff-SNZB-02M. 
- Beside the 'Reconfigure' button click on the 3 dots -> Manage Zigbee device. 
- Click on the 'Change cluster'-> TemperatureMeasurement. 
- Select 'measured_value' on the 'Attributes of the selected cluster'. 
- Take note of the HEX values highlighted below. Copy them and convert them to DEC using any online converter, e.g. [Online HEX to DEC converter](https://www.rapidtables.com/convert/number/hex-to-decimal.html). 0x0402 = 1026, 0x0000 = 0
:::{figure} ../_static/ha_temp_attr.png
:width: 100%
:::

4. Check the reporting interval of the temperature sensor. Go to Settings -> Tools -> Actions. Fill in the following parameters. Before clicking on 'Perform Action', press the pairing button on the Sonoff sensor to wake it up.
    ```
    Actions: Read Report Configuration
    Device References: Temperature SONOFF SNZB-02M # the name you have given to your sensor
    Target Cluster 1026 # the id we obtained from the previous step
    Attribute Id or Name: 0 # the id we obtained from the previous step
    ```
5. You will get a response. Pay attention to the min_interval, max_interval and reportable_change under the result_conf.
    - min_interval: the minimum seconds between reporting. 
    - max_interval: the maximum seconds between reporting. This means that the sensor will at least report every 900s in this case. Sometimes it will longer as this is a 'sleepy' sensor that is on battery.
    - reportable_change: the minimum change in value that will trigger a reporting. However if the previous reporting is less than the min_interval, no reporting will be done. For temperature it is in a hundredth of a degree Celsius.
    ```
    result_conf:
    - cluster: Temperature Measurement
        cluster_id: '0x0402'
        ep: 1
        attr_id: '0x0000'
        direction: 0
        status: 0
        type: '0x29'
        min_interval:
        - 30
        max_interval:
        - 900
        reportable_change:
        - 50
        attr: measured_value
    ```
6. Change the reporting interval. Go to Settings -> Tools -> Actions. Fill in the following parameters. Before clicking on 'Perform Action', press the pairing button on the Sonoff sensor to wake it up.
     ```
    Actions: Configure Attribute Reporting
    Device References: Temperature SONOFF SNZB-02M # the name you have given to your sensor
    Endpoint ID: 1
    Target Cluster 1026
    Attribute Id or Name: 0
    Minimum Report Interval: 30
    Maximum Report Interval: 60
    Minimum Reportable Change: 50
    ```
7. You will get a response. If the action is success you will see the following in the result_conf. 
    ```
    result_conf:
    - status: 0
        status_name: SUCCESS
        attribute_id: 0
        attribute_name: measured_value
    ```

8. Check the reporting interval. Go to the sidebar History -> Add target -> Temperature SONOFF SNZB-02M. Look at the reporting interval. You can also repeat step 5 to check the reporting interval.