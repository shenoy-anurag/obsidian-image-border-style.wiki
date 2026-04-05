Save the code below to a file named `publish_plugin_local.sh` in the plugin repository directory.

```bash
#!/bin/bash

PLUGIN_FOLDER="/Users/<username>/Documents/Notes/<ObsidianVaultName>/.obsidian/plugins/obsidian-image-style"

echo "Copying plugin files to Obsidian Vault..."

cp ./manifest.json "$PLUGIN_FOLDER"
cp ./main.js "$PLUGIN_FOLDER"
cp ./styles.css "$PLUGIN_FOLDER"

echo "Completed copying plugin files to Obsidian Vault!"

```

Replace `<username>` with your username, and `<ObsidianVaultName>` with the name of the Obsidian Vault you are testing the plugin in.

Execute using `./publish_plugin_local.sh` to copy files to your Obsidian Vault's plugin folder.