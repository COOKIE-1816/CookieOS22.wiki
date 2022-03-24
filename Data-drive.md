DATA drive is partition on **USB or memory card** used to store data.

# Set up DATA drive
DATA drive can be set up in any **linux** distro's terminal.  
* First, you need to detect drive. I detect them running `df` or `fdisk -l`.
* When you have drive detected, make sure you have at least 200 MB partition on it. If not, create one. In my case, drive is `/dev/sdb1`
* To write files to partition, you need to mount it. I will mount to `/mnt/mydatadrive`
```shell
sudo mkdir /mnt/mydatadrive
sudo mount /dev/sdb1 /mnt/mydatadrive
```
* Now, format partition to FAT32 or NTFS. If you use FAT32, it will be readable by every operating system. If NTFS, only by Windows.
* Download [archived data root](https://github.com/COOKIE-1816/CookieOS22/wiki/Archived-Data-Root) compatible with your version and extract it into DATA drive.
* It is recommend to roll back changes in linux system you used to set up DATA drive.
```
sudo umount /mnt/datadrive
```