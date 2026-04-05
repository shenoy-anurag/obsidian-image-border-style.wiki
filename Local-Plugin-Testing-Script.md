Save the code below to a file named `publish_plugin_local.sh` in the plugin repository directory.

```bash
#!/bin/bash

VAULT_FOLDER="/Users/<username>/Documents/Notes/<ObsidianVaultName>"
PLUGIN_FOLDER=".obsidian/plugins"
PLUGIN_NAME="obsidian-image-style/"
FULL_PATH="$VAULT_FOLDER/$PLUGIN_FOLDER/$PLUGIN_NAME"

echo "Copying plugin files to Obsidian Vault..."

mkdir "$FULL_PATH"
cp ./manifest.json "$FULL_PATH"
cp ./main.js "$FULL_PATH"
cp ./styles.css "$FULL_PATH"

echo "Completed copying plugin files to Obsidian Vault!"

```

Replace `<username>` with your username, and `<ObsidianVaultName>` with the name of the Obsidian Vault you are testing the plugin in.

Execute using `./publish_plugin_local.sh` to copy files to your Obsidian Vault's plugin folder.