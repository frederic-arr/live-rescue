# Live Rescue

*Rescue image with a built-in SSH server, ZFS and debug utilities.*


## How to build

```
sudo lb config
sudo lb build
sudo qemu-system-x86_64 -enable-kvm -cpu host -m 2G -cdrom live-image-amd64.hybrid.iso -net nic -net user,hostfwd=tcp::2222-:22
```
