# Getting started
Install:
- [Node.js](https://nodejs.org) (most recent stable version). Node.js is the main JS runtime    
- [Bun](https://bun.sh/). Bun is used for package management, bundling, and running build scripts

Run:
- `git clone https://github.com/Milkshiift/GoofCord.git` to clone GoofCord's repository
- `cd GoofCord`
- `bun install` to install dependencies
- `bun run start` to run GoofCord

# How GoofCord works
## Folder structure
```text
├── assets — Contains static resources that are packaged with the app
│   ├── badges — Badges used for showing pings ("Dynamic icon" setting)
│   ├── css
│   ├── fonts
│   ├── html
│   └── lang — Translation files
├── assetsDev — Resources that are NOT packaged with the app and are used elsewhere
├── build — Build scripts
└── src — Main source code. Files in the root of the folder are the most important scripts
    ├── modules — GoofCord features
    └── windows — Code responsible for individual windows
        ├── main
        ├── screenshare
        └── settings
            └── cloud
```
## Settings
All settings definitions are stored in settingsSchema.ts. This is the only file you need to modify to add a setting. Build scripts will automatically generate types and localization files.
### Entries
```text
Default entry (question marks are optionals):
// Key that is actually used by getConfig, setConfig, etc.
settingKey: {
	name, // Display name in the settings window
	description, // HTML tags can be used too, like <a> for links
	inputType, // Can be "checkbox", "textfield", "textarea", "file", "dropdown", "dropdown-multiselect". See /src/windows/settings/settingsRenderer.ts
	defaultValue, // Must be fitting for the inputType. See /build/genSettingsTypes.ts TYPE_MAPPING
	accept?, // Specifies what file types are accepted when "file" input is used. See https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/file#accept
	encrypted?, // Whether to encrypt the setting or not. Uses Electron's safeStorage API
	options?, // Options for "dropdown" and "dropdown-multiselect"
	showAfter?: { // If specified makes so the setting is hidden until the condition is met. customJsBundle setting is a good example
		key, // Key of the setting to run the condition function against
                // A function that accepts the current value of the key and returns a bool. If output is true, the setting is shown.
                // It doesn't have to use the input. It can also for example hide the setting on platforms other than Linux (see "autoscroll" setting)
		condition,
	}
}

Hidden entry that will not be shown in the settings window:
settingKey: {
	defaultValue, // Default value with the same type as outputType
	outputType: "string", // Any default TypeScript type
}

A button. The name MUST start with "button-"
"button-example": {
	name, // Text inside the button
	onClick // A string containing a function that will be executed on click. That function should be first exposed in settings/preload.mts contextBridge.exposeInMainWorld
}
```