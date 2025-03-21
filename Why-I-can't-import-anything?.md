It depends on different situations (the following explanations apply only to the Windows platform).

If, after using the `Epub Importer: Import epub to your vault` command, you find that no options are available, it’s likely due to one of the following reasons:

1. The `Library` setting has not been configured.
2. The `Library` setting has been incorrectly set to a relative path instead of the correct absolute path.
3. The folders listed in the `Library` setting contain no .epub files.

If you can see optional results and press Enter to confirm, but nothing happens, it’s likely due to one of these reasons:

1. The `Save_path` setting has been incorrectly set to an absolute path instead of the correct relative path.
2. An error occurred while parsing the selected .epub file. Press `Ctrl + Shift + I` to open the Obsidian console for more details.
   1. Open the selected .epub file with a reliable epub reader. It’s possible that the file itself is corrupted.
   2. If the .epub file is not corrupted, then it’s likely that this plugin does not support parsing that specific .epub.
      1. Check if the selected .epub file has particularly complex formatting (e.g., programming books). Unfortunately, this plugin does not support such .epub files, and there are no plans for broader compatibility at this time.
      2. If the .epub file does not have unusually complex formatting, it’s likely a bug in the plugin’s parser. Please create a new GitHub issue to report the situation, including screenshots and the .epub file (GitHub does not allow direct uploads of .epub files, so change the file extension to .zip for uploading) and wait for a fix.

If you can see optional results, press Enter to confirm, and the corresponding note is created but its content is completely empty, this is almost certainly a bug in the plugin’s parser.

1. Please create a new GitHub issue to report the situation, including screenshots and the .epub file (GitHub does not allow direct uploads of .epub files, so change the file extension to .zip for uploading) and wait for a fix.
2. As a temporary workaround, try lowering the value of the `Hierarchy_depth` setting and reattempt the import to see if any content appears.