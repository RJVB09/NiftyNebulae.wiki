## Global settings
Located in `GameData\NiftyNebulae\NiftyNebulaeGlobals.cfg` you can find the global settings of the mod. Its structure is as follows:
```
NiftyNebulaGlobals
{
	maxRaymarchSteps = 500
	stepSize = 0.02
	downscaleFactor = 4
	interpolationThreshold = 0
	mapLODLevel = 0
}
```

_(uint)_ **maxRaymarchSteps** : The maximum amount of steps the raymarcher is allowed to make before it terminates. Raise if you have decreased the step size and start seeing weird artifacts.

_(float)_ **stepSize** : Minimum step size for raymarcher in terms of nebula diameters. Should therefore almost always be below 1. Raise for better performance but coarser looking nebulae. And vice versa, raise for nicer looking nebulae :)

_(uint)_ **downscaleFactor** : Nebulae are rendered at a lower resolution to save performance, the lower resolution is the screenresolution divided by this number. Raise for better performance but poorer screen quality.

_(float)_ **interpolationThreshold** : The shader uses its own way of 3D interpolation between voxels. This process requires 6 extra texture samples. By increasing this value, densities below it will be interpolated at lower quality saving on performance.

_(uint)_ **mapLODLevel** : Drastically lowers the quality of the nebula texture allowing for faster texture sampling. The higher the number the lower the quality of the nebula.

***

## Custom configs
Now for the fun part. To start off, a nifty nebula config can be placed anywhere within GameData and named anything but has to end in .cfg. Feel free to put them in your planet pack or other config mod. For texture instructions go to Textures.

The nebula config structure is as follows:
```
NiftyNebula
{
	name = CrabNebula
	nebulaRadius = 5400
	domainScale = 1,1,1
	parentName = Sun
	densityMultiplier = 1
	shouldFadeWithSkybox = true
	fadeAmount = 0.25
	texture = MyNebulaConfigs/PluginData/crab_nebula.png
	textureTileSize = 256
	noiseStrength = 0.05
	noiseFrequency = 30
}
```

_(string)_ **name** : The internal name of your nebula, currently not used by anything but its a good thing to define.

_(float)_ **nebulaRadius** : The size of your nebula in parent body radii. e.g. when my parent body is the sun and my value is 5400, that would mean that my nebula is 5400 solar radii in radius.

_(float3)_ **domainScale** : The scale of the domain cube the nebula is rendered in 1,1,1 being a cube (default). If your nebula is flat like a disk its better to decrease the y value here to cut off the empty parts of the nebula and save on performance.

_(string)_ **parentName** : The internal name of the celestial body at the center of your nebula. This can also be a custom planet added by [Kopernicus](https://forum.kerbalspaceprogram.com/index.php?/topic/200143-112x-kopernicus-stable-branch-last-updated-december-29th-2022/).

_(float)_ **densityMultiplier** : A multiplier for your nebula's density. Lower the value to make your nebula fainter, raise to make your nebula thicker.

_(bool)_ **shouldFadeWithSkybox** : Whether the nebula should fade to darkness when entering an atmosphere, making it invisible in daytime. 

_(float)_ **fadeAmount** : If the nebula has to be visible by a variable amount when in an atmosphere at daytime. 0 = completely visible (like turning **shouldFadeWithSkybox** off), 1 = completely invisible during daytime (default). The value can thus be anything in between to make it slightly fade out.

_(string)_ **texture** : The file path to the texture for your nebula. Note: the root folder is GameData and the path should always end with a file extension. (only .png is currently supported)

_(uint)_ **textureTileSize** : The dimensions in pixels of a single slice on the texture. Must be of the form 2^2n. For example, it can be 1, 4, 16, 64 or 256 (and higher resolutions are not recommended as the required texture resolutions become computationally intractable). More info can be found in [Textures](https://github.com/RJVB09/NiftyNebulae/wiki/Textures#resolution)

_(float)_ **noiseStrength** : The nebula is warped using procedural perlin noise to counter the voxel appearance of the nebula and add some detail. This value controls the strength of this distortion.

_(float)_ **noiseFrequency** : The frequency of the distortion noise. Higher values result in more fluctuations in the nebula.
