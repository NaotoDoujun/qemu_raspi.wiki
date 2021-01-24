# ディスクイメージ作成手順
Virtを使うのなら、qemu-3.1.0でも動作可能。よってQEMUのHostではdebパッケージをインストールしている。  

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
〜再起動 piユーザ作成
```
/etc/hosts, /etc/hostname
useradd -m -s /bin/bash pi && gpasswd -a pi sudo && echo "pi:raspberry" | chpasswd
echo '%sudo ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers
```
〜再起動 piユーザで.net coreの手動インストール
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

