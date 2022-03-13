This article will guide you through CookieOS installation to USB using Linux.  

You will need an [iso image](https://github.com/COOKIE-1816/CookieOS22/wiki/ISO-image), [archived data root](), partition program, program used to apply image and a USB drive. You can also install CookieOS on [memory card](), but then, boot process gets complicated.

# What do you need to know to
It is always good to note, you can not create more than **4 partitions** per one device. Also good to know is basic linux bash knowledge.

# Partition target device
First, you need to **partition target** device. Be sure to use **GPT** partition table.

You need to create **1.2 GB** system partition with **no filesystem**. If you are not able to create partition without building filesystem, do not worry. In case of system partition it does not actually matter because filesystem will be re-built while applying iso image.  

Now let's create **data partition**. It must be **at least 200MB** but i recommend entire remaining free space if you want to [install packages]() etc. You can use **any filesystem supported by Windows**. If you want to access files using linux, use **FAT32**, else you can use **NTFS**.  

I used this partition layout:

![](https://github.com/COOKIE-1816/CookieOS22/blob/main/Screenshot_20220310_161553.png)

# Install CookieOS
Simply **apply image** to **system** partition. In my case that's `/dev/sdb1`. If you are not able to apply image, apply it manually. Formatting partition to **UDF**, mounting image and copying every file and directory to **system** partition also works.

## Make data partition work
First, you need to **mount** data partition
```shell
sudo mkdir /mnt/data
sudo mount /dev/sdb2 /mnt/data
```

To make partition work, you need to extract data partition contents archive you have to download using link on top of this article. Create a new directory and extract these files to it. Then copy files there, to **data partition**
```bash
cp /home/cookie/myDirectory/*/*/* /mnt/data
```

This also includes setting up **filesystem information**. You need to store name of **filesystem format** you **used on data** partition in the `/mnt/data/cosdata/.fs` file.

```bash
echo fat32 > /mnt/data/cosdata/.fs
```

## Changing interface language
You can **change** interface **language** modyfing `/mnt/data/cosdata/baseconf/language.coslc`file. First, let's open up that file so we can edit.
```bash
nano /mnt/data/cosdata/baseconf/language.coslc
```
Language can be changed by **uncommenting wanted language**. But always remember, you can use only one language. I recommend to not modify because there is English US by default and that is best choice.

## Configuring packer
It is always a good way to [configure]() your [packer]() because packer allows you to [install]() and [manage]() [packages]() (software, drivers etc.).  

First, let's **set up** packer **root**.
```bash
echo '%systemdrive%\' > /mnt/data/cosdata/baseconf/root.txt
```

# Rolling back temporary changes
Remember we created mount point on `mnt/data`? Extracted data root? You may want to remove these changes.  
If yes, create a bash script
```bash
nano ./myScript.sh
```
```bash
umount /mnt/data
```

# Reboot
Reboot your computer and boot from USB. Last setup processes will be executed. Your computer will automatically restart few times.
```shell
reboot now
```