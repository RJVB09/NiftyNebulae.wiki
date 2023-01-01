## How do Nifty Nebulae textures work?
Since all nebulae in Nifty Nebulae are 3D, the textures will have to store such volumetric information. However they are stored as 2D images for ease of use in shaders. Hence NiftyNebulae maps image coordinates to locations in 3D in a particular way shown below. This should be considered when making a texture.

This image shows the UV coordinates as a color XYZ -> RGB

[[ https://user-images.githubusercontent.com/49564898/210169888-0ff3ffad-3761-46b8-b4ec-2da5c404a2a1.png | height = 400px ]]

As you can see, the tiles get progressively more blue because the z axis increases. Meaning that each square you see is essentially a 2D slice of the 3D volume at a specific z coordinate. They are read column wise from left to right and within each column from the bottom to the top.

Below shows a mapping of the Z coordinates:

![image](https://user-images.githubusercontent.com/56345030/210176528-c04f46b9-e447-4a3e-b99e-731e6b77be14.png)

The following image shows the texture of the nebula seen on the wiki homepage

[[ https://user-images.githubusercontent.com/49564898/210175190-da50631f-48d7-4d38-874a-e523804d7826.png | height = 400px ]]

The transparent background has been replaced by a black background in the image above. The red green and blue channels are used for the color of the volume and the alpha channel is used for density. Note: An alpha of 1 means that a given voxel has the value specified as **densityMultiplier** in the config and 0 means it is transparent. 

### Density and Lighting

Density information can be specified in a texture via its alpha channel. (0 - 1)
Lighting information is implicitly calculated, and should be baked into the texture as part of the RGB components.
For example, a shadow in a gas cloud should have its RGB components reduced in its shadowed regions.
Lighting is best computed programmatically, as such methods produce results with greatest fidelity.

### Resolution
Due to the square nature of these tiles and the way they are ordered the texture must always stay a square and have a fixed resolution. (This is to keep the amount of tiles the same as the resolution of a single tile so you can have an n^3 resolution cube)

This means that you may choose between the following resolutions for the 2d texture: 8, 64, 512, 4096...   ![image](https://user-images.githubusercontent.com/56345030/210176707-dc712a57-32c3-4242-bde8-288270402837.png)

In the config, you may have to specify a tile size. This is simply the resolution of a single tile in your image or the amount of tiles you have in your image. This follows 2^2n: 4, 16, 64, 256... aka, the 3D texture resolution

| 2D resolution (px)  | 3D resolution (tile size) |
| ------------- | ------------- |
| 8  | 4  |
| 64  | 16  |
| 512  | 64  |
| 4096  | 256  |

![image](https://user-images.githubusercontent.com/56345030/210176964-095c55d7-89d3-41a8-a93a-1a1fea4a475f.png)
![image](https://user-images.githubusercontent.com/56345030/210177044-604ae4d6-0162-4861-ab50-50d40952e338.png)

***



## Making textures
Due to the mapping shown above, making textures may not be as intuitive or easy as making 2D textures. Nearby positions in 3D space may not be mapped to nearby coordinates in the image. The most effective way of doing it is procedurally, e.g. by code and preferably shaders. The nebulae seen in pictures on this repository were made using a compute shader that writes to a texture including lighting calculations. 

As the means stated above require a decent knowledge of shaders and programming, my friend is working on a more user friendly visual node editor for making these textures easily. [3D-Image-Editor](https://github.com/HyperFunOriginal/3D-Image-Editor/tree/a2.0)

For people who have worked with Unity and or compute shaders; a unity project containing an example compute shader for generating textures and visualizing them can be found in the repository under [ NiftyNebulae/UnityEditor/Nebula Tool/](https://github.com/RJVB09/NiftyNebulae/tree/main/UnityEditor/Nebula%20Tool)

Now at last there is always the option of drawing the texture, i myself do not have experience with this. My best bet would be to use a 512x512 texture with 64 slices for less work. (If you choose to do this good luck i guess lol)

***



## Detail textures

Due to resolution limitations of the main texture and due to potential redundancy in large resolutions (such as voids, the regions above accretion disks, etc.), detail textures can be an effective tool to supplement higher-frequency details and add crisp details.

Detail textures must be of the same resolution types as regular 3D textures. In addition, they must be tileable so as to not create artifacts when they are repeated several times across the domain.

High resolution detail maps can incur a large performance penalty and so, should be used sparingly.

### Functionality

Detail textures darken/lighten and or increase/decrease the opacity small local areas.
The true color sampled is calculated via the formula:
![image](https://user-images.githubusercontent.com/56345030/210177360-26848654-578c-47ed-91dd-70f1ba102b91.png)

where ![image](https://user-images.githubusercontent.com/56345030/210177366-811a9c46-1a55-4db1-b43c-c0ac494a766a.png) represents the [hadamard product](https://en.wikipedia.org/wiki/Hadamard_product_(matrices)) (or component-wise product) of the 2 colour values.

Below shows an example demonstration of the detail map process:

![image](https://user-images.githubusercontent.com/56345030/210177421-e96c20e2-529d-4d7b-ba98-3ff9eb8d8db5.png) ![image](https://user-images.githubusercontent.com/56345030/210177459-a3379144-9961-4ebb-843c-4dacb9045f45.png) ![image](https://user-images.githubusercontent.com/56345030/210177512-f5f197d6-a22b-47a3-83a8-bd37cfc3e666.png) ![image](https://user-images.githubusercontent.com/56345030/210177544-c1b02b64-1394-4b79-8add-c2a4082470fd.png) ![image](https://user-images.githubusercontent.com/56345030/210177615-2dea8da2-bdd5-4d07-af01-3919ff501a4e.png)

