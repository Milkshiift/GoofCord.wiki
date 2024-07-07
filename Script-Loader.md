Script loader is a GoofCord feature that allows the loading of custom js code from a local folder. Scripts are NOT Vencord plugins, but Vencord's API can be used

# How to add a script
1. Open the scripts folder. That can be done from GoofCord's settings.
2. Put or create your .js script in there     
3. (Optional) Rename the script to comply with the naming syntax `<loadOrderAmongScripts>_<scriptNameInCamelCase>.<extension>`  

The scripts are loaded on the [DOMContentLoaded](https://developer.mozilla.org/en-US/docs/Web/API/Document/DOMContentLoaded_event) event.

# Disabling scripts
You can stop a script from loading by appending ".disable" to its name.    

# How to modify a [default script](https://github.com/Milkshiift/GoofCord-Scripts)
Because default scripts are auto-updated your changes will dissapear when you restart GoofCord.
There are two ways to mitigate this:
1. Disable "Auto-update default scripts" in settings and modify the needed script. The caveat is that all scripts will not receive updates.
2. Disable the script you want to modify by appending ".disable". Then create another script with the same name and contents but a different load order (example: `10_consoleSupressor` -> `34_consoleSupressor`), modify It. The newly created script will not auto-update, making the channges permanent, while the old unmodified one will not load.