# Spreading Story Source Files Between Directories

The whole story is stored under the same root directory and is divided within subdirectories.
Immediately under the root directory **top-level configuration file** and **dialogs** subdirectory are stored.

## Dialogs

All the dialogs and configuration files for them are stored under the **dialogs** directory.
Each dialog and the corresponding configuration file are stored in separate subdirectory,
the name of the immediately enclosing directory of **dialog.json** is the name of that dialog.

## Example Of Project Structure

```text
My-Story:
    config.xml
    dialogs:
        Entering-Forest:
            dialog.json
            config.xml
```

## Note

You are able to choose only the name of your project and dialogs (the name of directory not **dialog.json**),
the rest of entities have predefined names. 

## See Also

* [Core Entities](../Core-Entities) for detailed explanation of core entities (dialogs, configs) 