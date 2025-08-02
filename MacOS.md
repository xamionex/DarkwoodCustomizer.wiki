## MacOS Installation
_This mod uses BepInEx for it's loader_
***
**WARNING**: Images are from Linux since I don't have a mac, but it should be the same.
***
1. [Download BepInEx](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.2) and unzip it into your game folder, if you're not sure which version [click here](https://github.com/BepInEx/BepInEx/releases/download/v5.4.23.2/BepInEx_macos_x64_5.4.23.2.zip)
2. The directory should look like this:\
![Game Folder](https://github.com/xamionex/DarkwoodCustomizer/raw/main/images/linux-directory.png)
3. Add permissions to bepinex to allow it to run:\
![Right Click](https://github.com/xamionex/DarkwoodCustomizer/raw/main/images/linux-right-click.png)\
![Properties](https://github.com/xamionex/DarkwoodCustomizer/raw/main/images/linux-properties.png)\
![Permissions](https://github.com/xamionex/DarkwoodCustomizer/raw/main/images/linux-permissions.png)
4. Then put `DarkwoodCustomizer.dll` into `BepInEx/plugins/`
5. (Optional) [Download configuration manager here](https://github.com/xamionex/DarkwoodCustomizer/wiki/Configuration-using-ConfigurationManager)
6. Resulting plugins folder should look like this:\
![image](https://github.com/xamionex/DarkwoodCustomizer/raw/main/images/linux-plugin-directory.png)
7. If running the game on steam you need to add this to your launch options:\
`./run_bepinex.sh ./Darkwood.x86_64 && echo "%command%"`