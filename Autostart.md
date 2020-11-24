### How autostart works

lmss uses the autostart feature described in the Desktop Application Autostart Specification on [freedesktop.org](https://specifications.freedesktop.org/autostart-spec/0.5/index.html)

### How to disable autostart feature per user

just place a file called `lmss.desktop` containing `Hidden=true` in `~/.config/autostart/`