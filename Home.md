# Zenvidia Wiki
[[/capture/swiss_knife.png]]
------------

##TODO

 - [x] Fix OpenCL conf in /etc/OpenCL (not needed)
 - [x] Fix Backup function.
 - [x] Fix GLX test for Prime use.
 - [x] Write per distro plugin, they are inside the code for the moment, not a very good way.
 - [x] Write color scheme outside the code, better way to customized gui colors.
 - [x] Add a xterm window when building driver for better clarity
 - [ ] Define all configuration files in install dir /etc
 - [ ] Auto purge Bumblebee old xorg and conf from /usr/local/etc 
 - [ ] Clean the code of old and now useless functions.
 - [ ] get user commments (hoping!)
 - [x] rewrite install.sh or write a Makefile.
 - [ ] Add others languages packs (but need translators!).
 - [ ] learn english (sic)
 - [ ] taking some time to drink a beer with friends some day...

##Known Issues

 - Bescause of many changes in the code, install.sh is probably useless at the moment. It has been replaced by a classic Makefile. So, no custom install yet.
 - There's a nvidia-drm issue with nevidia-installer. Nvidia-installer send ERROR messsage because it try to unload nvidia-drm.
 
  The script use its work-arround to solve that. It's maybe a prime/bumblebee issue. But nothing sure.
 - Because of the driver and libs custom install dirs nvidia-installer send WARNINGS when installing libs. Don't take care of it. Nvidia-installer like to complain anyway.
 - There a very anoying issue with libnvidia-wfb.so over Bumblebee and Prime. The script work arround and replace it by the system default libwfb.so. We still waiting for Nvidia© DEVs to fix this issue, but I don't thing they really care.
 
  The big matter with this issue is the window manager use it constantly, so there are troubles in desktop behaviour, particulary in game fullscreen mode activation or FPS. Well it sucks... 


##Zenvidia in pictures
 Zenvidia main menu | Driver install menu
 ------------------ | -------------------
 [[/capture/zen_master.png]] | [[/capture/zen_install.png]] 
 **Driver Update Menu | **Tools menu**
 [[/capture/zen_update.png]] | [[/capture/zen_tools.png]]
 **Test and support menu** | **Optimus menu**
 [[/capture/zen_support.png]] | [[/capture/zen_optimus.png]]
 **Glx test menu** | **Build / Rebuild menu**
 [[/capture/zen_glx.png]] | [[/capture/zen_builds.png]]

## Help wanted

# Languages
 - [x] English.
 - [x] French.
 - [ ] Deutsch.
 - [ ] Italian.
 - [ ] Espagnol.
 - [ ] Russian.
 - [ ] Chinese.
 - [ ] Japanese.
 - and many others.

# Distro conf plugins
 - [x] Fedora / Red Hat
 - [x] Debian
 - [ ] Ubuntu (probably same as Debian, but not sure)
 - [ ] Mint (probably same as Debian, but not sure)
 - [x] Mageia (need better checks)
 - [ ] OpenMandriva
 - [ ] Arch
 - [ ] Gentoo
 - and many others.


