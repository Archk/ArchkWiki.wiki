1.# ls /usr/share/kbd/keymaps/**/*.map.gz    # 查看可用键盘布局
  # loadkeys <键盘布局>
2.# ls /usr/share/kbd/consolefonts/    # 查看可用终端字体
  # setfornt <终端字体>
3.# nano /etc/locale.gen    # 反注释需要的 locale
  # locale-gen
  # export LANG=<语言>
4.# wifi-menu
  # ping baidu.com
5.# timedatectl set-ntp true  #同步时间
6.# nano /etc/pacman.d/mirrorlist
7.# pacman -Syy

8.sda        120G
├─sda1    vfat    512M    /boot/EFI
├─sda2    ext4    36G    /
├─sda3    ext4    79.5G    home
└─sda4    swap    4G    [SWAP]

# mkfs.fat -F32 /dev/sda1    # 创建 FAT32 分区
# mkfs.ext4 /dev/sda2    # 创建 ext4 分区
# mkfs.ext4 /dev/sda3    # 创建 ext4 分区
# mkswap /dev/sda4    # 创建交换分区
# swapon /dev/sda4    # 激活交换分区


# mount /dev/sda2 /mnt    # 挂载根目录
# mkdir /mnt/home    # 创建 /home 挂载点
# mount /dev/sda3 /mnt/home    # 挂载 /home
# mkdir -p /mnt/boot/EFI    # 创建 UEFI 挂载点
# mount /dev/sda1 /mnt/boot/EFI    # 挂载 UEFI 分区


9.# pacstrap <根目录挂载点> base
10.# genfstab -U <根目录挂载点> >> <根目录挂载点>/etc/fstab
11.# cat <根目录挂载点>/etc/fstab
12.# arch-chroot <根目录挂载点>
13.# nano /etc/locale.gen    # 反注释需要的 locale
   # locale-gen    # 生成 locale
   # echo LANG=<locale>  > /etc/locale.conf # 设置默认 locale

14.# ln -s /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
15.# hwclock --systohc
16.# echo <主机名> > /etc/hostname
   # nano /etc/hosts    # 将主机名填入
   
   # cat /etc/hostname
   <主机名>
   # cat /etc/hosts
   127.0.0.1    localhost.localdomain    localhost
   ::1        localhost.localdomain    localhost
   127.0.1.1    <主机名>.localdomain    <主机名>

17.# pacman -S iw wpa_supplicant dialog
   # wifi-menu    # 连接
18.# passwd
19.# pacman -S dosfstools grub efibootmgr
   # grub-install --target=x86_64-efi --efi-directory=<EFI 分区挂载点> --bootloader-id=grub
   # grub-mkconfig -o /boot/grub/grub.cfg
20.# exit    # 退回安装环境
   # umount -R < / 挂载点>    # 卸载新分区
   # reboot    # 重启
   # # 记得移除安装介质
21.# useradd -m -g users -s /usr/bin/bash <用户名>
   # # 该命令创建一个名为 <用户名> 的用户，指定登陆 shell 为 bash，所属主用户组 users，用户文件夹位于 /home/<用户名>。
   # passwd <用户名>   # 设置密码

22.# lspci | grep VGA    # 确定显卡型号
 # pacman -S <驱动包>
 #
 # # 官方仓库提供的驱动包：
 # # +----------------------+--------------------+--------------+
 # # |                      |        开源        |     私有     |
 # # +----------------------+--------------------+--------------+
 # # |         通用         |   xf86-video-vesa  |              |
 # # +----------------------+--------------------+--------------+
 # # |         Intel        |  xf86-video-intel  |              |
 # # +--------+-------------+--------------------+--------------+
23.# pacman -S adobe-source-han-sans-cn-fonts    # 可选，思源黑体
24.# pacman -S <桌面环境>
   * Window manager [awesome](https://wiki.archlinux.org/index.php/Awesome) 
                    [I3](https://wiki.archlinux.org/index.php/I3)
   * ---
--- [显示管理器](https://wiki.archlinux.org/index.php/Display_manager_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87))
--- ---------------------------
26.#git tmux vim emacs cscopectags htop nmap tcpdump socat tree wget
