---
tags: [linux,arch linux]
title: 惠普 zbook 安装 arch linux 双系统记录
slug: 惠普-zbook-安装-arch-linux-双系统记录
---

记录下自己在 HP zbook 安装 arch linux 双系统。

<!--more-->

注：我安装的时候是跟着 [arch linux 中文 wiki](https://wiki.archlinuxcn.org/wiki/%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97) ，大家安装的时候还是看那个去吧。此博客仅是记录，仅供参考。ai参与了博客的格式调整。

## 我做完的事情

1. 准备了一个系统盘

2. 关闭windows快速启动：进入windows系统，在“控制面板”-“电源选项”-“选择电源按钮的功能”中，点击“更改当前不可用的配置”，然后取消勾选“启用快速启动”

3. 关闭惠普安全启动：开机时狂按 `F10` 进入BIOS界面，在 security 选项卡下，找到 secure boot，取消它的勾选

4. 我的windows bitlocker已经是已关闭，不用动

5. ISO完整性校验：pwsh 进入放ISO的文件夹

    ```powershell
    Get-FileHash .\archlinux-2026.12.01-x86_64.iso -Algorithm SHA256
    ```

    输出结果与镜像站上 `sha256sum.txt` 里面的一致

## 开始

电脑关机，插上启动盘，开机，一直按 `F9`，直至进入引导菜单

点击 UEFI - USB Disk 2.0…… 这一个对应的选项

进入ventoy界面，选择进入archlinux的iso

选择 Boot in normal mode

选择 arch linux install medium 并 `Enter`

然后就一直等着，直到什么输出都停了，只有一个光标在闪烁

### 检查 UEFI 固件位数

```shell
cat /sys/firmware/efi/fw_platform_size
```

命令结果为 `64`（系统是以 UEFI 模式引导且使用 64 位 x64 UEFI）

### 联网

用iwctl连接到wifi

```shell
iwctl
```

进入 `[iwd]` 开头的交互式界面

```shell
device list
```

发现只有一个device，name是 `wlan0`

```shell
station wlan0 scan
station wlan0 get-networks
```

可以发现很多不同的network，找到我要的（为方便，我连的手机热点），记下名字

```shell
station wlan0 connect "nova 14 Pro"
```

然后输入密码，就完成了！

`Ctrl+D` 退出iwd

然后我尝试 `ping baidu.com` 确实能连上

### 分区

```shell
cfdisk /dev/nvme0n1
```

进入交互式界面，我用free space 分了1GB给 `/boot`，把剩下的400多GB都分到了 `/dev/nvme0n1p7`

格式化刚分的 `/boot`

```shell
mkfs.ext4 /dev/nvme0n1p6
```

格式化刚分的 `nvme0n1p7`

```shell
mkfs.ext4 /dev/nvme0n1p7
```

### 挂载分区

```shell
# 挂载根目录
mount /dev/nvme0n1p7 /mnt

# 创建 /boot 目录并挂载 1G 的分区
mkdir -p /mnt/boot
mount /dev/nvme0n1p6 /mnt/boot

# 创建 /efi 目录（用来挂载那 200MB）
mkdir -p /mnt/efi
mount /dev/nvme0n1p1 /mnt/efi
```

### 安装系统

```shell
curl -L 'https://archlinux.org/mirrorlist/?country=CN&protocol=https' -o /etc/pacman.d/mirrorlist
```

```shell
pacstrap -K /mnt base base-devel linux linux-firmware networkmanager nano sudo man-db man-pages
```

但是报错 `failed to install packages to new root`

```shell
nano /etc/pacman.d/mirrorlist
```

发现所有下载地址前面都有井号，说明都被注释了，没有一个生效

我把清华和中科大的源去掉井号，退出nano，重新运行 `pacstrap` 命令

就显示开始安装了！

为了防止之后配置网络的时候出现问题，强烈建议安装
```shell
pacstrap -K /mnt wpa_supplicant pcsclite libnl
```

安装完成后，生成fstab文件

```shell
genfstab -U /mnt >> /mnt/etc/fstab
```

chroot到新系统

```shell
arch-chroot -S /mnt
```

### 配置系统

在中国大陆需要将时区设置为北京时间，那么请运行 `ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime`

```shell
hwclock --systohc
```

用nano编辑 `/etc/locale.gen`，取消掉 `en_US.UTF-8 UTF-8` 前的注释（`#`）。

```shell
locale-gen
echo LANG=en_US.UTF-8 > /etc/locale.conf
```

设置主机名

```shell
echo "arch-pc" > /etc/hostname
```

启用网络

```shell
systemctl enable NetworkManager
```

设置root密码

```shell
passwd
```

创建日常账户，加进 wheel 组

```shell
useradd -m -G wheel -s /bin/bash <yourname>
password <yourname>
```

### 安装引导程序（GRUB）

安装必要的软件包

```shell
pacman -S grub efibootmgr os-prober ntfs-3g
```

- `os-prober` 用于在GRUB菜单自动检测Windows系统
- `ntfs-3g` 确保GRUB 能正确读取NTFS 分区

```shell
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=GRUB
```

用nano编辑 `/etc/default/grub`，在文件末尾添加一行：

```
GRUB_DISABLE_OS_PROBER=false
```

生成GRUB配置文件

```shell
grub-mkconfig -o /boot/grub/grub.cfg
```

安装CPU微码（增强稳定性，可选）

intel cpu：

```shell
pacman -S intel-ucode
```

```shell
exit # 退出 chroot 环境
umount -R /mnt
poweroff
```

拔掉启动盘

开机，应该就能看到arch linux 和 windows的选项

### 进入arch

切换到root 用户

```shell
su -
```

授权wheel组的sudo权限

```shell
EDITOR=nano visudo
```

找到 `%wheel ALL=(ALL:ALL) ALL` 这一行，删除行首的 `#` 和空格，取消注释，保存并退出

`exit` 退出root

然后再重启，就应该有创建的用户应该就有sudo权限了

```shell
sudo pacman -Syu git wget
```

发现连不上网

```shell
systemctl status NetworkManager
```

发现networkmanager是active正常工作的

ai推测是iwd和networkmanager争夺网卡控制权

停止iwd服务

```shell
sudo systemctl stop iwd
```

发现 `iwd.service not loaded`

还是以为是iwd的影响

```shell
# 1. 解除对 wpa_supplicant 的屏蔽
sudo systemctl unmask wpa_supplicant.service

# 2. 立即启动 wpa_supplicant 服务并设置开机自启
sudo systemctl enable --now wpa_supplicant.service
```

发现 `wpa_supplicant.service does not exist`

**联网问题的真正原因其实是：装系统时只装了 networkmanager，没有装它连 WiFi 要用的 wpa_supplicant。所以在 pacstrap 时最好把它带上！**

以下是我的补救措施：

进入windows系统 插入启动盘 把 [wpa_supplicant](https://archlinux.org/packages/core/x86_64/wpa_supplicant/)、[libnl](https://archlinux.org/packages/core/x86_64/libnl/)、[pcsclite](https://archlinux.org/packages/extra/x86_64/pcsclite/) 下载好

进入arch

```shell
lsblk
sudo mkdir -p /mnt/ventoy
sudo mount /dev/sda1 /mnt/ventoy

cd /mnt/ventoy/packages

sudo pacman -U *.pkg.tar

cd ~
sudo umount /mnt/ventoy
sudo systemctl restart NetworkManager
```

```shell
sudo pacman -Syu
sudo pacman -S git wget
```

### 安装显卡驱动

我用的是nvidia显卡

```shell
sudo pacman -S nvidia-open-dkms nvidia-utils lib32-nvidia-utils libva-nvidia-driver
```

（lib32-nvidia-utils 需要先启用 multilib 仓库：要在 /etc/pacman.conf 里取消 [multilib] 的注释，不然会提示找不到这个包。）

事已至此，arch linux 双系统算是安装好了！


