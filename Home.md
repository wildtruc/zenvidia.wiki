# Zenvidia Wiki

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
 - [ ] rewrite install.sh or write a Makefile.
 - [ ] Add others languages packs (but need translators!).
 - [ ] learn english (sic)
 - [ ] taking some time to drink a beer with friends some day...

##Known Issues

 - Don't use install.sh for now, it need an deep update before.
 - Can't use nvidia-installer to install the driver and nvidia-installer send ERROR messsage. This is nvidia-drm fault. The script use its work-arround to solve that issue (prime/bumblebee issue only ?).
 - Because of the driver and libs custom install dirs nvidia-installer send WARNINGS when installing libs. Don't take care of it. Nvidia-isntaller like to complain anyway.
 - There a very anoying issue with libnvidia-wfb.so over Bumblebee and Prime. The script work arround and replace it by the system default libwfb.so, waiting for Nvidia© DEVs to fix this issue, but I don't thing they really care.
  The big matter with this issue is the window manager use it constantly, so there are troubles in desktop behaviour, particulary in game fullscreen mode activation or FPS. Well it sucks... 


##Zenvidia by pyctures
 Zenvidia main menu | Driver install menu
 ------------------ | -------------------
 ![zenvidia main](/capture/zen_master.png) | ![zenvidia install](/capture/zen_install.png) 
 Driver Update Menu | Tools menu
 ![zenvidia update](/capture/zen_update.png) | ![zenvidia tools](/capture/zen_tools.png)
 Test and support menu | Optimus menu
 ![zenvidia support](/capture/zen_support.png) | ![zenvidia support](/capture/zen_optimus.png)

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


