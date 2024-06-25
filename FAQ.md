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

## Can I load multiple client mods at the same time?
Yes, but there will be no auto-updates for the second mod. Improvements for this functionality are planned, but here is how you can do this right now:
1. GoofCord settings -> Click "Open extensions folder" button
2. Copy the "loader" folder and name it something else. Don't use spaces or fancy characters
3. Inside the new folder, open "dist" folder, and delete everything in it
4. Put the .js file of your mod's browser build in the "dist" folder under the name "bundle.js". For Vencord, you can find it as "browser.js" in the [devbuild](https://github.com/Vendicated/Vencord/releases/tag/devbuild). For shelter, follow [this](https://github.com/uwu/shelter-builds/blob/main/shelter.js) link.
5. Put the .css file of your mod's browser build in the "dist" folder under the name "bundle.css". For Vencord, it can be found in the same devbuild release. Shelter does not have this file, so skip this step.
6. Fully restart GoofCord. You should now have two client mods running at the same time.

## How can I change the Discord version/build?
"Discord URL" option in the settings. You won't be logged in on the new version and your client mod settings will be lost. This can be reverted by switching to the previously used Discord version.

## What features don't work without Vencord?
- GoofCord Settings button in the Discord settings. Use Ctrl+Shift+' or tray icon to open the settings
- Dynamic icon
- Message encryption
- Custom screenshare resolution and framerate
- Activity display (arRPC)
- Invidious embeds    
To mitigate this, you can load both Vencord and Shelter at the same time. [How-to](https://github.com/Milkshiift/GoofCord/wiki/FAQ#can-i-load-multiple-client-mods-at-the-same-time)

## Laggy screenshare/stream
This is a widespread problem on custom standalone Discord clients. You can't do anything about it as a user. Possible improvements to screensharing are constantly looked for and are slowly making their way into GoofCord

## Where is the "Copy Link" context menu button on videos and gifs?
Enable "WebContextMenus" Vencord plugin. Spellcheck suggestions will not work.

## How can I enable global PTT (push to talk)?
As of 1.4.2 you can't. But global push to talk support is planned

## macOS: GoofCord is damaged and can't be opened
See this issue: https://github.com/Milkshiift/GoofCord/issues/7

## GoofCord eats a lot of RAM/memory, slow to start and other performance problems
TLDR: GoofCord is already as optimized as Electron and Discord allow it to be
### Memory
50% of the memory usage comes from Electron, other 50% from the Discord itself. This can't be optimized further by GoofCord
### Startup time
On my machine it takes ~250ms to initialize Electron, and another ~1.5 seconds to load Discord. GoofCord's functions take almost no time in loading because they are done asynchronously. As you may have guessed from the Memory section, Electron's and Discord's loading time can't be optimized, so the overall startup time can't be too.    
    
Using a client that does not embed Discord but instead uses it's API's will resolve all the described problems (if they are). You can find the majority of them in the [Discord Client Encyclopedia](https://github.com/Discord-Client-Encyclopedia-Management/Discord3rdparties?tab=readme-ov-file#third-party-reimplementations). It does not make a clear distinction of what clients embed Discord, but generally if it's written in JavaScript or TypeScript it embeds Discord, which is the performance-costly option.

## Notifications not appearing
In the Discord settings in the Notifications tab, disable "Enable Desktop Notifications" and enable it again.