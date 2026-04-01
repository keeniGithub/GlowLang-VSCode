# GlowLang VS Code Extension

[GlowLang](https://github.com/keeniGithub/GlowLang) support for Visual Studio Code with syntax highlighting, language config, and file icons.

## What this extension provides

- Language support for `.gl`, `.glow`, and `.glang`
- TextMate grammar based syntax highlighting
- Glow file icon support through a bundled icon theme
- Language configuration for comments, brackets, and auto-closing pairs

## Quick start

1. Open any GlowLang file (`.gl`, `.glow`, or `.glang`).
2. Confirm the language mode is `GlowLang` in the VS Code status bar.
3. To enable Glow file icons:
	- Open Command Palette.
	- Run `Preferences: File Icon Theme`.
	- Select `GlowLang Icons`.

## Local development install

Use this from the extension root folder:

npm install
npx @vscode/vsce package
code --install-extension glowlang-1.0.0.vsix

## Build a VSIX for distribution

Anyone can install your extension from a `.vsix` file.

1. Install Node.js (LTS).
2. Open a terminal in this project folder.
3. Run:

npm install
npx @vscode/vsce package

4. This creates a file like `glowlang-1.0.0.vsix`.
5. Share that file. Other users can install it with:

code --install-extension glowlang-1.0.0.vsix

## Publish notes

- Extension icon is configured in `package.json` via `icon: icons/icon.png`.
- Glow source file icon mappings are configured in `icons/glow-icon-theme.json`.
