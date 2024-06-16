# WIP

Use search for navigation. If you can't find the answer you're looking for, feel free to ask in our [Discord server](https://discord.gg/CZc4bpnjmm)     
Entries are in no particular order

## How do I enable/use rich presence?
Enable "Activity display" setting in the GoofCord settings. No extra steps should be required.    
If a specific game or app isn't detected, it is likely an issue with arRPC. If rich presence doesn't work at all, report the problem in our Discord server.

## How do I zoom in/out?
Use Ctrl +/-    
If using AZERTY layout and above doesn't work, try Ctrl and = to zoom and Ctrl and à (the 0 in caps) to unzoom.     
You can also disable "Custom Titlebar" in the settings, open the menu bar with Alt and zoom/unzoom using the menu entries.

## How do I add a custom Vencord plugin?
Two pretty complicated ways:    
1. Convert the plugin into a [GoofCord script](https://github.com/Milkshiift/GoofCord/wiki/Script-Loader) and use it as that. This requires programming knowledge and is quite a big pain in the ass. However, for smaller plugins this approach would probably be the easiest.
2. Build Vencord with the plugin included and use that build in GoofCord. This approach doesn't necessarily require programming skills, but is still quite complex and doesn't allow for auto-updates.       
   1. Build Vencord with your plugin for a browser target. See Vencord's docs for how-to.
   2. Upload your built browser.js and browser.css somewhere on cloud (or even on a local server). Open GoofCord settings, select "custom" client mod, and put the download links of the files in the "Custom JS/CSS bundle" fields.
   3. Fully restart GoofCord two times with >5 seconds between the restarts so GC can download your bundles.
   4. Your custom plugins should now appear.