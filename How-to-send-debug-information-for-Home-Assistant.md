Converting v3 API JSON into v1 API JSON is not a trivial exercise (just look at the code).

To resolve your issue, I ask to see your raw JSON - if your willing to do that, then the following to your **configuration.yaml**:
```yaml
logger:
  default: info  # turn off debug messages, generally...

  logs:
    homeassistant.components.geniushub: debug  # these can be big!
#   homeassistant.components.geniushub.binary_sensor: debug
#   homeassistant.components.geniushub.climate: debug
#   homeassistant.components.geniushub.sensor: debug
#   homeassistant.components.geniushub.water_heater: debug
#   geniushubclient: info
```

When you restart HA with the above logging, you will see two (quite long) lines of raw JSON:

```
2019-10-10 19:05:52 DEBUG (MainThread) [homeassistant.components.geniushub] Raw JSON:

client._zones = [{'bHeatEnabled': False, 'bIsActive': ...

client._devices = [{'addr': '10', 'childNodes': {'_cfg': {'addr':  ...
```

Using a text editor, or simply via cut-and-paste, copy each line to its own file, say **raw_zones.json** and **raw_devices.json**. It may be useful to know that, on my system at least, these files are 200 KB and 100 KB, respectively.

Finally, PM me a link (e.g. Dropbox, Google Drive) to the two files via:
 - https://community.home-assistant.io/u/zxdavb, or 
 - https://forum.geniushub.co.uk/u/zxdavb
