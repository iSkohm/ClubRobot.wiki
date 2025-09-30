## Pour regler l'erreur classique WebUSB sur Ubuntu

snap refresh chromium --channel=candidate/raw-usb 

snap connect chromium:raw-usb

sudo nano /etc/udev/rules.d/50-microbit.rules

SUBSYSTEM=="usb", ATTR{idVendor}=="0d28", MODE="0664", GROUP="plugdev"

sudo usermod -a -G plugdev $USER

sudo udevadm control --reload-rules