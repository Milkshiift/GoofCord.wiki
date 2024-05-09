Script loader is a GoofCord feature that allows the loading of custom js code from a local folder. Scripts are NOT Vencord plugins.

# How to add a script
1. Open the scripts folder. That can be done from GoofCord's settings.
2. Put or create your .js script in there     
3. (Optional) Rename the script to comply with the naming syntax `<loadOrderAmongScripts>_<scriptNameInCamelCase>.<extension>`  

The scripts are loaded on the [DOMContentLoaded](https://developer.mozilla.org/en-US/docs/Web/API/Document/DOMContentLoaded_event) event.

# Disabling scripts
You can disable the script by appending .disable to it's name.    
Disabled scripts won't load, and if it's a default script, won't be autoupdated

# How to modify a [default script](https://github.com/Milkshiift/GoofCord-Scripts)
Because default scripts are auto-updated your changes will dissapear when you restart GoofCord.
There are two ways to mitigate this:
1. Disable "Auto-update default scripts" in settings and modify the needed script. The caveat is that all scripts will not receive updates.
2. Disable the script you want to modify by appending ".disable". Then create another script with the same name and contents but a different load order (example: `10_consoleSupressor` -> `34_consoleSupressor`), modify It. The newly created script will not auto-update, making the channges permanent, while the old unmodified one will not load.

# Vencord plugin support
The script loader offers minimal Vencord plugin support.

### Vencord API
Functions like `findByProps()` are accessible via global variables, e.g., `Vencord.Webpack.find()`.

### Patching
You can add a patch with this code:
```
const patches = [
    {
        find: "",
        replacement: [
            {
                match: "",
                replace: ""
            }
        ],
        plugin: "YourPluginName"
    }
];
```
Patches get parsed on load and injected into Vencord.
Additional patches can be added by adding another patch object to the array. See Vencord's [contribution guide](https://github.com/Vendicated/Vencord/blob/main/CONTRIBUTING.md) for more info, and the default scripts repository for examples.