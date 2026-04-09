# Prettier ESLint Formatter

A Visual Studio Code Extension to format JavaScript and TypeScript code using the [prettier-eslint](https://github.com/prettier/prettier-eslint) package.

## Prerequisites

This extension requires the following NPM packages to be installed either locally or globally:

- `prettier@^2.5.1`
- `eslint@^8.7.0`
- `@typescript-eslint/parser@^5.0.1` and `typescript@^4.4.4` **(Only for TypeScript projects)**
- `vue-eslint-parser@^8.0.0` **(Only for Vue projects)**

## Installation

### Project Settings

In your `.vscode/settings.json`:

```jsonc
{
  "editor.defaultFormatter": "epichipporedeem.prettier-eslint-formatter",
  "editor.formatOnPaste": false,
  "editor.formatOnType": false,
  "editor.formatOnSave": true,
  "editor.formatOnSaveMode": "file",
  "files.autoSave": "onFocusChange",
  "vs-code-prettier-eslint.prettierLast": "false"
}
```

## Configuration

The extension uses your ESLint and Prettier configuration files. These files are resolved starting from the location of the file being formatted, and searching up the file tree until a config file is (or isn't) found.

## Troubleshooting

1. Check for an error by opening the `View` menu and click `Output`
2. Select `Prettier ESLint` from the dropdown to the right
3. Open a JavaScript or TypeScript file
4. Press `CTRL + SHIFT + P` to open the command palette
5. Start typing `Format Document With` and select `Prettier ESLint`

## License

MIT
