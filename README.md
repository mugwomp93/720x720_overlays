**A collection of 720x720 overlays for the RG CubeXX and other devices. Tested on muOS Pixie and Knulli Scarab (via Retroarch settings and overrides).**<br><br>
*For **Knulli-specific** packages of my overlays (i.e., if you'd prefer to use the built-in Knulli configuration and don't want to mess around with Retroarch), see my new [Knulli repository](https://github.com/mugwomp93/Knulli_Customization).*

# Contents
1. [Game Boy Advance](https://github.com/mugwomp93/720x720_overlays/tree/main#game-boy-advance)
2. [Game Boy Pocket (integer scale)](https://github.com/mugwomp93/720x720_overlays/tree/main#game-boy-pocket-integer-scale)
3. [Game Boy Bivert](https://github.com/mugwomp93/720x720_overlays/tree/main#game-boy-bivert)
4. [Game Boy Pocket & Light (non-integer scale)](https://github.com/mugwomp93/720x720_overlays/tree/main#game-boy-pocket--light-non-integer-scale)
5. [Game Boy Color](https://github.com/mugwomp93/720x720_overlays/tree/main#game-boy-color)
6. [Game Gear](https://github.com/mugwomp93/720x720_overlays/tree/main#game-gear)
7. [Neo Geo Pocket Color (non-integer scale)](https://github.com/mugwomp93/720x720_overlays/tree/main#neo-geo-pocket-color-non-integer-scale)
8. [Neo Geo Pocket Color (integer scale)](https://github.com/mugwomp93/720x720_overlays/tree/main#neo-geo-pocket-color-integer-scale) (New)
9. [Consoles](https://github.com/mugwomp93/720x720_overlays/tree/main#consoles) (New)
10. [Assorted 1playerinsertcoin Grid Overlays](https://github.com/mugwomp93/720x720_overlays/tree/main#assorted-1playerinsertcoin-grid-overlays) - GBA, GBC, GG, NGPC, PICO-8

# Notes
- **IMPORTANT:** The installation and configuration instructions for these overlays will instruct you to save files in the retroarch > overlays and retroarch > shaders directories. Depending on which CFW you're using, you may be able to instead save these files elsewhere and navigate to them in the retroarch menu, and/or the retroarch folder may be on a Linux partition and not easily accessible. Please refer to the documentation for your specific CFW for the best method to add these overlays.

- All of the RGB overlay grids were created by [1playerinsertcoin](https://www.reddit.com/u/1playerinsertcoin/s/yhapRMwOJz). Since they don't have a 720x720 device, I fixed the alignment where necessary and reviewed different versions. As such, credit for all of the good qualities of these grids goes to 1playerinsertcoin. Any deficiencies are my own.

### Notes regarding sample images:
- ***Gridlines:***<br>
The apparent (un)evenness of gridlines in the images below depends on a number of factors, including the size, resolution, and % zoom of the viewing display, as well as any scaling applied by Github. Your best bet to avoid scaling artifacts is to download the individual images and view at 100% zoom. For best viewing, I've found that 100% zoom on a 14" QHD screen gives a fairly accurate representation of real-life size and appearance.
- ***Colors:***<br>
Screenshots are recorded at a default brightness. As a result, images with dark overlays appear very dark. I've altered the brightness, contrast, and saturation of the sample images to better approximate what you can expect to see on device, but they're not completely accurate to real life. For the images with dark overlays, I've included insets of the unedited screenshots at 2x zoom to give a better idea of the relative effects of the grid overlays as playing with the image parameters can alter the apparent strength etc. of the gridlines relative to the image behind them. Note also that ymmv depending on your viewing display.

# [Game Boy Advance](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/GBA)
![GBA_composite](https://github.com/user-attachments/assets/6a271299-2919-49e3-b321-c905eaf8cbd6)

It seemed a shame not to add some border decorations to 1playerinsertcoin's awesome [3x GBA integer-scale overlay](https://github.com/mugwomp93/720x720_overlays/tree/main#assorted-1playerinsertcoin-grid-overlays), so after some time to think about what I wanted, here it is. I started with [gonejack's GBA overlay for the RGB30](https://github.com/gonejack/rgb30) and added my own twist. I've included both a regular and darker version, which uses a slightly darker gray at the top and bottom edges for playing in lower light conditions to help minimize any sort of "glow". I've also included versions without the grid for those who would prefer to use shaders.

## Configuration
<details>
  <summary>Click for installation and settings</summary>

  ### Installation:

  - [Download](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/GBA) both the .png and .cfg files for your preferred version(s) and save them to your retroarch > overlays folder<br>
  - *Note: You can make subfolders if desired; I save mine to retroarch > overlays > mugwomp93 > 720x720 to help keep things organized*

  ### Settings:

  #### 1. Apply the Overlay:
  
    Quick Menu > On-Screen Overlay

         Display Overlay > ON

         Overlay Preset...
           > Navigate to where you saved the .png and .cfg files and select your preferred version

         Overlay Opacity > 1.00
 
  #### 2. Scaling Settings:
    
      Main Menu > Settings > Video > Scaling
    
          Integer Scale > ON
    
          Integer Scale Axis > Y
    
          Integer Scale Scaling > (shouldn't matter)
    
          Aspect Ratio > Core provided
    
          Viewport Anchor Bias X > 0.50
    
          Viewport Anchor Bias Y > 0.50
    
          Bilinear Filtering > OFF
    
          Crop Overscan > OFF

  #### 3. Save an Override

      Quick Menu > Overrides > Save Content Directory Overrides
</details>

### Notes:
- ***This is a dark overlay. You'll want to increase your screen brightness for best results.***
- A version of this overlay without border graphics and shadows is available below in [assorted 1playerinsertcoin grid overlays](https://github.com/mugwomp93/720x720_overlays/tree/main#assorted-1playerinsertcoin-grid-overlays).

# [Game Boy Pocket (integer scale)](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/GB)
<img width="1900" height="820" alt="GB_Pocket_4x_integer" src="https://github.com/user-attachments/assets/ba66f946-70a0-485c-8770-8428158a588e" />

Not much to say other than I'm pretty pleased with this one. It uses the Special 4 (TI-83 Legacy) internal palette and there are versions for use either with the [pixel transparency shader](https://github.com/mattakins/Pixel_Transparency/releases/tag/1.1) or without (the shader changes the palette slightly, so the overlay was adjusted to match).<br>

## Configuration
<details>
  <summary>Click for installation and settings</summary>

  ### Installation:

  - [Download](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/GB) both the .png and .cfg files for your preferred version (pixel transparency or no shader) and save them to your retroarch > overlays folder.
  - Optional: If you want to use the pixel transparency shader and it's not already included in your CFW, download it from [here](https://github.com/mattakins/Pixel_Transparency/releases/tag/1.1) (note: make sure to download the glsl version and not the slang version) and extract the zip to your retroarch > shaders folder.

  ### Settings:

  #### 1. Core Options

    Quick Menu > Core Options:

        GB Colorization > Internal

        Internal Palette > Special 4 (TI-83 Legacy)

        Manage Core Options > Save Content Directory Options
  
  #### 2. Apply the Overlay:
  
    Quick Menu > On-Screen Overlay

         Display Overlay > ON

         Overlay Preset...
           > Navigate to retroarch > overlays > mugwomp93 and select the version you downloaded
                          
         Overlay Opacity > 1.00

   #### 3. (Optional) Apply the Shader:

    Quick Menu > Shaders

        Video Shaders ON

        Load Preset...
          > Navigate to retroarch > shaders > pixel_transparency-glsl > handheld and select pixel_transparency.glslp

        Apply Changes

        Shader Parameters...

            Shadow X offset > 1.00
            
            Shadow Y offset > 1.00

            Shadow opacity > 0.52

        Save Preset > Save Content Directory Preset
        
  #### 4. Scaling Settings:
    
    Main Menu > Settings > Video > Scaling
    
        Integer Scale > ON
    
        Integer Scale Axis > Y
    
        Integer Scale Scaling > Underscale
    
        Aspect Ratio > Custom
    
            Custom Aspect Ratio (X Position) > 0
    
            Custom Aspect Ratio (Y Position) > 60
    
            Custom Aspect Ratio (Width) > 640 (4x)
    
            Custom Aspect Ratio (Height) > 576 (4x)
    
        Viewport Anchor Bias X > 0.50
    
        Viewport Anchor Bias Y > 0.00 (try 1.00 if the image isn't properly aligned with 0.00)
    
        Bilinear Filtering > OFF
    
        Crop Overscan > OFF
  
  #### 5. Save an Override

    Quick Menu > Overrides > Save Content Directory Overrides
    
</details>


# [Game Boy Bivert](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/GB)
![Bivert_composite](https://github.com/user-attachments/assets/34f56db8-8470-4318-806a-e10fba606880)

Since I'm too paranoid of messing up the mod to [bivert](https://share.google/9UfGI6dnuoHDZfPC1) [my](https://share.google/gKa4aEo0yrGUetiSJ) [Game Boy Pocket](https://share.google/ORsP1ffJJTIlNehBt), I thought I would make an overlay instead. This overlay works in combination with a custom palette and has an orange-purple gradient effect to help simulate more realistic lighting.<br>

## Configuration
<details>
  <summary>Click for installation and settings</summary>

  ### Installation:

  - [Download](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/GB/GB_Bivert.zip) GB_Bivert.zip.
  - Copy the contents of the overlays folder to your retroarch > overlays folder.
  - Copy the palettes folder (containing default.pal) to your BIOS folder (/mnt/mmc/MUOS/bios/ for a 1 SD installation; this may be different for Goose). Note that this will overwrite any custom palettes you are currently using, so make sure to rename or back them up if you don't want to lose them.

  ### Settings:

  #### 1. Core Options

    Quick Menu > Core Options:

        GB Colorization > Custom

        Manage Core Options > Save Content Directory Options
  
  #### 2. Apply the Overlay:
  
    Quick Menu > On-Screen Overlay

         Display Overlay > ON

         Overlay Preset...
           > Navigate to retroarch > overlays > mugwomp93 and select GB_bivert
                          
         Overlay Opacity > 1.00

   #### 3. Scaling Settings:
    
    Main Menu > Settings > Video > Scaling
    
        Integer Scale > ON
    
        Integer Scale Axis > Y
    
        Integer Scale Scaling > Underscale
    
        Aspect Ratio > Custom
    
            Custom Aspect Ratio (X Position) > 0
    
            Custom Aspect Ratio (Y Position) > 61
    
            Custom Aspect Ratio (Width) > 640 (4x)
    
            Custom Aspect Ratio (Height) > 576 (4x)
    
        Viewport Anchor Bias X > 0.50
    
        Viewport Anchor Bias Y > 0.00 (try 1.00 if the image isn't properly aligned with 0.00)
    
        Bilinear Filtering > OFF
    
        Crop Overscan > OFF

  #### 4. Save an Override

    Quick Menu > Overrides > Save Content Directory Overrides
    
</details>

### Notes:
- The colors aren't intended to be 100% true to real life. Consider them "inspired by" instead of accurate representations.

# [Game Boy Pocket & Light (non-integer scale)](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/GB)
![GBP_composite_old](https://github.com/user-attachments/assets/ce76aa4e-c212-4123-9635-7dfa32571237)
![GBL-Blue_composite_old](https://github.com/user-attachments/assets/57ab535c-8530-4d43-91bc-7ab7c3388934)
*I've noticed that the colors of the Game Boy Light palette in the images above vary significantly depending on the display they're being viewed on. If they appear desaturated, be assured that they're not when viewed on device.*<br><br>

These overlays work with a shader preset to produce custom palettes and a subtle pixel shadow effect. The shader preset is a combination of the [sharp-shimmerless interpolation shader](https://github.com/Woohyun-Kang/Sharp-Shimmerless-Shader) and gb-pass4 from Gameboy Shader 0.2.2. I've bundled copies of these shaders up in their own folder, both to keep everything tidy and because I modified the gb-pass4 palette files, but any credit should go to their original creators.<br><br>

***Note for the GBP version: Instead of using my custom preset as decribed in the configuration section below, you can set the GB Colorization palette to Internal > Special 4 (TI-83 Legacy), apply the sharp-shimmerless shader (already included in muOS and Knulli), and append the new [pixel transparency shader](https://github.com/mattakins/Pixel_Transparency/releases/tag/1.1) (make sure to download the glsl version and not the slang version), which to my knowledge isn't yet included in current versions of popular CFW but I expect will be in upcoming releases. The default pixel transparency settings are fairly good, and you can adjust them to dial in your preferred look (contrast, shadow offset, etc).***

## Configuration
<details>
  <summary>Click for installation and settings</summary>

  ### Installation:

  - [Download](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/GB/GBP_GBL_non-integer.zip) GBP_GBL_non-integer.zip and copy the contents of the shaders and overlays folders to your retroarch > shaders and retroarch > overlays folders, respectively.

  ### Settings:

  #### 1. Core Options

    Quick Menu > Core Options:

        GB Colorization > Off

        Manage Core Options > Save Content Directory Options
  
  #### 2. Apply the Overlay:
  
    Quick Menu > On-Screen Overlay

         Display Overlay > ON

         Overlay Preset...
           > Navigate to retroarch > overlays > mugwomp93 > 720x720 and select your preferred overlay (GB Pocket or Light)

         Overlay Opacity > 1.00

  #### 3. Apply the Shader Preset:
  
    Quick Menu > Shaders

        Video Shaders ON

        Load Preset...
          > Navigate to retroarch > shaders > mugwomp93 and select the preset that corresponds to the overlay you selected

        Apply Changes

        Save Preset > Save Content Directory Preset

  #### 4. Scaling Settings:
    
    Main Menu > Settings > Video > Scaling
    
        Integer Scale > OFF
    
        Integer Scale Axis > (shouldn't matter)
    
        Integer Scale Scaling > (shouldn't matter)
    
        Aspect Ratio > Custom
    
            Custom Aspect Ratio (X Position) > 0
    
            Custom Aspect Ratio (Y Position) > 25
    
            Custom Aspect Ratio (Width) > 720
    
            Custom Aspect Ratio (Height) > 648
    
        Viewport Anchor Bias X > 0.50
    
        Viewport Anchor Bias Y > 1.00 (try 0.00 if the image isn't properly aligned with 1.00)
    
        Bilinear Filtering > OFF
    
        Crop Overscan > OFF

  #### 5. Save an Override

    Quick Menu > Overrides > Save Content Directory Overrides  
</details>

### Notes:
- ***These are bright overlays. You'll want to decrease your screen brightness for best results.***
- The colors aren't intended to be 100% true to the original devices. Consider them "inspired by" instead of accurate representations.
- Pixellate and pixel_aa produce slightly better interpolation results than sharp-shimmerless, but they're more resource intensive and can produce lag and audio issues in more demanding games on the CubeXX (e.g., Donkey Kong Land) so I've stuck with sharp-shimmerless.
- You may notice that some of the pixel shadows are bisected by the grid lines. I don't really notice this on device (it's much more apparent in the screenshots), but if it bothers you, you can adjust Shadow Offset Vert in the shader parameters to +4.50. This will position the shadows at a full 1 game pixel offset, 45 degrees down and left of their respective pixels.
- I suggest leaving Shadow Offset Horiz at 4.50 as the preset value adds a shadow on the right edge of the screen that the overlays are design to complement. They may look weird if you reduce the horizontal shadow or change the direction. Similarly, the edge shadows on the overlay may look strange if used without the shader preset.

# [Game Boy Color](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/GBC)
![GBC_composite_old](https://github.com/user-attachments/assets/c8590cfa-59a3-466b-aeb4-a6faf8c1a503)

1playerinsertcoin was kind enough to create a number of iterations of this overlay grid for testing. I think the final version looks fantastic, which is especially impressive considering they don't have a 720x720 device.

## Configuration
<details>
  <summary>Click for installation and settings</summary>

  ### Installation:

  - [Download](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/GBC) both GBC_720x720.png and GBC_720x720.cfg and save them to your retroarch > overlays folder<br>
  - *Note: You can make subfolders if desired; I save mine to retroarch > overlays > mugwomp93 > 720x720 to help keep things organized*

  ### Settings:

  #### 1. Core Options

    Quick Menu > Core Options:

        GB Colorization > GBC

        Color Correction > GBC Only

        Color Correction Mode > Accurate

        Color Correction - Frontlight Position > Above Screen (lighter, more realistic GBC colors) or Central (darker, more vibrant colors)

        Interframe Blending	> Simple (NOTE: If you don't like the image ghosting, turn it OFF, but you may see flickering elements in games.)

        Manage Core Options > Save Content Directory Options
  
  #### 2. Apply the Overlay:
  
    Quick Menu > On-Screen Overlay

         Display Overlay > ON

         Overlay Preset...
           > Navigate to where you saved the .png and .cfg files and select GBC_720x720.cfg

         Overlay Opacity > 1.00

  #### 3. Apply Shaders:
  
- *Note 1: If you're using muOS, sharp-shimmerless is applied by default. There's no need to change the shader settings.*
  
- *Note 2: If sharp-shimmerless isn't available on your device, you can use interpolation > sharp-bilinear instead. Or you can download sharp-shimmerless from [here](https://github.com/Woohyun-Kang/Sharp-Shimmerless-Shader).*
    
      Quick Menu > Shaders

          Video Shaders ON

          Shader Passes > 1
        
              Shader #0: sharp-shimmerless > shaders > sharp-shimmerless.glsl

              Shader #0 Filter: Linear

              Shader #0 Scale: Default

          Apply Changes

          Save Preset > Save Content Directory Preset
 
  #### 4. Scaling Settings:
    
      Main Menu > Settings > Video > Scaling
    
          Integer Scale > OFF
    
          Integer Scale Axis > (shouldn't matter)
    
          Integer Scale Scaling > (shouldn't matter)
    
          Aspect Ratio > Custom
    
              Custom Aspect Ratio (X Position) > 0
    
              Custom Aspect Ratio (Y Position) > 25
    
              Custom Aspect Ratio (Width) > 720
    
              Custom Aspect Ratio (Height) > 648
    
          Viewport Anchor Bias X > 0.50
    
          Viewport Anchor Bias Y > 1.00 (try 0.00 if the image isn't properly aligned with 1.00)
    
          Bilinear Filtering > OFF
    
          Crop Overscan > OFF

  #### 5. Save an Override

      Quick Menu > Overrides > Save Content Directory Overrides
</details>

### Notes:
- ***This is a dark overlay. You'll want to increase your screen brightness for best results.***
- A version of this overlay without border graphics and shadows is available below in [assorted 1playerinsertcoin grid overlays](https://github.com/mugwomp93/720x720_overlays/tree/main#assorted-1playerinsertcoin-grid-overlays). A 4x integer version is also available.

# [Game Gear](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/GG)
![GG_composite_old](https://github.com/user-attachments/assets/ddbb9bc0-8be3-476a-9c94-be6a10da9c1f)

Another 1playerinsertcoin grid. This one doesn't specifically emulate the Game Gear screen (it's also not 4:3, so we've already deviated from reality) but it includes some really nice enhanced LCD subpixel effects.

## Configuration
<details>
  <summary>Click for installation and settings</summary>

  ### Installation:

  - [Download](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/GG) GG_720x720.png and GG_720x720.cfg (and/or GG_720x720_alt.png and GG_720x720_alt.cfg) and save them to your retroarch > overlays folder<br>
  - *Note: You can make subfolders if desired; I save mine to retroarch > overlays > mugwomp93 > 720x720 to help keep things organized*

  ### Settings:

  #### 1. Apply the Overlay:
  
    Quick Menu > On-Screen Overlay

         Display Overlay > ON

         Overlay Preset...
           > Navigate to retroarch > overlays and select GG_720x720.cfg or GG_720x720_alt.cfg

         Overlay Opacity > 1.00

  #### 2. Apply Shaders:
  
- *Note 1: Check to see if sharp-shimmerless is applied by default. If so, there's no need to change the shader settings.*
  
- *Note 2: If sharp-shimmerless isn't available on your device, you can use interpolation > sharp-bilinear instead. Or you can download sharp-shimmerless from [here](https://github.com/Woohyun-Kang/Sharp-Shimmerless-Shader).*
    
      Quick Menu > Shaders

          Video Shaders ON

          Shader Passes > 1
        
              Shader #0: sharp-shimmerless > shaders > sharp-shimmerless.glsl

              Shader #0 Filter: Linear

              Shader #0 Scale: Default

          Apply Changes

          Save Preset > Save Content Directory Preset
   
  #### 3. Scaling Settings:
    
    Main Menu > Settings > Video > Scaling
    
        Integer Scale > OFF
    
        Integer Scale Axis > (shouldn't matter)
    
        Integer Scale Scaling > (shouldn't matter)
    
        Aspect Ratio > Custom
    
            Custom Aspect Ratio (X Position) > 0
    
            Custom Aspect Ratio (Y Position) > 25
    
            Custom Aspect Ratio (Width) > 720
    
            Custom Aspect Ratio (Height) > 648
    
        Viewport Anchor Bias X > 0.50
    
        Viewport Anchor Bias Y > 1.00 (try 0.00 if the image isn't properly aligned with 1.00)
    
        Bilinear Filtering > OFF
    
        Crop Overscan > OFF

  #### 4. Save an Override

      Quick Menu > Overrides > Save Content Directory Overrides
</details>

### Notes:
- ***This is a dark overlay. You'll want to increase your screen brightness for best results.***
- This version uses 1playerinsertcoin's grid at 90% opacity. There's also an alt version that I've mucked around with to desaturate the colors a bit.
- The base version of this overlay at 100% opacity and without border graphics and shadows is available below in [assorted 1playerinsertcoin grid overlays](https://github.com/mugwomp93/720x720_overlays/tree/main#assorted-1playerinsertcoin-grid-overlays). A 4:3 version (no more skinny Sonic) is also available.

# [Neo Geo Pocket Color (non-integer scale)](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/NGPC)
<img width="1900" height="820" alt="NGPC_ver2" src="https://github.com/user-attachments/assets/c10f4d4c-db65-4948-af55-bf7e30924eda" />

And yet another 1playerinsertcoin grid. As with the Game Gear overlay, this one doesn't specifically emulate the NGPC screen, but it includes some really nice enhanced LCD subpixel effects. I wasn't going to make a border for this overlay since there's so little unused screen area, but Reddit user KugelFanger kindly approached me with these excellent versions (NGP and NGPC) and agreed to let me make them available here. 

## Configuration
<details>
  <summary>Click for installation and settings</summary>

  ### Installation:

  - [Download](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/NGPC) whichever version(s) you prefer and save both the .png and .cfg files to your retroarch > overlays folder<br>
  - *Note: You can make subfolders if desired; I save mine to retroarch > overlays > mugwomp93 > 720x720 to help keep things organized*

  ### Settings:

  #### 1. Apply the Overlay:
  
    Quick Menu > On-Screen Overlay

         Display Overlay > ON

         Overlay Preset...
           > Navigate to retroarch > overlays and select your preferred version

         Overlay Opacity > 1.00

  #### 2. Apply Shaders:
  
- *Note 1: Check to see if sharp-shimmerless is applied by default. If so, there's no need to change the shader settings.*
  
- *Note 2: If sharp-shimmerless isn't available on your device, you can use interpolation > sharp-bilinear instead. Or you can download sharp-shimmerless from [here](https://github.com/Woohyun-Kang/Sharp-Shimmerless-Shader).*
    
      Quick Menu > Shaders

          Video Shaders ON

          Shader Passes > 1
        
              Shader #0: sharp-shimmerless > shaders > sharp-shimmerless.glsl

              Shader #0 Filter: Linear

              Shader #0 Scale: Default

          Apply Changes

          Save Preset > Save Content Directory Preset
   
  #### 3. Scaling Settings:
    
    Main Menu > Settings > Video > Scaling
    
        Integer Scale > OFF
    
        Integer Scale Axis > (shouldn't matter)
    
        Integer Scale Scaling > (shouldn't matter)
    
        Aspect Ratio > Core provided
    
        Viewport Anchor Bias X > 0.50
    
        Viewport Anchor Bias Y > 0.00 (try 1.00 if the image isn't properly aligned with 0.00)
    
        Bilinear Filtering > OFF
    
        Crop Overscan > OFF

  #### 4. Save an Override

      Quick Menu > Overrides > Save Content Directory Overrides
</details>

### Notes:
- ***This is a dark overlay. You'll want to increase your screen brightness for best results.***
- The base version of this overlay, centered and without border graphics or shadows is available below in [assorted 1playerinsertcoin grid overlays](https://github.com/mugwomp93/720x720_overlays/tree/main#assorted-1playerinsertcoin-grid-overlays).

# [Neo Geo Pocket Color (integer scale)](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/NGPC)
<img width="1900" height="820" alt="NGPC_integer_example" src="https://github.com/user-attachments/assets/2479b4a6-d1cb-4362-ad7c-4a5b98790319" />

Another 1playerinsertcoin grid. As with the non-integer scale version, this one doesn't specifically emulate the NGPC screen, but it includes some really nice enhanced LCD subpixel effects. I like to use the pixel transparency shader and turn down the screen brightness to give it more of a non-backlit look, but it also looks great (and is brighter) without.

## Configuration
<details>
  <summary>Click for installation and settings</summary>

  ### Installation:

  - [Download](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/NGPC) whichever version(s) you prefer and save both the .png and .cfg files to your retroarch > overlays folder<br>
  - *Note: You can make subfolders if desired; I save mine to retroarch > overlays > mugwomp93 > 720x720 to help keep things organized*

  ### Settings:

  #### 1. Apply the Overlay:
  
    Quick Menu > On-Screen Overlay

         Display Overlay > ON

         Overlay Preset...
           > Navigate to retroarch > overlays and select your preferred version

         Overlay Opacity > 1.00

  #### 2. (Optional) Apply Shaders:
    
      Quick Menu > Shaders

        Video Shaders ON

        Load Preset...
          > Navigate to retroarch > shaders > pixel_transparency-glsl > handheld and select pixel_transparency.glslp

        Apply Changes

        Shader Parameters

             Shadow X Offset > 0.50

             Shadow Y Offset > 0.50

        Save Preset > Save Content Directory Preset
   
  #### 3. Scaling Settings:
    
    Main Menu > Settings > Video > Scaling
    
        Integer Scale > ON
    
        Integer Scale Axis > Y
    
        Integer Scale Scaling > Underscale
    
        Aspect Ratio > Custom
    
            Custom Aspect Ratio (X Position) > 0
    
            Custom Aspect Ratio (Y Position) > 39
    
            Custom Aspect Ratio (Width) > 640 (4x)
    
            Custom Aspect Ratio (Height) > 608 (4x)
    
        Viewport Anchor Bias X > 0.50
    
        Viewport Anchor Bias Y > 0.00 (try 1.00 if the image isn't properly aligned with 0.00)
    
        Bilinear Filtering > OFF
    
        Crop Overscan > OFF

  #### 4. Save an Override

      Quick Menu > Overrides > Save Content Directory Overrides
</details>

### Notes:
- ***This is a dark overlay. You'll want to increase your screen brightness for best results.***
- The base version of this overlay, centered and without border graphics or shadows is available below in [assorted 1playerinsertcoin grid overlays](https://github.com/mugwomp93/720x720_overlays/tree/main#assorted-1playerinsertcoin-grid-overlays).

# [Consoles](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/Consoles)
<img width="3160" height="820" alt="601148371-f61bced9-cc54-45a9-abce-561f38969690" src="https://github.com/user-attachments/assets/bdb02de9-d0b7-4d76-bbe9-22a8665ef75d" />

A collection of 4:3 aspect ratio overlays for various consoles. So far, it includes overlays for NES, SNES, SMS, and Atari 2600. I'll add more as I complete them.

## Configuration
<details>
  <summary>Click for installation and settings</summary>

  ### Installation:

  - [Download](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/Consoles) whichever version(s) you prefer and save both the .png and .cfg files to your retroarch > overlays folder<br>
  - *Note: You can make subfolders if desired; I save mine to retroarch > overlays > mugwomp93 > 720x720 to help keep things organized*

  ### Settings:

  #### 1. Apply the Overlay:
  
    Quick Menu > On-Screen Overlay

         Display Overlay > ON

         Overlay Preset...
           > Navigate to retroarch > overlays and select your preferred version

         Overlay Opacity > 1.00

  #### 2. (Optional) Apply Shaders:

These instructions are for applying the sharp-shimmerless interpolation shader. Obviously, feel free to use whatever shader(s) you want.
  
- *Note 1: Check to see if sharp-shimmerless is applied by default. If so, there's no need to change the shader settings.*
  
- *Note 2: If sharp-shimmerless isn't available on your device, you can use interpolation > sharp-bilinear instead. Or you can download sharp-shimmerless from [here](https://github.com/Woohyun-Kang/Sharp-Shimmerless-Shader).*
    
      Quick Menu > Shaders

          Video Shaders ON

          Shader Passes > 1
        
              Shader #0: sharp-shimmerless > shaders > sharp-shimmerless.glsl

              Shader #0 Filter: Linear

              Shader #0 Scale: Default

          Apply Changes

          Save Preset > Save Content Directory Preset
   
  #### 3. Scaling Settings:
    
    Main Menu > Settings > Video > Scaling
    
        Integer Scale > OFF
    
        Integer Scale Axis > (shouldn't matter)
    
        Integer Scale Scaling > (shouldn't matter)
    
        Aspect Ratio > Core provided
    
        Viewport Anchor Bias X > 0.50
    
        Viewport Anchor Bias Y > 0.50
    
        Bilinear Filtering > OFF
    
        Crop Overscan > OFF

  #### 4. Save an Override

      Quick Menu > Overrides > Save Content Directory Overrides
</details>

# [Assorted 1playerinsertcoin Grid Overlays](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/1playerinsertcoin%20Assorted%20Overlays)
As you may have gathered, 1playerinsertcoin has been very generous with their time in creating overlays for a device they don't even own. In addition to the overlays listed above, they've also created versions for GBA, NGPC, and PICO-8. Since I don't know when I'll get around to making borders for these, I've decided to upload all of the 720x720 overlays they've created for me so others can enjoy. These overlays don't have any border decorations, shadows, etc, and, with one exception, are all centered. Please credit 1playerinsertcoin if you use these to create your own versions.<br>
### Game Boy Advance
- 3x integer<br><br>

  ![GBA_1pic_old](https://github.com/user-attachments/assets/b6bac44a-7286-4557-92db-9d1cc9d58f70)<br><br>

### Game Boy Color
- Non-integer (720x648)
- 4x integer
- 4x integer offset<br><br>

  ![GBC_1pic_old](https://github.com/user-attachments/assets/e145507a-6863-4448-a7f7-4a0e7d2d7b05)<br><br>

### Game Gear
- Non-integer (720x648; square pixels)
- Non-integer 4:3 (720x540; rectangular pixels)<br><br>

  ![GG_1pic_old](https://github.com/user-attachments/assets/4fe76116-ea08-48f1-afc3-13a59cc8d76b)<br><br>

### Neo Geo Pocket Color
- Non-integer (720x684)
- 4x integer<br><br>

  ![NGPC_1pic_old](https://github.com/user-attachments/assets/a533444f-b945-4ffc-8a38-e14613dc5610)<br><br>

### PICO-8
- Non-integer (720x720)<br><br>

  ![PICO_1pic_old](https://github.com/user-attachments/assets/7774d318-3542-4604-b4ef-bf5b00a2073e)<br><br>

## Configuration
<details>
  <summary>Click for installation and settings</summary>
  
  ### Installation:

  - [Download](https://github.com/mugwomp93/720x720_overlays/tree/main/720x720%20overlays/1playerinsertcoin%20Assorted%20Overlays) the .png and .cfg files for the overlay(s) you're interested in and save them to your retroarch > overlays folder.
  - *Note: You can make subfolders if desired; e.g., retroarch > overlays > mugwomp93 > 720x720 > 1playerinsertcoin*

  ### Settings:

  #### 1. Apply the Overlay:
  
    Quick Menu > On-Screen Overlay

         Display Overlay > ON

         Overlay Preset...
           > Navigate to where you saved the .png and .cfg files and select your chosen overlay

         Overlay Opacity > 1.00

  #### 2. Apply Shaders:
  
- *Note 1: If you're using muOS, sharp-shimmerless is applied by default. There's no need to change the shader settings.*
  
- *Note 2: If sharp-shimmerless isn't available on your device, you can try using interpolation > sharp-bilinear (or other interpolation shader) instead. Or you can download sharp-shimmerless from [here](https://github.com/Woohyun-Kang/Sharp-Shimmerless-Shader).*
    
      Quick Menu > Shaders

          Video Shaders ON

          Shader Passes > 1
        
              Shader #0: shimmerless > shaders > sharp-shimmerless.glsl

              Shader #0 Filter: Linear

              Shader #0 Scale: Default

          Apply Changes

          Save Preset > Save Content Directory Preset
   
  #### 3. Scaling Settings (click to expand):
    
  <details><summary>i. Integer scale overlays - except for Perfect_GBC-720p(4x offset)</summary>
    
      Main Menu > Settings > Video > Scaling

          Integer Scale > ON

          Integer Scale Axis > (shouldn't matter)

          Integer Scale Scaling > Underscale

          Aspect Ratio > Core provided

          Viewport Anchor Bias X > 0.50

          Viewport Anchor Bias Y > 0.50

          Bilinear Filtering > OFF

          Crop Overscan > OFF
  </details>

  <details><summary>ii. Perfect_GBC-720p(4x offset)</summary>

      Main Menu > Settings > Video > Scaling

          Integer Scale > ON

          Integer Scale Axis > (shouldn't matter)

          Integer Scale Scaling > Underscale

          Aspect Ratio > Custom

              Custom Aspect Ratio (X Position) > 0

              Custom Aspect Ratio (Y Position) > 41

              Custom Aspect Ratio (Width) > 640 (4x)

              Custom Aspect Ratio (Height) > 576 (4x)

          Viewport Anchor Bias X > 0.50

          Viewport Anchor Bias Y > 0.00

          Bilinear Filtering > OFF

          Crop Overscan > OFF
  </details>	

  <details><summary>iii. Non-integer scale overlays</summary>

      Main Menu > Settings > Video > Scaling

          Integer Scale > OFF

          Integer Scale Axis > (shouldn't matter)

          Integer Scale Scaling > (shouldn't matter)

          Aspect Ratio > Core Provided or 4:3 for Perfect_GG-720p(4x3)

          Viewport Anchor Bias X > 0.50

          Viewport Anchor Bias Y > 0.50

          Bilinear Filtering > OFF

          Crop Overscan > OFF
  </details>

  #### 4. Save an Override

      Quick Menu > Overrides > Save Content Directory Overrides
</details>

### Notes:
- ***These are dark overlays. You'll want to increase your screen brightness for best results.***
- The PICO-8 overlay produces a striking effect, but I find it's more comfortable to play at reduced opacity. I usually use ~70-75% depending on the game.
