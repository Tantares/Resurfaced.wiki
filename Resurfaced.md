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

# Unity Step 4

When creating a material for a part, you should now see the resurfaced shaders available for selection. You can create a material with these, and specify additional maps for metallicity, as well as tweak a few values:

* Smoothness - How smooth the surface will appear, this is multiplied by the alpha channel of the main texture, so a white alpha map, combined with a smoothness value of 1.0 will result in a very shiny, mirror-like surface.
* Metal Albedo Multiplier - KSP parts traditionally have had quite dark colours for metal parts. This doesn't work very well with PBR rendering. This value allows you to make metal parts of the mesh brighter. We recommend a value of 1.5 for most existing KSP art assets.
* Metalness - How "Metal" the part is. This is multiplied by the metal map. A spot which is white on the metal map, with a metalness value of 1.0 will look metallic, rather than plastic / non-metal.


![image](https://github.com/user-attachments/assets/c6321b2e-bdfa-4212-883b-0e06054fb0e7)

# Unity Step 5

This is worth a fair _**warning**_, if you export a part through Part Tools with a Resurfaced material applied, you don't need to do any config work to make it work in KSP.

**However**, doing so means that Shabby and Resurfaced are a hard dependency for your mod, and users will need it installed. Think carefully if you want that to be the case.

We typically would recommend exporting the part using the traditional Bumped Specular (etc.) part tools shaders. You can then apply the new shaders to your parts through optional configs. This gives users with Resurfaced the full feature set, but the parts will still work if a user doesn't have the mod.


