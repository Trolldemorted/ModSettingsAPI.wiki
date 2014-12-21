# Auto-Update API

MSA v1.2 introduced the _auto-update_-feature.


## Known issues

World of Tank's python environment does not support handling HTTPS requests. We may find a workaround for this, post suggestions if you like (e.g. using IE in the background).


## Usage

### Mod

Provide a valid update-url when instantiating your MSA2 object and you are ready to go. MSA will update your mod automatically when you push a new version to your webserver.

```python
msa = ModSettingsAPI2(modname="ModSettings", authors="4lCapwn, CS2001", defaultsettings=defset,updateurl="http://mods.wottools.com/files/MSA/MSAVersion.php",homeurl="http://forum.worldoftanks.eu/index.php?/topic/363138-092-modsettings-api-v115-beta-release-by-4lcapwn-and-cs2001/")
```

### Server

Your update server has to deliver a json file like this when _updateurl_ is requested via HTTP GET:

```javascript
{
    "version": "1.1.5",
    "filemap": {
        "0.9.2": {
            "/gui/flash/settingsWindow.swf": {
                "md5": "c7e81adf5d0a8960b4e8d0008801ded0",
                "location": "http://mods.wottools.com/files/MSA/0.9.2/gui/flash/settingsWindow.swf"
            },
            "/gui/flash/MultilinedTankCarouselSettings.swf": {
                "md5": "d0e5a273689ee609acdbe2c6cf14f152",
                "location": "http://mods.wottools.com/files/MSA/0.9.2/gui/flash/MultilinedTankCarouselSettings.swf"
            },
            "/scripts/client/gui/scaleform/daapi/view/lobby/settings/ModSettingsAPI.pyc": {
                "md5": "e090458e7c54715cc9c3bcb645876660",
                "location": "http://mods.wottools.com/files/MSA/0.9.2/scripts/client/gui/scaleform/daapi/view/lobby/settings/ModSettingsAPI.pyc"
            },
            "/scripts/client/gui/scaleform/daapi/view/lobby/settings/SettingsWindow.pyc": {
                "md5": "6016669592c364abd5ed06e4e562e7a3",
                "location": "http://mods.wottools.com/files/MSA/0.9.2/scripts/client/gui/scaleform/daapi/view/lobby/settings/SettingsWindow.pyc"
            },
            "/scripts/client/gui/scaleform/daapi/view/lobby/settings/ModSettingsAPIUpdater.pyc": {
                "md5": "96e84b2e44e0349c3c2b467d02dc6d06",
                "location": "http://mods.wottools.com/files/MSA/0.9.2/scripts/client/gui/scaleform/daapi/view/lobby/settings/ModSettingsAPIUpdater.pyc"
            },
            "/scripts/client/gui/scaleform/daapi/view/lobby/settings/__init__.pyc": {
                "md5": "29edc169a7a368276d6f16b5cb99ac8d",
                "location": "http://mods.wottools.com/files/MSA/0.9.2/scripts/client/gui/scaleform/daapi/view/lobby/settings/__init__.pyc"
            }
        },
        "0.9.0": {
            "/gui/flash/settingsWindow.swf": {
                "md5": "b34b1919265e2f5cacd25cfd827a0fb5",
                "location": "http://mods.wottools.com/files/MSA/0.9.0/gui/flash/settingsWindow.swf"
            },
            "/test.txt": {
                "md5": "242268b105ade5fd39a36bdd42134aac",
                "location": "http://mods.wottools.com/files/MSA/0.9.0/test.txt"
            }
        }
    }
}
```