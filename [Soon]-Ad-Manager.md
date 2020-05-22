# Config
You can enable/disable the Smart Ad Manager in the config:
```Yaml
Ads:
  SmartManager: false or true
```
_If you change the Config while the server is running execute `/chatex reload` to reload the Config_
***

# Functionality
### Disabled:
If disabled every message will be blocked wich contains a simple url pattern.
### Enabled:
If enabled a player has a constant violation score, the score will grow per message will be modified and analyzed as followed:

Example message: `Hi, join my guild with /g join myGuild`
1. replace any kind of characters which could be used to bypass the check. The message will be changed to: _Hi.join my guild with /g join myGuild_
2. find url like patterns. In our example message it will find: _Hi.join_
3. Test for top level domain endings. In our example: none found
4. Score the message in a found length over message length ratio: In our example `7/38` = 0.18.
5. If the url contains a top level ending multiply the score by 4. In our example not.