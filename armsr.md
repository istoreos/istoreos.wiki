
### 使用qemu启动armsr固件
将固件解压`gunzip -c istoreos-24.10.0-rc4-2025012013-armsr-squashfs-combined.img.gz.img.gz > istoreos-armsr-armv8.img`，然后执行以下命令启动：
```
qemu-system-aarch64  \
	-cpu cortex-a53 -machine virt \
	-bios u-boot.bin \
	-smp 4 -m 1024 \
	-serial mon:stdio \
	-device VGA \
	-monitor vc \
	-device qemu-xhci \
	-device usb-mouse -device usb-kbd \
	-device virtio-rng-pci \
	-drive file=istoreos-armsr-armv8.img,format=raw,index=0,media=disk \
	-netdev user,id=testwan -net nic,netdev=testwan \
	-netdev user,id=testlan,net=192.168.100.0/24,hostfwd=tcp:127.0.0.1:20080-192.168.100.1:80 -net nic,netdev=testlan

```
启动后，浏览器打开 http://127.0.0.1:20080/ 即可访问 iStoreOS 后台，注意只转发了 20080->80
