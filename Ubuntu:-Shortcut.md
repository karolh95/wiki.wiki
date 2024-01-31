1. Create `program.desktop` configuration file
```desktop
[Desktop Entry]
Type=Application
Name=Application name
Comment=Application description
Exec=/home/user/program/start.sh
Icon=/home/user/program/icon.png
Terminal=false
```

2. Validate config file

```console
desktop-file-validate program.desktop
```

3. Install shortcut

```console
desktop-file-install program.desktop --dir=$HOME/.local/share/applications
```

4. Update desktop database

```console
sudo update-desktop-database
```