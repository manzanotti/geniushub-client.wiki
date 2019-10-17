Converting GeniusHub's v3 API JSON into v1 API JSON is not a trivial exercise (just look at the code).

To resolve your issue, I'll need to see your raw JSON - if you're willing to do that, then add the following to Home Assistant's **configuration.yaml**:
```yaml
logger:
  default: info  # turn off debug messages, generally...
  logs:
    homeassistant.components.geniushub: debug  # these can be big!
```

When you restart HA with the above logging, you will see two (quite long) lines of raw JSON:

```
2019-10-10 19:05:52 DEBUG (MainThread) [homeassistant.components.geniushub] Raw JSON:

client._zones = [{'bHeatEnabled': False, 'bIsActive': ...

client._devices = [{'addr': '10', 'childNodes': {'_cfg': {'addr':  ...
```

Using a text editor, or simply via cut-and-paste, copy each line to its own file, say **raw_zones.json** and **raw_devices.json**. It may be useful to know that, on my system at least, these files are 200 KB and 100 KB, respectively.

Once option might be:
```bash 
cat ~/.homeassistant/home-assistant.log | grep client._zones | head -n 1 > raw_zones.json
cat ~/.homeassistant/home-assistant.log | grep client._devices | head -n 1 > raw_devices.json
```

Finally, PM me a link (e.g. Dropbox, Google Drive) to the two files via:
 - https://community.home-assistant.io/u/zxdavb, or 
 - https://forum.geniushub.co.uk/u/zxdavb
