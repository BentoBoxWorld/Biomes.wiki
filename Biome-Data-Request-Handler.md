This handler returns map that contains all information about requested Biomes Object.

**Magic string**: `biome-data`

**Input data Map**: 
* `biomeId`: String - an object that represents biome unique id.

If biomeId is not provided output will be empty. The same will happen if requested biomeId is not found in the database.

**Output data Map**: 
This handler will return a map that contains information about the current biome object (Map<String, Object>):
- `uniqueId`: the same id that was passed to this handler.
- `world`: a string that represents world name where biome operates.
- `biome`: a string that represents Minecraft Biome name.
- `name`: a string object of display name for the biome.
- `deployed`: a boolean object of deployment status.
- `description`: List of strings that represents biomes description.
- `icon`: ItemStack object that represents biome.
- `order`: Integer object of order number for the given biome.
- `cost`: Integer that represents biomes change the cost.
- `level`: Long that represents minimal island level for this biome to work.
- `permissions`: Set of strings that represent required permissions.