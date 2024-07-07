Script loader is a GoofCord feature that allows the loading of custom js code from a local folder. Scripts are NOT Vencord plugins, but Vencord's API can be used

# How to add a script
1. Open the scripts folder. That can be done from GoofCord's settings.
2. Put or create your .js script in there     
3. (Optional) Rename the script to comply with the naming syntax `<loadOrderAmongScripts>_<scriptNameInCamelCase>.<extension>`  

The scripts are loaded on the [DOMContentLoaded](https://developer.mozilla.org/en-US/docs/Web/API/Document/DOMContentLoaded_event) event.

# Disabling scripts
You can stop a script from loading by appending ".disable" to its name.    