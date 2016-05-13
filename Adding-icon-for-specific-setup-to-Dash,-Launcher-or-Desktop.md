## Dash using command line

Execute this in terminal (you will be prompted for administrator password):

```
sudo nano /usr/share/applications/project.desktop
```

Copy and paste the following text (use context menu - right click - to do that):

```
[Desktop Entry]
Version=1.0
Name=Coastal Game
Comment=Start GRASS GIS with the Coastal Game for large model
Exec=/home/.../grass/bin.x86_64-pc-linux-gnu/grass71 /home/.../grassdata/nc_spm/landsat/ --exec g.gui -f workspace=/home/.../project.gxw
Icon=/home/.../grass/dist.x86_64-pc-linux-gnu/share/icons/hicolor/scalable/apps/grass71.svg
Terminal=true
Type=Application
Categories=GIS;Application;
```
Now this is another application in Dash.

## Launcher

Follow the steps for adding application to the Dash. Once it is in the Dash, use drag and drop to put it to Launcher.

## Desktop

To add the icon to the Desktop, copy the `.desktop` file to the `~/Desktop` directory. You can also create the file right at the Desktop using right click and `New document > Empty document`. To be able to use the file as a icon, right click on the file, select `Properties`, go to `Permissions` tab and check `Allow executing file as program`.