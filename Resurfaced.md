Welcome to the Resurfaced wiki!
WIP

# Unity Step 1

Grab the "shaders for modders" package from the latest release, or simply grab them from the repository.

![image](https://github.com/user-attachments/assets/d417882e-be81-4214-b97b-762c2f1d5541)

# Unity Step 2

Paste these anywhere into your Unity Part Tools project, a dedicated shader folder would probably be best.

![image](https://github.com/user-attachments/assets/eae3b97a-b5c6-4b63-a564-431737f00848)

# Unity Step 3

Under **Project Settings -> Graphics -> Deferred Reflections**, select "Custom Shader".
Set this to "Internal-DeferredReflections".

![image](https://github.com/user-attachments/assets/f1178879-0464-49e9-8ea1-32a64aa78757)

# Unity Step 3.5

For best results, you probably want to setup a HDRI, and pleasant lighting in unity.
Find a HDRI texture (I've put an example below), and add it to unity.

Once in Unity, set the map type to "Cube".

![image](https://github.com/user-attachments/assets/a8e21b6f-6c60-41c7-ae57-aa9d70d2491c)

Drag it into the background of your part tools scene to set it as the skybox.

![image](https://github.com/user-attachments/assets/026817a5-bc80-4f27-b02f-b151f60726f1)

For lighting to work correctly, you need to enable automatic lighting updates for the scene.
To do this, go to **Window -> Rendering -> Lighting Settings.**

![image](https://github.com/user-attachments/assets/6bb1acc4-ae64-41a9-a383-38a3ca5b55e6)

Once here, make sure "Auto Generate" is ticked at the bottom of the window.

![image](https://github.com/user-attachments/assets/3f22afc5-62b2-401d-b73d-4a9be049a481)

Here's some example HDRI images you can add to Unity.

![image](https://github.com/user-attachments/assets/ceaf4435-268b-4953-86b6-a4059c2d32ab)
![image](https://github.com/user-attachments/assets/aed64d61-c61b-4a67-9b45-779f56120a05)
![image](https://github.com/user-attachments/assets/c01bc4cb-ed94-45eb-b84a-e5a0b42ab324)

# Unity Step 4

When creating a material for a part, you should now see the resurfaced shaders available for selection. You can create a material with these, and specify additional maps for metallicity, as well as tweak a few values:

* Smoothness - How smooth the surface will appear, this is multiplied by the alpha channel of the main texture, so a white alpha map, combined with a smoothness value of 1.0 will result in a very shiny, mirror-like surface.
* Metal Albedo Multiplier - KSP parts traditionally have had quite dark colours for metal parts. This doesn't work very well with PBR rendering. This value allows you to make metal parts of the mesh brighter. We recommend a value of 1.5 for most existing KSP art assets.
* Metalness - How "Metal" the part is. This is multiplied by the metal map. A spot which is white on the metal map, with a metalness value of 1.0 will look metallic, rather than plastic / non-metal.


![image](https://github.com/user-attachments/assets/c6321b2e-bdfa-4212-883b-0e06054fb0e7)

# Unity Step 5

This is worth a fair _**warning**_, if you export a part through Part Tools with a Resurfaced material applied, you don't need to do any config work to make it work in KSP.

**However**, doing so means that Shabby and Resurfaced will be a hard dependency for your mod, and users will need it installed. Think carefully if you want that to be the case.

We typically would recommend exporting the part using the traditional Bumped Specular (etc.) part tools shaders. You can then apply the new shaders to your parts through optional configs. This gives users with Resurfaced the full feature set, but the parts will still work if a user doesn't have the mod.

On that note, how to apply Resurfaced via config (This also allows you to patch new materials onto old parts) below.

# Config Step 1

The first step is to create a material config. This can be anywhere in your mod's directory, and can be named anything, but must be a `.cfg` file type.

![image](https://github.com/user-attachments/assets/a3ba9f31-187f-4222-91ad-1386ea20d2fd)

# Config Step 2

A material definition lays down how your material will look in game.

```
SHABBY_MATERIAL_DEF
{
	name = va_v2_m1

	shader = Resurfaced/Standard

	TEXTURE
	{
		_MainTex  = Tantares/parts/core_va_v2/a1
		_MetalMap = Tantares/parts/core_va_v2/me1
		_BumpMap  = Tantares/parts/core_va_v2/n1
	}

	COLOR
	{
		_Color = #fff
	}

	FLOAT
	{
		_Metalness = 1.0
		_Smoothness  = 1.0
		_MetalAlbedoMultiplier = 1.5
	}
}
```

You can see here we are setting all the properties required.
However, this is a very verbose example, all you really need is to define what's _**not**_ in the default KSP shaders.

This might be more practical:
```
SHABBY_MATERIAL_DEF
{
	name = va_v2_m1

	shader = Resurfaced/Standard

	TEXTURE
	{
		_MetalMap = Tantares/parts/core_va_v2/me1
	}

	FLOAT
	{
		_MetalAlbedoMultiplier = 1.5
	}
}
```

# Config Step 3
You can then use this material definition across multiple parts. In the part config, simply add a SHABBY_MATERIAL_REPLACE.
This does not need to be patched in with module manager, etc. This will be completely ignored if the user doesn't have Shabby / Resurfaced.

## Only replacing specific materials.
In the example below, we are saying that the part `alnair_v2_crew_s2_1` should use the `va_v2_m1` material we defined above.
`targetMaterial = m1` means the new `va_v2_m1` material should only replace the `m1` material on the original part (i.e. if you used separate materials for the body and windows on a capsule, you may only want to replace the body.

```
SHABBY_MATERIAL_REPLACE
	{
		materialDef = va_v2_m1
		targetMaterial = m1
	}
```

## Only replacing specific transforms.

You can replace only certain meshes / transforms in your part using a target mesh, as so:

```
SHABBY_MATERIAL_REPLACE
	{
		materialDef = mek_mok_m1
		targetTransform = mesh1
	}
```

This way, only the mesh called `mesh1` would have its material replaced.
This is probably only useful in niche scenarios, and material replacement is most likely an easier workflow for conversion.

## Full Part Config Example:

```
PART
{

	name = alnair_v2_crew_s2_1
	module = Part
	author = tantares

	MODEL
	{
		model = Tantares/parts/core_va_v2/alnair_v2_crew_s2_1
	}

	scale = 1.0
	rescaleFactor = 1.0

	SHABBY_MATERIAL_REPLACE
	{
		materialDef = va_v2_m1
		targetMaterial = m1
	}
```


