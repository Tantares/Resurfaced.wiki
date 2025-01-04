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

The workflow for building a material looks like this.
A. Decide what areas on your model will have team color
B. Author the base textures
  i. Albedo
  ii. Smoothness
  iii. Metalness
  iv. Normal
E. Author the Team Color masks
D. Author the Team Color additional data
  i. Metalness
  ii. Smoothness

This guide wil walk through doing this for a texture. 

# A. Decisions

Take a picture of your base object and mark it up with your ideas for colors. For this one I'm gong to use primary TC on most of it, and secondary on just the rungs. 

![image](https://github.com/user-attachments/assets/d90727ce-0dd5-46fc-9554-72e022fa87d8)

![image](https://github.com/user-attachments/assets/f9c649df-7676-4394-849f-631ce9397d56)


# Base Textures

Next, we're going to author the textures. 

## Albedo 

## Smoothness

# Team Color Masks

# Team Color Alternates