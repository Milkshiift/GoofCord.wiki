Use search for navigation. If you can't find the answer you're looking for, feel free to ask in our [Discord server](https://discord.gg/CZc4bpnjmm)     
Entries are in no particular order and could be outdated

## Should I create an issue or ask in the Discord server?
Issues are for bugs/requests, Discord is for questions.

## GoofCord loads, but Discord shows a black screen
Discord may be blocking your VPN. Try enabling "Spoof Windows (VPN bypass)" in the settings.

## How do I enable/use rich presence?
Enable "Rich Presence (arRPC)" setting in the GoofCord settings. No extra steps should be required ([Unless using flatpak](https://github.com/flathub/io.github.milkshiift.GoofCord?tab=readme-ov-file#discord-rich-presence)).    
If a specific game or app isn't detected, it is likely an issue with arRPC. If rich presence doesn't work at all, report the problem in our Discord server.

## How do I zoom in/out?
Use Ctrl +/-    
If using AZERTY layout and above doesn't work, try Ctrl and = to zoom and Ctrl and à (the 0 in caps) to unzoom.     
You can also disable "Custom Titlebar" in the settings, open the menu bar with Alt (Option key for Mac) and zoom/unzoom using the menu entries.

## How do I add a custom Vencord plugin?
Easy answer: You can't    
Complex answer: You can't, but you can build Vencord with the plugin included and use that build in GoofCord.  
   1. Build Vencord with your plugin for a browser target. See Vencord's docs for how-to.
   2. Add your built browser.js and browser.css to [assets](https://github.com/Milkshiift/GoofCord/wiki/Asset-Loader), and disable Vencord in GoofCord's settings 
   3. Restart GoofCord
   4. Your custom plugins should now appear.    

Vencord will not be automatically updated, unless you update and build it again manually.

## How do I add a custom client mod?
See [Asset Loader](https://github.com/Milkshiift/GoofCord/wiki/Asset-Loader)

## How can I change the Discord version/build?
"Discord URL" option in the settings. You won't be logged in on the new version and your client mod settings will be lost. This can be reverted by switching to the previously used Discord version.

## Laggy screenshare/stream
Use "motion" optimization

## Where is the "Copy Link" context menu button on videos and gifs?
Enable "WebContextMenus" Vencord plugin. Spellcheck suggestions will not work. There is no shelter alternative.

## macOS: GoofCord is damaged and can't be opened
See this issue: https://github.com/Milkshiift/GoofCord/issues/7

## Notifications not appearing
In the Discord settings in the Notifications tab, disable "Enable Desktop Notifications" and enable it again.

## Encryption passwords not saving
See https://github.com/Milkshiift/GoofCord/issues/48. If that doesn't work, report it in the linked issue or in the Discord server.

## Can I load custom CSS/styles/themes without client mods?
Yes, see [Asset Loader](https://github.com/Milkshiift/GoofCord/wiki/Asset-Loader)