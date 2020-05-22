# Config
You can enable/disable the Smart Ad Manager in the config:
```Yaml
#config.yml
Ads:
  SmartManager: false or true
```
_If you change the Config while the server is running execute `/chatex reload` to reload the Config_

# Functionality
### Disabled:
If disabled every message will be blocked wich contains a simple url pattern.
### Enabled:
If enabled a player has a constant violation score, the score will grow per message and is calculatet as followed:

Example message: `Please join not(.)existing(.)com Free op we offer you now 100% free premium!`
1. replace any kind of characters which could be used to bypass the check. The message will be changed to: _Pleasejoinnot.existing.comFree op we offer you now 100% free premium!_
2. find url like patterns. In our example message it will find: _Pleasejoinnot.existing.comFree_
3. Test for top level domain endings. In our example: _com_
4. Score the message in a found length over message length ratio: In our example `30/76` = 0.39.
5. If the url contains a top level ending multiply the score by 4. In our example `0.39*4 = 1.58`.

Our example message has a score of **1.58** and would be blocked with the default Config.

# Options

The players score will be increased by the messages score if the players score is bigger than the threshold the message will be blocked

```Yaml
#config.yml
Ads:
  Threshold:
    Block: 0.3
```
else the players score will be reduced by the `Reduce Threshold`

```Yaml
#config.yml
Ads:
  Threshold:
    ReduceThreshold: 0.1
```
The message get analyzed near a `.` or `,` in range of `MaxLinkLength`:
```Yaml
#config.yml
Ads:
  Threshold:
    MaxLinkLength: 10
```
e.g.: 
* Length 10 `My name is Jeter, join my guild with /g join myGuild` -> `My nameisJeter.join my guild with /g join myGuild`
* Length 15 `My name is Jeter, join my guild with /g join myGuild` -> `MynameisJeter.join my guild with /g join myGuild`

A higher length causes a higher score and more (false-)positives a lower length means less detections