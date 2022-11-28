Audacity supports themes via files called ImageCache.png

**Note:** It is recommended to only use the ImageCache.png to distribute themes, not to author them. This is due to the ImageCache breaking whenever buttons are added or removed from Audacity, which may happen more often in the coming releases. 

# Making custom themes from source

Audacity stores the source files for the built-in themes in [`libraries/lib-theme-resources/`](https://github.com/audacity/audacity/tree/master/libraries/lib-theme-resources) as a group of individual files. 

To create a theme out of this, use the following steps:

## Set up a build environment

1. get a copy of the audacity source and set up a build environment. Details can be found in [BUILDING.md](https://github.com/audacity/audacity/blob/master/BUILDING.md). 

## Set up a new theme

2. Copy an existing theme folder in lib-theme-resources to create a base for your own theme and rename it with your theme name (for this example, `Yourtheme`). 
3. Replace all relevant files with your own themed versions. Some files found in the sources are no longer (or not yet) used in current versions of Audacity.   
Note: Make sure to use an editor that's capable of handling transparencies - MSPaint will not work. Additionally, make sure to not resize any images. 
4. Compile Audacity. At this stage, no modifications are visible yet inside Audacity. 
5. Go to your build folder. In `(build)/utils/Debug/`, you'll find an image-compiler executable. 
6. Open a terminal and launch the image-compiler as thus: `./image-compiler /full/path/to/source/libraries/lib-theme-resources/ Yourtheme`  
On Windows, it's called `image-compiler.exe` and all `/` get replaced by `\`.  
`yourtheme` is the name of the folder you created in step 2. Note: It's *not* part of the path to lib-theme-resources, there's a space inbetween. 
7. In lib-theme-resources, there is now a file called `YourthemeThemeAsCeeCode.h`. This is a compiled version of the theme. 
8. Create a copy of ClassicThemeAsCeeCode.cpp and edit it:  
```cpp
static const std::vector<unsigned char> ImageCacheAsData {
// Include the generated file full of numbers
#include "YourthemeThemeAsCeeCode.h"
};

static ThemeBase::RegisteredTheme theme{
   /* i18n-hint: the name of a theme */
   { "Yourtheme", XO("Your theme") }, PreferredSystemAppearance::Light, ImageCacheAsData
                                   //PreferredSystemAppearance can be Light, Dark, and HighContrastDark. 
                                   //It gives a hint to the OS what kind of theme you'd prefer for the 
                                   //system-native buttons, but usually is ignored.
};
```
9. Open lib-theme-resources' CMakeLists.txt file and add your theme like the others: 
```cmake
foreach( pair
   "classic;ClassicThemeAsCeeCode"
   # ...
   "yourtheme;YourthemeAsCeeCode"

# ...

set( SOURCES
   ClassicThemeAsCeeCode.cpp
   ClassicThemeAsCeeCode.h
   # ...
   YourthemeThemeAsCeeCode.cpp
   YourthemeThemeAsCeeCode.h
```
10. In `libraries/lib-theme/Theme.cpp`'s function `GUITheme()`, add your theme to the list: 
```cpp
     static const Identifier names[] = {
         "classic", "light", "dark", "high-contrast", "yourtheme"
      };
```

## Enable experimental theming options

11. In src/Experimental.cmake, uncomment the THEME_PREFS flag (remove the `#` before `THEME_PREFS`):
```cmake
   #August 2009 - Theming not locked down enough for a stable release.
   # This turns on the Theme panel in Prefs dialog. It is independent of THEMING.
   THEME_PREFS
```
12. Compile and run Audacity. 

## Export the ImageCache.png

13. Open the preferences. 
14. In the Interface preferences, untick the option "Blend system and Audacity theme". 
15. Press OK and restart Audacity.
16. You'll see an experimental option called Theme:  
![image](https://user-images.githubusercontent.com/87814144/204311961-b2faea23-1784-4616-9141-2a04073353ef.png)  
From here, you can do various things. Most importantly, "Save Theme Cache" creates the ImageCache.png you can share with other people. It will be stored in the Theme folder of the Audacity settings (ie %appdata%\Audacity if on Windows and not using Portable Settings).

# Editing the ImageCache.png directly

If you want to avoid the dance described above, you can also edit the ImageCache.png directly. A copy for the version found in 3.2.x can be found below.

[3.2.0 imagecache.zip](https://github.com/audacity/audacity/files/10104404/3.2.0.imagecache.zip)

But again, this version of the ImageCache will likely only work for one version of Audacity. 




