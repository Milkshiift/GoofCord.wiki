This is a list of almost all GoofCord features in no particular order. Kept more as a log. Very basic features are not included.

## Message Encryption
Encrypts your messages with a password. [Read more](https://github.com/Milkshiift/GoofCord/wiki/Message-Encryption)    
<div>
<img src="https://github.com/Milkshiift/GoofCord/blob/main/assetsDev/wikiEncryption2.png?raw=true">
<p>Encrypted message</p>
<img src="https://github.com/Milkshiift/GoofCord/blob/main/assetsDev/wikiEncryption1.png?raw=true">
<p>The same message but from the perspective of a user without a password</p>
<img src="https://github.com/Milkshiift/GoofCord/blob/main/assetsDev/wikiEncryption3.png?raw=true" width="256">
<p>Settings used for the screenshots</p>
</div>

## Screen share
Allows screen share with custom resolution and framerate without nitro.    
Resolution needs to be one of the default values: 144, 240, 360, 480, 720, 1080, etc.    
<div><img src="https://github.com/Milkshiift/GoofCord/blob/main/assetsDev/wikiSceenShare.png?raw=true" width="256">
<p>Screen share window picker</p></div>
If you use Linux and Pipewire you will need to install pipewire-pulse for audio screensahring to work.

Wayland is supported.

## Script Loader
Loads local JS scripts into Discord. [Read more](https://github.com/Milkshiift/GoofCord/wiki/Script-Loader)    

## Tracking blocking
Blocks Discord, Spotify and YouTube tracking with a blocklist and keyword blocking. Keywords and the default blocklist can be found in [assets/settings.json](https://github.com/Milkshiift/GoofCord/blob/main/assets/settings.json#L99). You can also modify the blocklist from the settings.

## Transparent window support
Transparency can be enabled from the settings, allowing the use of transclusent themes.

## Invidious embeds
By default YouTube embeds are replaced with Invidious ones. To disable this go to the scripts folder from GoofCord's settings and rename `14_invidiousEmbeds.js` to `14_invidiousEmbeds.js.disabled`

## Activity display using arRPC
Display what you are playing with an open source re-implementation of Discord RPC - [arRPC](https://github.com/OpenAsar/arRPC).

## Console suppressor
Suppresses useless Discord console messages to leave room for important stuff.

## Auto-start on OS boot
You can enable this behavior in settings

## Custom icon
It is possible to set a custom icon by providing a location to a png from GoofCord settings.

## Dynamic icon
Following Discord's behavior on Windows, this shows unread messages/pings count on GoofCord's icon instead of its tray. Overwrites the custom icon.    

## Custom client mods
You can specify a link to a custom client mod from the settings.

## Disabling auto-gain
Chromium changes the loudness of your microphone by default. This option disables that. Helpfull if your mic is quieter than it should be. Works using this extension [https://github.com/joeywatts/disable-autogain-control-extension/tree/master](https://github.com/joeywatts/disable-autogain-control-extension/tree/master)

## Update notification
Shows a notification when a new update is available. This can be disabled from settings.

## Titlebar flashing
The titlebar flashes from some user actions. It can also be called from custom scripts with `window.goofcord.titlebar.flashTitlebar("COLOR");` or `window.goofcord.titlebar.flashTitlebarWithText("COLOR", "TEXT");`