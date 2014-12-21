# MSA2 Usage

## Initialization

1) import MSA2
```python
from gui.Scaleform.daapi.view.lobby.settings.ModSettings import ModSettingsAPI2
```

2) create a dict containing your default settings
```python
defset = {
    "FlashSettingsFile" : "MultilinedTankCarouselSettings.swf",
    "rowCount" : 3,
    "scaleFactor" : 0.9,
    "scaleTextFactor": 1.1,
    "debugswitch" : False,
    
    "showNationFilter" : True,
    "showTankTypeFilter" : True,
    "showTankTierFilter" : True,
    "showPrimaryTanksFilter" : True,
    "showPremiumFilter" : True,
    "showDailyFilter" : True,
    "showEliteFilter" : True,
    
    "tierFilter" : 0,
    "premiumFilter" : 0,
    "dailyFilter" : 0,
    "eliteFilter" : 0
}
```

3) instantiate your ModSettingsAPI-object
```python
self.ms = ModSettingsAPI2(modname="ModSettings", authors="4lCapwn, CS2001", defaultsettings=defset,updateurl="http://mods.wottools.com/files/MSA/MSAVersion.php",homeurl="http://forum.worldoftanks.eu/index.php?/topic/363138-092-modsettings-api-v115-beta-release-by-4lcapwn-and-cs2001/")
```


## Reading/Writing in Python

you can read (and write) data directly from the ModSettingsAPI object:
```python
print self.ms.modsettings['premiumFilter']
```

if you have written data into the dict you may call write() to save them to the disc:
```python
self.ms.write()
```