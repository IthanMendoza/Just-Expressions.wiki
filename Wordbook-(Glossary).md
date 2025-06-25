# Skin Image File (Skin .png)
The skin image file is a .png file used by Minecraft to display the player’s skin texture.
It’s a low-resolution image, 64×64 pixels size, and follows a structured UV layout.
This layout defines where each body part head, arms, legs, torso and their second layers like headwear (hat), jacket, sleeves, and pants get their texture in-game.

> The layout is slightly different between the default and slim player models, only in the arm areas.

# Low-Resolution Image

If you open your skin file in basic image editors (like the built-in Windows Photo Viewer), the image will appear very small, and it will be difficult to edit accurately.

That’s why it’s important to use a program designed to handle low-resolution textures.
We recommend Blockbench, a free and user-friendly tool specifically made for editing Minecraft textures. It includes just the tools you need, nothing overwhelming.

You can also use Photoshop if you’re familiar with it, but it’s not ideal for beginners for this specific type of editing.

# Blockbench

Blockbench is a free program (available online and offline) built for working with low-resolution textures (like 8×8, 16×16, 64×64 pixels).
It’s widely used for creating Minecraft textures and low-poly models, making it perfect for editing skin files.

* ✅ The online version is just as powerful as the offline one, and you don’t even need to register to use it.
* 👉 Go to [Blockbench.net](https://blockbench.net/) and click the Web App button to launch it in your browser.

## Getting Started
Once inside Blockbench:

1. Click the File tab and choose New Model.
2. Select your skin .png file to load it into the editor.
3. You’re now ready to start editing and adding animated facial features.

## Saving the final image
Click the FIle tab and choose Export Model/Export Image
It will now start downloading the edited skin .png
This is the new image you'll need to Upload to the Minecraft website skin changer, Essential Mod skin changer, or your Launcher Skin changer.

# The Skin Layout

The skin image file follows a specific layout that determines where the head, torso, arms, legs, and their second-layer elements (like hats, jackets, sleeves, and pants) are textured.

The image below shows a simplified version of this layout:
* 🔴 **Red areas** represent the **first-layer** skin textures.
* 🔵 **Blue areas** represent the **second-layer** skin textures.

In the guide images, you’ll notice that the pixels used for animated features are always placed near the 🔴 **Red (first-layer) areas**.
This is because first-layer parts must always have a texture applied. If these areas contain transparent pixels, they will appear completely black in-game when the skin is rendered. 🔵 **Blue (second-layer) areas**, on the other hand, can have transparent pixels or might not be textured at all, so don't use them as reference points.

Use the 🔴 **Red areas and the borders of the texture** as reference points when placing the necessary pixels for the animated features.

The small 🟠 orange areas represent parts of the texture layout that are not used in the slim player model (The one with thinner arms). Keep these in mind when editing your skin image.



