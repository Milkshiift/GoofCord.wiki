## What do I need?     
- nodejs     
- pnpm      
- some code/text editor    

## How to start?
Run following commands to set everything up:     
```bash
git clone https://github.com/Milkshiift/GoofCord.git
cd GoofCord
pnpm install
pnpm run start
```

## Code structure
```
assets --> assets used in the actual app
build --> assets used by the electron-builder for packaging
dist --> packaged builds
ts-out --> typescript output
src --|
      |
      | content --> static html/css/js served inside of the app
      | extensions --> modules managing expansion of GoofCord, for example chrome extension loading (mods) or CSP remover
      | preload --> electron preload, holds the titlebar, mods loading, contextBridge api, and more (this can access DOM)
      | screenshare --> holds files for the screen share 
      | settings --> holds files for the settings window
      | ipc.ts --> holds all ipc calls
      | main.ts --> main core of the app, the app starts from here
      | menu.ts --> holds window state manager, and alt menu
      | tray.ts --> manages the tray and icons for it
      | utils.ts --> most important file in the codebase linking everything together, generally used for storing functions that are used everywhere repeatedly 
      | window.ts --> manages main window that actually runs Discord
```