Script loader is a GoofCord feature that allows loading of custom JS code from a local folder. Scripts are NOT Vencord or Shelter plugins, but Vencord's/Shelter's API can be used

# How to add a script
1. Open "scripts" folder from GoofCord settings.
2. Put or create your .js script in the folder     
3. (Optional) Rename the script to comply with the naming syntax `<loadOrderAmongScripts>_<scriptNameInCamelCase>.<extension>`  

The scripts are loaded on the [DOMContentLoaded](https://developer.mozilla.org/en-US/docs/Web/API/Document/DOMContentLoaded_event) event.

# Disabling scripts
You can stop a script from loading by appending ".disable" to its name.    