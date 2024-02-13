## Linux Setup
0. I highly recommend you use the windows version on proton over native Linux version as it's a lot easier to use, you do need to install donet 8 through "Protontricks" or use version [1.1.8](https://github.com/jsoctocat/BDO-Launcher/releases/tag/1.1.8)
1. By default the following launch options are used to start the game on Linux, if you are planning to use a different version of Proton, you would have to change the launch option as the path to the proton file would be different
2. STEAM_COMPAT_CLIENT_INSTALL_PATH=\~/.local/share/Steam/ STEAM_COMPAT_DATA_PATH=\~/.local/share/Steam/steamapps/compatdata/ nohup ~/.local/share/Steam/steamapps/common/'Proton - Experimental'/proton run
2. If you need any additional launch options put them before nohup such as ../tdata/ DXVK_HUD=1 DRI_PRIME=1 MESA_VK_DEVICE_SELECT=1 nohup
3. CPU core affinity tweak is not supported on Linux
- NOTE: "nohup" must be included or the game will close with the launcher at start up, the above paths are default steam install locations, and is using Proton - Experimental

### Steps
1. Download .NET 8.0 Runtime [HERE](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
2. Pick [Package manager instructions](https://learn.microsoft.com/en-us/dotnet/core/install/linux?WT.mc_id=dotnet-35129-website)
3. Pick [Scripted install](https://learn.microsoft.com/en-us/dotnet/core/install/linux-scripted-manual#scripted-install)
4. Follow the guide to install .NET 8.0 Runtime
5. Once it's done, verify you have a ".dotnet" folder in your home folder,  it's hidden by default
6. Follow the following images to create a shortcut to launch the Launcher from your desktop

<p align="center">
  Right click on your desktop
</p>
<p align="center">
  <img src="https://github.com/jsoctocat/BDO-Launcher/assets/42134925/db0342d4-24e3-48b6-9ff4-478516f25287">
</p>

<p align="center">
  <img src="https://github.com/jsoctocat/BDO-Launcher/assets/42134925/57eec1bb-4d66-4852-87bc-bb357c93f2ff">
</p>

<p align="center">
  <img src="https://github.com/jsoctocat/BDO-Launcher/assets/42134925/f57ee24f-250f-4ba5-a8b8-9a90909aaf13">
</p>

<p align="center">
  <img src="https://github.com/jsoctocat/BDO-Launcher/assets/42134925/01b404a8-94ec-44cc-97b8-3fdc4055d416">
</p>

<p align="center">
  Make sure the path is to the launcher's folder
</p>
<p align="center">
  <img src="https://github.com/jsoctocat/BDO-Launcher/assets/42134925/583b5efc-53af-4982-aa50-7fe1c312fff9">
</p>

### If you want to start Launcher.desktop directly from the launcher folder, copy the content in "Comment[en_US]=" field and replace the content in "Exec=" field
