### How autostart works

lmss uses the autostart feature described in the Desktop Application Autostart Specification on [freedesktop.org](https://specifications.freedesktop.org/autostart-spec/0.5/index.html)

### How to enable the autostart feature globally

place [lmss.dektop](https://github.com/WEYTEC/LMSS/blob/main/install/lmss.desktop) in your global XDG autostart dir `/etc/xdg/autostart`
and make sure your lmss binary is [installed correctly](https://github.com/WEYTEC/LMSS/wiki/Installing).

### How to enable the autostart feature per user

if you do not want to enable this feature globaly, you need to move the `lmss.desktop` file from the `/etc/xdg/autostart` directory and place it in the user autostart dir `~/.config/autostart/` for all user accounts you want this feature to be enabled on.


### How to disable autostart feature per user

just place a file called `lmss.desktop` containing `Hidden=true` in the users home `~/.config/autostart/`.