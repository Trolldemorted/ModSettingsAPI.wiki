### Method A: Supply the panel in a .swf file

Provide a .swf referenced in your defaultdict. The document class must implement this interface:
```actionscript3
public interface ModSettingsFlashAPI {
    function getSprite(loadedSettings: Object): scaleform.clik.core.UIComponent;
    function getModname(): String;
}
```
where `getSprite()` **must** return the UI component which will be added to the mods tab, and `getModname()` **must** return the same name you used in the MSA2 constructor.

`getSprite()`receives the current settings. Save and update them, MSA will save it if the Apply button is clicked.


### Method B: Define the layout in python

You also may provide a layout and a localisation dict to MSA2 in python. This is best explained by an example:


[Layout and Localisation in Python](wiki/Layout and Localisation in Python)