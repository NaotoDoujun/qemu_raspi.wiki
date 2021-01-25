# ディスクイメージ作成手順
armv7l virtを使うのなら、qemu-3.1.0でも動作可能。よってQEMUのHostとなるコンテナ(debian:buster-slim)ではdebパッケージをインストールしている。  

[raspi.debian.net](https://raspi.debian.net)からダウンロードしたpi2B用ディスクイメージからブート領域をマウントし、カーネル・RAMディスクを抽出。  
```
$ curl -O https://raspi.debian.net/verified/20200831_raspi_2.img.xz
$ unxz 20200831_raspi_2.img.xz 
$ mkdir mnt/debian
$ sudo mount -v -o offset=1048576 -t vfat ./20200831_raspi_2.img /mnt/debian
$ cp /mnt/debian/vmlinuz-4.19.0-10-armmp /root
$ cp /mnt/debian/initrd.img-4.19.0-10-armmp /root
$ sudo umount /mnt/debian/
```

初回起動時 .net Coreの依存ライブラリインストール
```
apt update
apt install locales sudo curl libc6 libgcc1 libgssapi-krb5-2 libicu63 libssl1.1 libstdc++6 zlib1g libgdiplus wget git
```
piユーザ作成
```
/etc/hosts, /etc/hostname
useradd -m -s /bin/bash pi && gpasswd -a pi sudo && echo "pi:raspberry" | chpasswd
echo '%sudo ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers
```
piユーザで.net coreの手動インストール
```
wget https://download.visualstudio.microsoft.com/download/pr/2178c8a1-ad48-4e51-9ddd-4e3ab64d1f0e/68746abefadf62be43ca525653c915a1/dotnet-sdk-3.1.405-linux-arm.tar.gz
mkdir -p $HOME/dotnet && tar zxf dotnet-sdk-3.1.405-linux-arm.tar.gz -C $HOME/dotnet
nano ~/.bashrc
```
.bashrcに追記
```
export DOTNET_ROOT=$HOME/dotnet
export PATH=$PATH:$HOME/dotnet
```
〜再起動 .net Coreの動作確認
```
dotnet new console
dotnet run
```

# Dockerfile_Testとrun.sh
pi1〜pi3のマシンエミュレート等はDockerfile_Testとrun.shを参照のこと。  
pi2、pi3で使用するkernel.img、DTBファイルはraspbianディスクイメージのboot領域から抽出。  
QEMUは各バージョンを試すため、ソースコードからのbuildとしている。ninja-buildはQEMU-5.2.0から必要。  
QEMUのHostとなるコンテナはubuntu:20.04を使用。  
ubuntu:20.04ではglibcのstimeがないためQEMU-4.1.0はbuildエラーになる。QEMU-4.1.1でfix。  

## pi1 [armv6l versatilepb]
Dockerfile_Test
```
# Download raspbian image, kernel and DTB just for pi1 [armv6l versatilepb]
RUN set -x \
  && curl -O $RASPBIAN_IMAGE_URL/$RASPBIAN_IMAGE.zip \
  && rm $RASPBIAN_IMAGE.zip \
  && curl https://raw.githubusercontent.com/dhruvvyas90/qemu-rpi-kernel/$RPI_QEMU_KERNEL_COMMIT/$RPI_QEMU_KERNEL > kernel-qemu-buster \
  && curl -O https://raw.githubusercontent.com/dhruvvyas90/qemu-rpi-kernel/$RPI_QEMU_KERNEL_COMMIT/versatile-pb.dtb
```
run.sh
```
qemu-system-arm -kernel /root/kernel-qemu-buster \
 -dtb /root/versatile-pb.dtb -machine versatilepb -cpu arm1176 -m 256 \
 -append "root=/dev/sda2 panic=1 rootfstype=ext4 rw" \
 -hda /root/raspbian-lite.qcow2 -no-reboot -nographic -net "user,hostfwd=tcp::2222-:22" -net "nic"
```

## pi2 [armv7l raspi2]  
QEMU-5.2.0でもネットワーク利用不可。  
Dockerfile_Test
```
# Copy raspbian native kernel and DTB for pi2 [armv7l raspi2], pi3 [aarch64 raspi3]
COPY native/kernel/kernel7.img native/kernel/kernel8.img native/dtb/bcm2709-rpi-2-b.dtb native/dtb/bcm2710-rpi-3-b-plus.dtb /root/
```
run.sh
```
qemu-system-arm -kernel /root/kernel7.img \
 -dtb /root/bcm2709-rpi-2-b.dtb -machine raspi2 -m 1024 \
 -append "rw earlyprintk loglevel=8 console=ttyAMA0 root=/dev/mmcblk0p2 rw rootwait panic=1 rootfstype=ext4" \
 -sd /root/2019-09-26-raspbian-buster-lite.img -no-reboot -nographic
```
## pi3 [aarch64 raspi3]
QEMU-5.1.0からはネットワーク利用可。だがQEMU-4.2.0以降は.Net Core3.1動作時にillegal instruction発生。  
run.sh
```
qemu-system-aarch64 -kernel /root/kernel8.img \
 -dtb /root/bcm2710-rpi-3-b-plus.dtb -machine raspi3 -m 1024 \
 -append "rw earlyprintk loglevel=8 console=ttyAMA0 root=/dev/mmcblk0p2 rootwait panic=1 rootfstype=ext4" \
 -sd /root/2019-09-26-raspbian-buster-lite.img -no-reboot -nographic \
 -device usb-net,netdev=net0 -netdev user,id=net0,hostfwd=tcp::2222-:22

```

# .Net Core3.1 動作確認
armv7l virt上のdebian raspi2にて確認。  
![dotnetCore 3.1 Screenshot](https://github.com/NaotoDoujun/qemu_raspi/blob/main/dotnet3.1.png?raw=true)