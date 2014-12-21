### Instantiating ModSettingsAPI is deprecated. 

instead of:
```python
ModSettingsAPI("MultilinedTankCarousel","4lCapwn, CS2001",defset)
```

please use:
```python
msa = ModSettingsAPI2(modname="ModSettings", authors="4lCapwn, CS2001", defaultsettings=defset,updateurl="http://mods.wottools.com/files/MSA/MSAVersion.php",homeurl="http://forum.worldoftanks.eu/index.php?/topic/363138-092-modsettings-api-v115-beta-release-by-4lcapwn-and-cs2001/")
```