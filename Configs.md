## Global settings
Located in `GameData\NiftyNebulae\NiftyNebulaeGlobals.cfg` you can find the global settings of the mod. Its structure is as follows:
```
NiftyNebulaGlobals
{
	maxRaymarchSteps = 1000
	stepSize = 0.01
}
```

_(uint)_ **maxRaymarchSteps** : The maximum amount of steps the raymarcher is allowed to make before it terminates. Raise if you have decreased the step size and start seeing weird artifacts.

_(float)_ **stepSize** : Minimum step size for raymarcher in terms of nebula diameters. Should almost always be below 1. Raise for better performance but coarser looking nebulae. And vice versa, raise for nicer looking nebulae :)

***

## Custom configs
Now for the fun part. To start off, a nifty nebula config can be placed anywhere within GameData and named anything but has to end in .cfg. Feel free to put them in your planet pack or other config mod. For texture instructions go to Textures.

The nebula config structure is as follows:
```
NiftyNebula
{
	name = CrabNebula
	nebulaRadius = 5400
	parentName = Sun
	densityMultiplier = 1
	texture = GameData/NiftyNebulae/PluginData/crap_nebula.png
	textureTileSize = 256
}
```