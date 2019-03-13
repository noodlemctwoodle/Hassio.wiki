![Philips Hue](https://raw.githubusercontent.com/noodlemctwoodle/hassio/master/www/github/logo-hue.png)

Philips Hue are some of the most reliable and user configurable light sources on the market. Although they dont come cheap, once you have made the initial investment into your home, they are just set and forget and work seamlessly either by using your everyday mains power wall switch or by using one of the various switches Philips Hue or friends of Hue offer.

These are some of the devices I have configured in Hassio

|[Color GU10](https://www2.meethue.com/en-gb/p/hue-white-and-color-ambiance-single-bulb-gu10/8718696485880)   |[White GU10](https://www2.meethue.com/en-gb/p/hue-white-ambiance-single-bulb-gu10/8718696598283)    | [Color E27](https://www2.meethue.com/en-gb/p/hue-white-and-color-ambiance-single-bulb-e27/8718696592984)   | [Color B22](https://www2.meethue.com/en-gb/p/hue-white-and-color-ambiance-single-bulb-b22/8718696593073)   | 
|:---:|:---:|:---:|:---:|
| <img src="https://www.assets.lighting.philips.com/is/image/PhilipsLighting/18d62e4027a84a858c0aa9f400b4c1bc?wid=1280&hei=1280&$pnglarge$" width="100" height="100" />  | <img src="https://www.assets.lighting.philips.com/is/image/PhilipsLighting/45a1a76194bf4afaad6da9f400b50a5c?wid=1280&hei=1280&$pnglarge$" width="100" height="100" />  | <img src="https://www.assets.lighting.philips.com/is/image/PhilipsLighting/7b89528a23d142509de2a9b900a5bd12?wid=1280&hei=1280&$pnglarge$" width="100" height="100" />   | <img src="https://www.assets.lighting.philips.com/is/image/PhilipsLighting/47cad53d131e40228777a9f400b4fd0d?wid=1280&hei=1280&$pnglarge$" width="100" height="100" />  |

| [Motion sensor](https://www2.meethue.com/en-gb/p/hue-motion-sensor/8718696595190)   | [Dimmer switch](https://www2.meethue.com/en-gb/p/hue-dimmer-switch/8718696743157)   | [Bloom table lamp](https://www2.meethue.com/en-gb/p/hue-white-and-color-ambiance-bloom-table-lamp/7299760PU)    | [Color LightStrip](https://www2.meethue.com/en-gb/p/hue-white-and-color-ambiance-white-and-color-ambiance-lightstrip-plus/7190155PH)   | 
|:---:|:---:|:---:|:---:|
| <img src="https://www.assets.lighting.philips.com/is/image/PhilipsLighting/699be3c2b7234c5aa862a9b900a4fa28?wid=1280&hei=1280&$pnglarge$" width="100" height="100" />   | <img src="https://www.assets.lighting.philips.com/is/image/PhilipsLighting/a284f88bf56942ad9a99a9b900a4f4c3?wid=1280&hei=1280&$pnglarge$" width="100" height="100" />    | <img src="https://www.assets.lighting.philips.com/is/image/PhilipsLighting/5d160d4a76464ae194eea9f400b47d03?wid=1024&hei=1024&$pnglarge$" width="100" height="100" />    | <img src="https://www.assets.lighting.philips.com/is/image/PhilipsLighting/fb4a057db14b401eae2ba9b900a519cc?wid=1280&hei=1280&$pnglarge$" width="100" height="100" />   |

## Official Documentation 

[Home Assistant Documentation](https://www.home-assistant.io/components/hue/)

## Hue Custom Component (Sensors and Switches)
Philips Hue Sensors are controlled in Home Assistant using the [Hue Sensor Custom Component](https://github.com/robmarkcole/Hue-sensors-HASS). 

When you install the custom component the configuration needs to match the folder structure where the component is located in the backend folder structure.

If directory is named `custom_components/huesensor` you need to use `- platform: huesensor` in your YAML configuration files. Further information on this can be found in the config below:

[configuration.yaml](https://github.com/noodlemctwoodle/Hassio/blob/master/configuration.yaml)

    binary_sensor:
      - platform: huesensor

[device_tracker.yaml](https://github.com/noodlemctwoodle/Hassio/blob/master/custom_config/network/device_tracker.yaml)

    - platform: huesensor

[hue.yaml](https://github.com/noodlemctwoodle/Hassio/blob/master/custom_config/sensors/network_sensors/hue.yaml)

    - platform: huesensor

    - platform: template
      sensors:
    # Kitchen Sensor
        kitchen_temperature:
          friendly_name: 'Kitchen temperature'
          value_template: '{{state_attr("binary_sensor.kitchen_motion_sensor", "temperature")}}'
          unit_of_measurement: °C
          device_class: temperature

        kitchen_light_level:
          friendly_name: 'Kitchen light level'
          value_template: '{{state_attr("binary_sensor.kitchen_motion_sensor", "lx")}}'
          unit_of_measurement: lux

        kitchen_battery_level:
          friendly_name: 'Kitchen battery level'
          value_template: '{{state_attr("binary_sensor.kitchen_motion_sensor", "battery")}}'
          unit_of_measurement: '%'

        kitchen_motion_sensor_sensitivity:
          friendly_name: 'Kitchen sensitivity'
          value_template: >
            {{state_attr('binary_sensor.kitchen_motion_sensor','sensitivity')}}

        kitchen_motion_sensor_threshold:
          friendly_name: 'Kitchen threshold'
          value_template: >
            {{state_attr('binary_sensor.kitchen_motion_sensor','threshold')}}

