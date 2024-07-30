## Setting HTML Theme for `.rml` Files in VSCode
This configuration treats all `.rml` files as HTML, applying the appropriate syntax highlighting based on your current HTML theme.
To enable HTML syntax highlighting for files with the `.rml` extension in Visual Studio Code, follow these steps:

1. Open Visual Studio Code: Start your VSCode editor. 

2. **Access Settings:** Use the shortcut `Ctrl` + `,` (Windows/Linux) or `Cmd` + `,` (Mac), or open the Command Palette (`Ctrl` + `Shift` + `P` or `Cmd` + `Shift` + `P`) and search for "Open Settings (JSON)".

3. Edit the `settings.json` File:
    * In the settings, search for `files.associations` and select Edit in `settings.json`.
    * Add or modify the `files.associations` section to include:  

        ```json
        "files.associations": {
            "*.rml": "html"
        }
        ```
    * Ensure this line is added within the curly braces `{}` if other file associations exist.
4. **Save and Apply**: Save the changes by pressing `Ctrl` + `S` or `Cmd` + `S`. Restart VSCode if the changes do not apply immediately.