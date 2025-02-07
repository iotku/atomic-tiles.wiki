Welcome to the atomic-tiles wiki!

# Known Potential issues/workarounds

Hopefully these will be fixed either upstream, or I will need to manually configure these.

# libvirt
## No internet connectivity in VMs (libvirtd)

/etc/libvirt/network.conf
    
     firewall_backend  = "iptables"

# Sway
https://github.com/emersion/xdg-desktop-portal-wlr/wiki/%22It-doesn't-work%22-Troubleshooting-Checklist

## No file picker in flatpak apps (sway)
    systemctl --user import-environment WAYLAND_DISPLAY XDG_CURRENT_DESKTOP
    dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP=sway

## sway config

    exec "systemctl --user import-environment WAYLAND_DISPLAY XDG_CURRENT_DESKTOP"



## IME support in Discord (And probably other Electron based apps) for sway

    --enable-features=UseOzonePlatform --ozone-platform=wayland --enable-wayland-ime --wayland-text-input-version=3 

