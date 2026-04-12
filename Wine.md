# Wine (Linux)

> [!WARNING]
> Wine is **not** a supported platform for CKPE. That being said, you may have success finding workarounds in the community and from those listed below.

CreationKit runs well under Wine with little to no changes when running from Steam (and even MO2, running from Steam). It does require a handful of fixes that the Steam runtime will do when you run it under Proton, though so just keep that in mind.

## Starting Up
CreationKit will not call CKPE's `winhttp.dll` on startup under Wine/Proton by default because Wine injects its own `winhttp.dll`. When setting up CreationKit in Steam, we need to follow these steps:

1. Install Creation Kit
2. In **Library** right click on Creation Kit and select **Properties**
3. Under **General** set **Launch Options** to the following, at a minimum:
```bash
WINEDLLOVERRIDES="winhttp=n,b" %command%
```
4. Close that window and launch, it should hook into CKPE successfully

## Theming
One of the biggest bonuses of using CKPE for most is the ability to have themes. Unfortunately, the windowing system in Wine is much more complicated and the hooks used to theme Creation Kit do not work under wine across all the windows. You're not totally out of luck though.

Instead of relying on CKPE to theme Creation Kit, we need to actually theme the entirety of Windows which `winetricks` makes very easy.

> [!IMPORTANT]
> The downside to this, is every window that uses a default Windows appearance, will be themed this way. However this *only* affects the Creation Kit prefix, so it is unlikely you'll notice this being a problem.
> 
> The other downside is the top of the Creation Kit (the toolbar) will be in the Windows Classic theme

### CLI
If you're confident in the CLI, you can perform the following on your CreationKit prefix, for example with Starfield:

```bash
WINEPREFIX=~/.local/share/Steam/steamapps/compatdata/2722710/pfx winetricks theme=dark
```

### Protontricks

This requires [Protontricks](https://github.com/matoking/protontricks) which is a fantastic tool for any Linux gamer if you're not already using it. We'll use this to find the Creation Kit prefix, and run the `winetricks` GUI.

1. Run **Protontricks**
2. Select the Creation Kit prefix and click **OK**
    1. You may see an error about 64 bit, ignore it
3. In **Winetricks** choose **Select the default wineprefix** and click **OK**
4. Click **Change settings** and click **OK**
5. Find `theme=dark`, click it and click **OK**
6. Once that is done, close **Winetricks**

