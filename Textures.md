## How do Nifty Nebulae textures work?
Since all nebulae in Nifty Nebulae are 3D, the textures must also be. However they are stored as 2D images and read in a specific way by the shader. This should be considered when making a texture.

This image shows the UV coordinates as a color XYZ -> RGB

[[ https://user-images.githubusercontent.com/49564898/210169888-0ff3ffad-3761-46b8-b4ec-2da5c404a2a1.png | height = 400px ]]

As you can see, the tiles get progressively more blue as the z axis increases. Meaning that each square you see is essentially a 2D slice of the 3D volume at a specific z coordinate. They are read column wise from left to right and within each column from the bottom to the top.

### Resolution
Due to the square nature of these tiles and the way they are ordered the texture must always stay a square and have a fixed resolution. (This is to keep the amount of tiles the same as the resolution of a single tile so you can have an n^3 resolution cube)

This means that you may choose between the following resolutions for the 2d texture: 8,64,512,4096... 2^3n

In the config, you may have to specify a tile size. This is simply the resolution of a single tile in your image or the amount of tiles you have in your image. This follows 2^2n: 4,16,64,256... aka, the 3D texture resolution

| 2D resolution (px)  | 3D resolution (tile size) |
| ------------- | ------------- |
| 8  | 4  |
| 64  | 16  |
| 512  | 64  |
| 4096  | 256  |

***

## Making textures


***

## Detail textures
