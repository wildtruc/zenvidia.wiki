# Zenvidia Wiki
[[/capture/swiss_knife.png]]
------------
##Known Issues

 - Bescause of many changes in the code, install.sh is probably useless at the moment. It has been replaced by a classic Makefile. So, no custom install yet.
 - There's a nvidia-drm issue with nevidia-installer. Nvidia-installer send ERROR messsage because it try to unload nvidia-drm no matter '--skip-module-unload' is passed or not.
 
  The script use its work-arround to solve that. It's maybe a prime/bumblebee issue. But nothing sure.
 - Because of the driver and libs custom install dirs nvidia-installer send WARNINGS when installing libs. Don't take care of it. Nvidia-installer like to complain anyway.
 - There a very anoying issue with libnvidia-wfb.so over Bumblebee and Prime. The script work arround and replace it by the system default libwfb.so. We still waiting for Nvidia© DEVs to fix this issue, but I don't thing they really care.
 
  The big matter with this issue is the window manager use it constantly, so there are troubles in desktop behaviour, particulary in game fullscreen mode activation or FPS. Well, it sucks... 

------------

##TODO

 - [x] Fix OpenCL conf in /etc/OpenCL (finally not needed)
 - [x] Fix Backup function.
 - [x] Fix GLX test for Prime use.
 - [ ] Write per distro plugin out of the code (pending).
 - [x] Write color scheme outside the code, better way to customized gui colors.
 - [x] Add a xterm window when building driver for better clarity.
 - [x] Fix libvdpau linking for Optimus (broken, there's no way to play a video with it).
 - [x] Check to not backup active repo twice.
 - [ ] Add tar gz archive option to backup.
 - [ ] Define all configuration files in install dir /etc.
 - [x] Auto purge Bumblebee & Prime from old xorg and conf.
 - [ ] Clean the code of old and now useless functions.
 - [ ] get user commments (hoping!)
 - [x] rewrite install.sh or write a Makefile.
 - [ ] Add others languages packs (but need translators!).
 
 - [ ] learn english (sic)
 - [ ] taking some time to drink a beer with friends some day...

##Dev Log
 - (2016-16-09)
   - fixed backup section system libs vars.
   - Add better colors to xterm and a space reservation in case of cairo-dock use as right/left dock. Modified color.conf/basic.conf as appropriate.
   - Add auto clean up for Bumblebee old configs.
   - Fixed none updated var in libs installer.
 - (2016-15-09)
   - Made some weird mistake on mod version check and fixed it.
   - Fixed libvdpau links, mplayer working perfectly over vdpau. Still need to know compatibility with all distros
   - Replaced script conf edit by basic conf edit in 'Edit script config' section.
 - (2016-14-09) - Changed Prime compile behaviour. Pull resquest on GIT repo wasn't very clear.
 - (2016-13-09) - Add Unbuntu/Mint, Mageia, OpenMandriva to plugins repo.

##Zenvidia in pictures
 Zenvidia main menu | Driver install menu
 ------------------ | -------------------
 [[/capture/zen_master.png]] | [[/capture/zen_install.png]] 
 **Driver Update Menu** | **Tools menu**
 [[/capture/zen_update.png]] | [[/capture/zen_tools.png]]
 **Test and support menu** | **Optimus menu**
 [[/capture/zen_support.png]] | [[/capture/zen_optimus.png]]
 **Glx test menu** | **Build / Rebuild menu**
 [[/capture/zen_glx.png]] | [[/capture/zen_builds.png]]

# Help wanted

## Languages
 - [x] English.
 - [x] French.
 - [ ] Deutsch.
 - [ ] Italian.
 - [ ] Espagnol.
 - [ ] Russian.
 - [ ] Chinese.
 - [ ] Japanese.
 - and many others.

## Distro conf plugins
 - [x] Fedora / Red Hat
 - [x] Debian
 - [x] Ubuntu (finally not the same as Debian)
 - [x] Mint (same as Ubuntu)
 - [x] Mageia (need better checks)
 - [x] OpenMandriva
 - [ ] Arch
 - [ ] Gentoo
 - and many others.


