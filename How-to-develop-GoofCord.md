Welcome to GoofCord! This guide will walk you through the steps to set up and understand the code structure of the project. If you encounter any issues or have questions, feel free to join our support server.

## Prerequisites    
- **Node.js:** GoofCord relies on Node.js for its runtime environment. You can download and install Node.js from [nodejs.org](https://nodejs.org/).     
- **pnpm:** GoofCord uses pnpm as its package manager. Follow these [instructions](https://pnpm.io/installation) to install pnpm.     
- **Code/Text Editor**     

## How to start?

Run the following commands to set everything up:     
```bash
git clone https://github.com/Milkshiift/GoofCord.git
cd GoofCord
pnpm install
pnpm run start
```

## Code structure
GoofCord's codebase is organized into several directories for clarity and maintainability. Here's a brief overview of the main directories and their purposes:

```
assets --> Contains icons, fonts and static html/css/js
assetsDev --> Assets that aren't included in the built app and are used elsewhere
build --> Houses assets used by electron-builder for packaging the application
dist --> Stores packaged builds of the application
ts-out --> Compiled Typescript output in vanilla JavaScript
src --|
      |
      | modules --> Houses different features of the app
      | preload --> Electron preload (this can access DOM), holds the titlebar and the contextBridge api
      | config --> Contains everything related to the config
      | screenshare --> Holds files for the screen share 
      | settings --> Holds files for the settings window
      | scriptLoader -> Holds files for the script loader
      | ipc.ts --> Manages (almost) all inter-process communication (IPC) calls
      | main.ts --> The core of the app where code execution begins
      | menu.ts --> Holds window state manager, and alt menu
      | tray.ts --> Manages the tray and icons for it
      | utils.ts --> Used for storing functions that are used everywhere repeatedly 
      | window.ts --> Manages the main window that runs Discord
```