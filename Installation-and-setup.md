This article will guide you through CookieOS installation to USB using Linux.  

You will need an [iso image](), [archived data root](), partition program, program used to apply image and a USB drive. You can also install CookieOS on [memory card](), but then, boot process gets complicated.

# What do you need to know to
It is always good to note, you can not create more than **4 partitions** per one device. Also good to know is basic linux bash knowledge.

# Partition target device
First, you need to **partition target** device. Be sure to use **GPT** partition table.

You need to create **1.2 GB** system partition with **no filesystem**. If you are not able to create partition without building filesystem, do not worry. In case of system partition it does not actually matter because filesystem will be re-built while applying iso image.  

Now let's create **data partition**. It must be **at least 200MB** but i recommend entire remaining free space if you want to [install packages]() etc. You can use **any filesystem supported by Windows**. If you want to access files using linux, use **FAT32**, else you can use **NTFS**.  

I used this partition layout:

![](https://github.com/COOKIE-1816/CookieOS22/blob/main/Screenshot_20220310_161553.png)

# Install CookieOS
Simply **apply image** to **system** partition. In my case that's `/dev/sdb1`. If you are not able to apply image, apply it manually. Formatting partition to **UDF**, mounting image and copying every file and directory to **system** partition also works