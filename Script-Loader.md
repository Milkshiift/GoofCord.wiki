Script loader is a GoofCord feature that allows the loading of custom js code from a local folder. Scripts are NOT Vencord plugins.

# How to add a script
1. Open the scripts folder. That can be done from GoofCord settings
2. Put your .js script in there
3. Rename your script according to the naming convention
4. (Optional) Add a Script Header. Although not mandatory, it's a good practice to add a script header. This provides information about your script and helps others understand its purpose.

# Script loader functions
## Naming syntax
A script file name consists of 4 parts: `<loadOrderInDiscord><loadOrderAmongScripts>_<scriptName>.<extension>`
An example file name would be `BL10_consoleSupressor.js`

### Load order in Discord
Has 2 values: `BL` and `AL`
BL loads scripts as soon as the page initialized.
AL loads scripts when Discord has loaded. To be more exact, when settings button element shows up.

### Load order among scripts
A positive number. Specifies in what order to load scripts among "BL" and "AL".
Values from 0 to 10 are reserved for libraries and stuff that other scripts may depend on.
Examples:
`BL10_test.js` would load earlier then `BL11_test.js`
`BL10_test.js` would load earlier then `AL9_test.js` due to different categories

### Script name
The name of your script in camelCase.

### Extension
Usually .js, but can be .js.disabled or .disabled if you want to disable the script.

## Headers
Headers are JSDoc style comments specifying info about the script. Example:
```JavaScript
/**
 * @name ConsoleSupressor
 * @description Suppresses Discord logger
 * @version 2.0.0
 * @minGCVer 1.0.0 // A lowest GoofCord version that the script is going to load in
 */
```
While currently used for console logging, they might serve other purposes in the future.


# Vencord plugin support
The script loader offers minimal Vencord plugin support.

### Webpack API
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
Additional patches can be added by adding another patch object to the array. See Vencord's [contribution guide](https://github.com/Vendicated/Vencord/blob/main/CONTRIBUTING.md) for more info.

# Default GoofCord scripts
GoofCord has its own [collection of scripts](https://github.com/Milkshiift/GoofCord-Scripts) that get installed & updated by default.
You can disable auto-installation of those scripts from settings or disable only some of them by adding ".disabled" to their file name.