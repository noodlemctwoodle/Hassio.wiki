## # Google Home Configuration 

![Google Home](https://raw.githubusercontent.com/noodlemctwoodle/hassio/master/www/github/google-logo.png)

| [Google Home](https://store.google.com/gb/product/google_home)    | [Google Home Mini](https://store.google.com/gb/product/google_home_mini?hl=en-GB)   |
|:---:|:---:|
| <img src="https://smartn.co.uk/wp-content/uploads/2017/12/Google-home2.png" width="100" height="100" />  | <img src="https://cdn.smarthome.de/product-images/f924061c-257a-4204-a64e-144a080e0e4a/original/google-home-mini-grau.jpg" width="100" height="100" />  |

In the  [Configuration.yaml](https://github.com/noodlemctwoodle/Hassio/blob/master/configuration.yaml) you can see a real world example of the [Nabu Casa](https://www.nabucasa.com/config/) component. The entities found under `include_entities` will be available to the Google Home Hass.io add on within the Google Home Android or IOS app. 

        # Nabu Casa Cloud Component $5 per month - https://www.nabucasa.com/
        cloud:
        google_actions:
            filter:
            include_entities:
                - switch.home_server
                - switch.home_desktop
                - lock.comms_cab
                - light.ground_floor_group
                - light.first_floor_group