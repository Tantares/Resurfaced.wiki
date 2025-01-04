This is a quick and dirty guide to converting a colored multi-surface Bumped Specular material to one that is PBR-based using Resurfaced shaders.
# Gather Your Tools
You will need: 
* The Resurfaced shaders
* A Unity scene as per https://github.com/Tantares/Resurfaced/wiki/Resurfaced#unity-step-1
* The texture assets for your model

# A Team Color Material

The shader you'll be using is `Resurfaced/Standard (TC)`. The TC stands for team color. A completed material that uses  this shader looks something like this:
![image](https://github.com/user-attachments/assets/e4becc41-053d-4e50-b311-5d37abc9465e)
It uses the following maps
* Albedo (RGBA)
  * RGB - normal PBR albedo color
  * A - normal PBR Smoothness
* Metal (RGB)
  * R - normal PBR Metalness
* Bump (RGBA, normal map)
  * A good ol' normal map
* Emission (RGB, optional)
  * RGB emissive color
* Team Color (RGBA)
  * R - Primary TC mask
  * G - Secondary TC mask
  * B - Team Color Smoothness
  * A - Team Color Metalness

This material lets you make surfaces that are by default one Albedo/Smooth/Metal value per pixel and can be colored by 2 different user-chosen colors. The areas covered by those colors can be set to pull their Smoothness and Metalness from an alternate value stored in the TC texture. By convention, the idea is to set up the texture so the default textures represent a bare metal surface and the TC textures represent a very smooth paint surface. 

The workflow for building a material looks like this:
* A. Decide what areas on your model will have team color
* B. Author the base textures
  * i. Albedo
  * ii. Smoothness
  * iii. Metalness
  * iv. Normal
* C. Author the Team Color masks
* D. Author the Team Color additional data
  * i. Metalness
  * ii. Smoothness

This guide wil walk through doing this for a texture. 

# A. Decisions

Take a picture of your base object and mark it up with your ideas for colors. For this one I'm gong to use primary TC on most of it, and secondary on just the rungs. 

![image](https://github.com/user-attachments/assets/d90727ce-0dd5-46fc-9554-72e022fa87d8)

![image](https://github.com/user-attachments/assets/f9c649df-7676-4394-849f-631ce9397d56)


# B. Base Textures

Next, we're going to author the textures. 

## Albedo 

To make our albedo texture we will adjust the Diffuse texture from the previous workflow. I start by saving a copy of the file with a `-a` for Albedo suffix so things don't get confused. Here's what this looks like:

![image](https://github.com/user-attachments/assets/fcb7107c-e1af-41e5-ab42-9d2820b21454)

We're first off going to change all that white painted metal to... TCable metal, and adjust the metals to PBR-valid albedo values. To select the right colors you can use the palette, or you can roll your own. Notice that I've removed all the white and I've also removed the blue things, which are handles

![image](https://github.com/user-attachments/assets/a1f6d316-d082-4f34-b00e-d696c2931807)

The other thing to do quickly here is to change the base colors of any nonmetals. Compared to the standard Restockish color palette, I find I need to go up by 10 points in S/V for colors. This is most evident here on the window.

We're also going to need to do some work to turn the 'white' into 'metal'. For my textures this involves removing the various 'paint noise' layers I use and drawing new metal burnish layers. I cranked up the opacity here to show you:

![image](https://github.com/user-attachments/assets/e631a20d-4001-4558-ad99-6c02dee47a0b)

Here's the more-or-less final albedo:

![image](https://github.com/user-attachments/assets/3eaf3af7-a14f-4d2e-aeb0-96642ce23734)


## Smoothness

Smoothness is a pain. I start with the Specular map but it'll need some changes: 

![image](https://github.com/user-attachments/assets/e86c472a-c6c5-48f3-97df-87c618d27d41)

Similar to the albedo map, we go through and use PBR smoothness values throughout and **IMPORTANTLY** a specific TC metal smoothness on the areas that will have TC. 

![image](https://github.com/user-attachments/assets/872c4e94-5e41-43e1-9061-da3317c06b04)

For the look i'm going for, I actually invert the edgewear on metallized areas and cut its opacity to 50%. If you're using layer effects to do edges, check those too. In addition, I crank up the metal noise layer and the burnishing layer to get the brightness to a good place

![image](https://github.com/user-attachments/assets/a65dd357-f414-4ba4-9ebe-05ff21a8950b)

Then I dump that smoothness map into the albedo texture's alpha.  

## Metalness

To make the metalness texture, save off a copy of the albedo with a `-m` suffix. 

Metalness is pretty easy. With the exception of very specific materials, everything will be black or white. Watch for things that should be holes in your texture (deep holes) but otherwise eliminate things like plating. These will be managed by normals and smoothness. 

![image](https://github.com/user-attachments/assets/d48e5554-7577-4365-828d-ee58dc1adb1b)

## Bump/Normal

For this map just use your existing normal/bump combo. I find I get some decent mileage over tweaking the intensity though.

At this point you can actually preview it in the viewport and it won't look too terrible. It will look over-shiny on the team colored areas. This is intentional - the metallic team color without any assigned team color properties should be 'maximum smooth'. 

![image](https://github.com/user-attachments/assets/e5e34783-f37a-4ecf-b5af-348dc00c33f4)

# C. Team Color Masks

So, now, putting the color back. We will start off by opening the Albedo texture and saving a copy of it, with the suffix `-tc` for convention. We'll also grab the `tc_template.psd` and drag its layers to the *top* of the `-tc`. file.

Let's take a look at the way this template is structured:

![image](https://github.com/user-attachments/assets/e47fdfa1-e568-43c2-857f-b95908c5afa4)

This is laid out so each of the maps can be authored in black and white, and transformed to fit into the R/G/B/A channels as needed. For example, to author the Priamry TC, we add layers between the `TC1Back` and `TC Red Ramp` layers. You can also turn on and off each group to work on them as neeed. 

## Primary TC

First, I copy all the layers from the Albedo that make up the TC area into the TC1 section of the template. I also copy in layers that create detail in the color - hull lines, shadows, darkened imperfections, etc. This creates the thing we're working on 

![image](https://github.com/user-attachments/assets/f19e4592-4510-4654-bc6e-2e1cd951eed0)

A reminder - we're working on a greyscale gradient-mapped image. So things you paint as white will turn bright red - the areas where TC is strongest. 

![image](https://github.com/user-attachments/assets/78b8ef9f-4746-47d6-b784-3ce2b2596aa4)

This whole bit is a little artistic. You want to adjust the layers so areas where TC is present are basically white, with a few small imperfections. You can erase TC in some areas using layer masks to chip more of the paint off and show the base metal if you wish. I get good results from preserving hull lines and similar features, and preserving but reducing shadows. 

![image](https://github.com/user-attachments/assets/cce92757-7878-4b54-92aa-53373f467606)

This takes some work. Preview in editor with a white TC to ensure you are doing what you want: 
![image](https://github.com/user-attachments/assets/f0c94fb5-8979-43cd-ac50-edb50fa0e496)

## Secondary TC

This is identical! But you do with the secondary layers, so you're authoring in green:
![image](https://github.com/user-attachments/assets/d8c7b09e-d89d-4bcc-8813-bbfe73dfd3fd)

![image](https://github.com/user-attachments/assets/6eba8ea3-18fd-4e39-a6df-2f7497a8169d)

# D. Team Color Data

Ok, the last set of data you need to author is the TC metalness and smoothness, which is done in the `-tc` texture.

## Metalness

This is just like the metal map from the base maps, but with the areas you painted with TC removed from the metal area. Simple enough

![image](https://github.com/user-attachments/assets/416e46ca-a689-4e53-9897-d9acd4d848ba)

Don't forget to push this set of layers into the alpha channel.

## Smoothness

This is a smoothness map like the one from the Albedo's alpha channel, but again, assuming TC exists. Be careful to make sure the edgewear is not black for TC areas in this one - it's not metal now!

![image](https://github.com/user-attachments/assets/b46038cd-ca63-4499-b5ff-bb39dffe71c9)

The final TC map will look kinda crazy.

![image](https://github.com/user-attachments/assets/901747ea-e00e-4ad4-9f3c-b71c4bffbca5)

# Final Notes

The Technicolor swatches use the following sets of values. 

![image](https://github.com/user-attachments/assets/68f71cd3-2797-41d7-89c8-cb0e46bc9f8f)

To set up something like the swatches in the editor, 

* For metallic colors, **Metal **-> 1, **Smooth**-> 0.6 to 1.0, **MetalBlend **and **SmoothBlend  **-> 0.0
* For paint colors, **Metal **-> 0, **Smooth**-> 0.5 to 0.8, **MetalBlend **and **SmoothBlend  **-> 1.0
* For plasticky colors, **Metal **-> 0, **Smooth**-> 0.8 to 1.0, **MetalBlend ** -> 0.0 and **SmoothBlend  **-> 0.5-0.7

White paint with yellow paint handles:

![image](https://github.com/user-attachments/assets/76a73a8f-4faa-4aa3-b303-355ba6925db3)

Metal with gold handles:

![image](https://github.com/user-attachments/assets/10a64645-03c3-43be-98d8-c792e65be9b5)

Plasticky white with blue handles:

![image](https://github.com/user-attachments/assets/63d7776e-cf90-44dd-8d9a-a2c97a859f91)
