## Setup

Placing ships from a saved structure template is very simple with VLib. First, you need to register a directory within your mod's structures folder where nbt files for ships are kept. This will cause any structure templates placed from this folder to place in the shipyard as a new ship. To do this, add a file called \<your-mod-id\>.json to your mod inside /resources/data/vlib/structure-settings/. The file should look something like this:
```
{
	"folder": "ships/",
	"rename": "true",
	"static": "false"
}
```

"folder" should have a value with the name of a subfolder where your mod will keep ships. You can leave it blank (""), which will cause all structure templates with a namespace matching your mod id to become ships.

"rename" should have a value of either "true" or "false" - this specifies if the ship created should be automatically renamed to the name of the structure template.

"static" should have a value of either "true" or "false" - this specifies if the ship should be set as static upon creation.


## Placement

Once you've registered a folder for ships (see above), you can place a ship by placing the structure template normally. This can be done manually with code, or during regular world generation, or even with /place commands in-game. 