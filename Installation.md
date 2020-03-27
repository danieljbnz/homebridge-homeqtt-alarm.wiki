There are two methods to this madness...
1. [Automated](#automated-installation-with-homebridge-config-ui-x) install and configuration via [Homebridge Config UI X](https://www.npmjs.com/package/homebridge-config-ui-x  "Homebridge Config UI X") [*recommended*]
2. [Manual](#manual-installation-via-cli) install via CLI and manually updating your Homebridge configuration file

## Automated Installation with Homebridge Config UI X
1. Open Homebridge Config UI X
2. Select **Plugins** and search for **Homeqtt Alarm**
3. Click **Install**
4. Drink your coffee
5. [Configure](https://github.com/nzbullet/homebridge-homeqtt-alarm/wiki/Configuration:-Config-UI-X) MQTT, Alarm Topics, Alarm Settings, Sensors, Keyfob and Siren

## Manual Installation via CLI
1. Drink a lot of coffee
2. From CLI: `npm install -g homebridge-homeqtt-alarm` (note: you may need to use `sudo`)
3. [Configure](https://github.com/nzbullet/homebridge-homeqtt-alarm/wiki/Configuration:-Manual) MQTT, Alarm Topics, Alarm Settings, Sensors, Keyfob and Siren