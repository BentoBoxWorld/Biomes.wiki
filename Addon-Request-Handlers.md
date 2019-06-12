BentoBox request handlers are a nice feature that allows getting access to internal add-on data without necessary inject and overwrite add-on. The Biomes add-on has got 3 useful request handlers that provide information about biomes and even allows to request biome change.

### Usage
Biomes Request Handler works the same as all BentoBox Request Handlers. You can see it in this PullRequest: https://github.com/BentoBoxWorld/BentoBox/pull/400

### Request Handlers
* Biome Data Request Handler - allows getting information about requested Biome.
* Biomes List Request Handler - allows getting a list with biomes Ids from the required world.
* Biome Change Request Handler - allows request biome change with required parameters.