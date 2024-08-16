# Format Of Dialog And Configuration Files

There are strict format for configuration files and dialogs, if you don't adhere them,
during execution when StoryEngine-CLI try to load that files error will occur.

## Top-Level Configuration Files

Top-level config is a json file that defines the configuration of whole story, without it story can't be executed. currently it has only one mandatory property called _**entry_point**_ that stores the name of the initial dialog (not path).

### Example

```json
{
 "entry_point" : "Entering-Forest"
}
```

## Dialog

In this page by saying dialog it is meant **dialog.json** not the directory.
Dialog is a json file that defines the text and choices that will be shown to user,
it is the main unit of story and has 2 mandatory properties, _**description**_ stores the text of dialog,
_**choices**_ store all the possible choices for the text of dialog, it must contain **at least** one choice.

> Note : instead of _**description**_ property
> it also can be written _**desc**_ for brevity

### Example

```json
{
 "description" : "You were walking and found a trail to a forest",
 "choices" : ["go into the forest", "pass it by"]
}
```

## Dialog Configuration File

Dialog config is a xml file that stores the configuration of the corresponding dialog,
it is used mainly to create links between separate dialogs
currently it only can define mappings between choices and destinations.
Each mapping is defined by _**case**_ tag which has _**choice**_ and _**point**_ mandatory attributes.
_**choice**_ denotes the choice player made and _**point**_ denotes the destination dialog to go to after that choice.

### Keywords

In mappings between choices and destinations instead of destinations specific keywords can be used,
keywords have '$' prefix and are uppercased, the only keyword that currently exists is `$END`,
it denotes that the choice player done is mapped to the end of the story.

### Example

```xml
<DialogConfig>
  <case choice="pass it by" point="$END"/>
  <case choice="go into the forest" point="In-Forest"/>
</DialogConfig>
```
or if all choices are mapped to `$END` config can be empty:
```xml
<DialogConfig/>
```
> Note: despite that `DialogConfig` tag is empty, you should necessarily define the config file and the tag within it.

## See Also

* [Directory Structure](./Story-Directory-Structure) for information about the directory structure of projects 