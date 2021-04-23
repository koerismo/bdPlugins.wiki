# ServerThemes Guide

## How to install the plugin
### Step 1
Download the [latest version](https://raw.githubusercontent.com/koerismo/bdPlugins/main/plugins/ServerThemes.plugin.js) of the plugin.
### Step 2
Download [ZeresPluginLibrary](https://github.com/rauenzi/BDPluginLibrary/blob/master/release/0PluginLibrary.plugin.js) and [BDFDB](https://github.com/mwittrien/BetterDiscordAddons/tree/master/Library). These libraries are necessary for ServerThemes to function!
### Step 3
Move all the plugins into your BetterDiscord plugins folder. (You can click the "Open Plugins Folder" button in the plugins tab to access it easily.)
### Step 4
Enable the plugin.
### That's all!
The plugin has been installed.

## How to add a custom theme to your server

### Step 1
**Create a new channel.** This channel should be named `info-bdtheme`, and doesn't have to be visible to everyone.
### Step 2
**Pick some colours.** Pick however many colours you plan to modify. Usually, it is best if these colours are similar to those of the default discord theme.
### Step 3
**Set `info-bdtheme` channel topic.** The topic of the `info-bdtheme` channel should be a JSON-formatted dictionary containing one or more of these keys:
```js
// Text
'--text-normal',
'--text-normal',
'--text-muted',
'--text-link',
'--channels-default',
// Clickable things
'--interactive-normal',
'--interactive-hover',
'--interactive-active',
'--interactive-muted',
// Backgrounds
'--background-primary',
'--background-secondary',
'--background-secondary-alt',
'--background-tertiary',
'--background-accent',
'--background-floating',
'--channeltextarea-background',
// Scrollbar
'--scrollbar-auto-track',
'--scrollbar-auto-thumb',
// Bar at top of screen
'--topbar-background-color',
'--topbar-background-image',
'--topbar-primary',
'--topbar-secondary'
```
Example:
```json
{
"--background-primary":"#222",
"--background-secondary":"#333",
"--background-tertiary":"#252525",
"--background-secondary-alt":"#333",
"--background-accent":"#444",
"--channeltextarea-background":"#333"
}
```
### That's all!
Your theme has been added. The next time that a person with the plugin switches over to your server, their discord's appearance will change according to what you wrote.