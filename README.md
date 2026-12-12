# Runbook: Ubuntu Migration from SATA SSD to M.2 SSD

**Device:** HP EliteBook 840 G1\
**Operating System:** Ubuntu\
**Migration:** Crucial MX500 SATA SSD → Transcend M.2 SATA SSD\
**Boot Mode:** UEFI Native (Without CSM)

------------------------------------------------------------------------

## 1. Objective

এই Runbook-এর উদ্দেশ্য:

1.  পুরোনো Crucial SATA SSD থেকে Ubuntu-কে Transcend M.2 SSD-তে migrate
    করা।
2.  M.2 SSD-তে EFI ও GRUB boot configuration ঠিকভাবে সেট করা।
3.  M.2 SSD থেকে Ubuntu boot নিশ্চিত করা।
4.  পুরোনো Crucial SSD-এর Windows ও পুরোনো Ubuntu installation সরিয়ে DATA
    drive হিসেবে ব্যবহার করা।

## 2. Hardware and Disk Identification

Migration-এর সময় disk layout ছিল:

  ------------------------------------------------------------------------
  Device           Model                         Capacity Purpose
  ---------------- ---------------- --------------------- ----------------
  `/dev/sda`       Crucial MX500                232.9 GiB Old SSD → DATA
                                                          drive

  `/dev/sdb`       Transcend                    111.8 GiB New Ubuntu boot
                   TS120GMTS420S                          drive
  ------------------------------------------------------------------------

**সতর্কতা:** Linux-এ `/dev/sda`, `/dev/sdb` নাম পরিবর্তিত হতে পারে। কোনো
destructive command চালানোর আগে অবশ্যই model, size এবং partition যাচাই
করতে হবে।

যাচাই করার command:

``` bash
lsblk -o NAME,MODEL,SIZE,FSTYPE,MOUNTPOINTS
```

## 3. Target M.2 SSD Partition Layout

Transcend M.2 SSD-তে GPT partition table তৈরি করে দুটি partition ব্যবহার
করা হয়েছে।

  Partition            Size Filesystem   Mount Point   Purpose
  ------------- ----------- ------------ ------------- ------------------------
  `/dev/sdb1`       512 MiB FAT32        `/boot/efi`   EFI System Partition
  `/dev/sdb2`     111.3 GiB EXT4         `/`           Ubuntu root filesystem

গুরুত্বপূর্ণ UUID:

``` text
Root UUID:
e24ae22a-04be-4ae8-95ed-d05d58a5aafa

EFI UUID:
E24F-12F0
```

## 4. BIOS Configuration

HP EliteBook BIOS-এ boot configuration পরিবর্তন:

1.  BIOS Setup-এ প্রবেশ করতে `F10` ব্যবহার করতে হবে।
2.  Boot Mode নির্বাচন করতে হবে:
    -   UEFI Native
    -   Without CSM
3.  Boot Options-এ Transcend M.2 SSD-এর Ubuntu boot entry নির্বাচন করতে
    হবে।
4.  M.2 SSD-কে boot priority-তে উপরে রাখতে হবে।
5.  Configuration save করে restart করতে হবে।

**গুরুত্বপূর্ণ Troubleshooting Note:**

এই migration-এর সময় M.2 SSD-তে Ubuntu ও GRUB সঠিকভাবে ইনস্টল করা থাকলেও
BIOS Boot Options-এ M.2 SSD নির্বাচন করা ছিল না। BIOS-এ সঠিক M.2 boot
entry নির্বাচন করার পর Ubuntu সফলভাবে boot করেছে।

অর্থাৎ, GRUB ঠিক থাকলেও BIOS ভুল boot device নির্বাচন করলে নতুন SSD থেকে
boot হবে না।

## 5. Ubuntu Migration

### Step 1: Old Ubuntu partition mount

পুরোনো Ubuntu partition ছিল `/dev/sda5`।

নতুন root partition `/dev/sdb2` এবং EFI partition `/dev/sdb1` তৈরি করার
পর target system mount করা হয়।

``` bash
sudo mkdir -p /mnt/target
sudo mount /dev/sdb2 /mnt/target

sudo mkdir -p /mnt/target/boot/efi
sudo mount /dev/sdb1 /mnt/target/boot/efi
```

পুরোনো Ubuntu partition mount:

``` bash
sudo mkdir -p /mnt/old-root
sudo mount /dev/sda5 /mnt/old-root
```

### Step 2: Copy Ubuntu filesystem

`rsync` ব্যবহার করে পুরোনো Ubuntu filesystem নতুন M.2 root partition-এ copy
করা হয়।

``` bash
sudo rsync -aHAXx --numeric-ids \
/mnt/old-root/ /mnt/target/
```

এই migration-এ প্রায় 50.9 GB data copy হয়েছিল।

**Command options:**

-   `-a`: Archive mode; permissions, ownership ও timestamps preserve
    করে।
-   `-H`: Hard links preserve করে।
-   `-A`: ACL preserve করে।
-   `-X`: Extended attributes preserve করে।
-   `-x`: অন্য filesystem-এ প্রবেশ করে না।
-   `--numeric-ids`: Numeric UID/GID preserve করে।

### Step 3: Update target fstab

Target Ubuntu-এর `/etc/fstab` edit করা হয়:

``` bash
sudo nano /mnt/target/etc/fstab
```

Configuration:

``` fstab
UUID=e24ae22a-04be-4ae8-95ed-d05d58a5aafa / ext4 defaults 0 1
UUID=E24F-12F0 /boot/efi vfat defaults 0 1
/swap.img none swap sw 0 0
```

UUID যাচাই:

``` bash
sudo blkid
```

### Step 4: Install GRUB on M.2 EFI

Target system-এর জন্য প্রয়োজনীয় filesystem ও system directories bind mount
করে chroot environment তৈরি করতে হয়।

``` bash
sudo mount --bind /dev /mnt/target/dev
sudo mount --bind /dev/pts /mnt/target/dev/pts
sudo mount --bind /proc /mnt/target/proc
sudo mount --bind /sys /mnt/target/sys
sudo mount --bind /run /mnt/target/run
```

Chroot:

``` bash
sudo chroot /mnt/target
```

GRUB installation:

``` bash
grub-install --target=x86_64-efi \
--efi-directory=/boot/efi \
--bootloader-id=ubuntu
```

GRUB configuration regenerate:

``` bash
update-grub
```

### Step 5: Fix M.2 EFI GRUB configuration

M.2 EFI-এর Ubuntu GRUB configuration file:

``` bash
/boot/efi/EFI/ubuntu/grub.cfg
```

Backup:

``` bash
cp /boot/efi/EFI/ubuntu/grub.cfg \
/boot/efi/EFI/ubuntu/grub.cfg.backup
```

Configuration:

``` bash
nano /boot/efi/EFI/ubuntu/grub.cfg
```

প্রয়োজনীয় content:

``` bash
search --no-floppy --fs-uuid --set=root e24ae22a-04be-4ae8-95ed-d05d58a5aafa
set prefix=($root)/boot/grub
configfile $prefix/grub.cfg
```

এখানে UUID অবশ্যই M.2 root partition-এর UUID হতে হবে।

## 6. Verify Migration Before Reboot

Reboot করার আগে যাচাই করতে হবে:

``` bash
lsblk -f
```

``` bash
cat /mnt/target/etc/fstab
```

``` bash
ls /mnt/target/boot/
```

``` bash
ls /mnt/target/boot/efi/EFI/ubuntu/
```

EFI partition ও GRUB configuration সঠিকভাবে M.2-তে রয়েছে কি না নিশ্চিত
করতে হবে।

## 7. Successful Boot Verification

BIOS-এ Transcend M.2 SSD নির্বাচন করে Ubuntu boot করার পর নিচের command
দিয়ে যাচাই করতে হবে।

### Verify root filesystem

``` bash
findmnt /
```

Expected:

``` text
TARGET SOURCE
/      /dev/sdb2
```

### Verify EFI filesystem

``` bash
findmnt /boot/efi
```

Expected:

``` text
TARGET    SOURCE
/boot/efi /dev/sdb1
```

### Verify running kernel

``` bash
uname -r
```

Migration-এর সময় installed Ubuntu-এর default kernel ছিল:

``` text
7.0.0-48-generic
```

### Verify kernel boot arguments

``` bash
cat /proc/cmdline
```

Expected root UUID:

``` text
root=UUID=e24ae22a-04be-4ae8-95ed-d05d58a5aafa
```

এই verification-গুলো নিশ্চিত করে যে Ubuntu নতুন M.2 SSD থেকে চলছে।

------------------------------------------------------------------------

## 8. Troubleshooting: Dracut Error

Migration troubleshooting-এর সময় নিচের error দেখা গিয়েছিল:

``` text
dracut[F]: image generation failed for kernel '7.0.0-43-generic'
```

এছাড়া কিছু kernel module file missing ছিল:

``` text
No such file or directory
```

### Investigation

Kernel ও boot file যাচাই:

``` bash
uname -r
ls -lh /boot/vmlinuz*
ls -lh /boot/initrd.img*
ls -lah /lib/modules/
```

Package status:

``` bash
dpkg -l | grep -E 'linux-image|linux-modules' | grep '7.0.0-43'
```

EFI space:

``` bash
df -h /boot/efi
```

### Findings

-   `7.0.0-43-generic` kernel package-এর status ছিল `rc`।
-   এর module metadata directory-তে ছিল, কিন্তু প্রয়োজনীয় module files
    অনুপস্থিত ছিল।
-   Installed Ubuntu-এর `/boot`-এ `7.0.0-44` এবং `7.0.0-48` kernel ছিল।
-   GRUB-এর default entry ছিল `7.0.0-48-generic`।
-   EFI partition-এ পর্যাপ্ত free space ছিল।

### Root Cause Investigation

Live USB environment এবং installed Ubuntu environment এক নয়।

Live USB থেকে boot করলে:

``` bash
cat /proc/cmdline
```

এমন output দেখা যেতে পারে:

``` text
BOOT_IMAGE=/casper/vmlinuz --- quiet splash
```

এটি Live USB-এর kernel নির্দেশ করে। তাই `uname -r`-এর output installed
Ubuntu-এর kernel version নাও হতে পারে।

**এই troubleshooting-এর চূড়ান্ত সমাধান:** BIOS Boot Options-এ M.2 SSD
নির্বাচন করার পর installed Ubuntu সফলভাবে boot করেছে।

অপ্রয়োজনীয় kernel purge বা boot configuration পরিবর্তন না করে আগে সঠিক
boot device নির্বাচন করাই ছিল গুরুত্বপূর্ণ পদক্ষেপ।

------------------------------------------------------------------------

## 9. Old Crucial SSD → DATA Drive

**Status: প্রস্তুত করার ধাপ বাকি থাকলে তবেই এই section অনুসরণ করতে হবে।**

পুরোনো Crucial SSD-এর partition layout ছিল:

  Partition     Previous Purpose
  ------------- --------------------
  `/dev/sda1`   Windows EFI
  `/dev/sda2`   Microsoft Reserved
  `/dev/sda3`   Windows
  `/dev/sda4`   Windows Recovery
  `/dev/sda5`   Old Ubuntu

পুরোনো SSD পরিষ্কার করার আগে সব partition unmount করতে হবে:

``` bash
sudo umount /dev/sda1 2>/dev/null
sudo umount /dev/sda3 2>/dev/null
sudo umount /dev/sda4 2>/dev/null
sudo umount /dev/sda5 2>/dev/null
```

### Step 1: Confirm disk identity

``` bash
lsblk -o NAME,MODEL,SIZE,FSTYPE,MOUNTPOINTS
```

নিশ্চিত করতে হবে:

-   `/dev/sda` = Crucial MX500
-   `/dev/sdb` = Transcend M.2

**সতর্কতা:** `/dev/sdb` কখনো format বা partition delete করা যাবে না।

### Step 2: Create new GPT partition table

শুধুমাত্র Crucial SSD নিশ্চিত হওয়ার পর:

``` bash
sudo parted --script /dev/sda \
mklabel gpt \
mkpart primary ext4 1MiB 100%
```

Partition table reload:

``` bash
sudo partprobe /dev/sda
```

Verify:

``` bash
lsblk -o NAME,MODEL,SIZE,FSTYPE,MOUNTPOINTS /dev/sda
```

Expected:

``` text
sda
└─sda1
```

### Step 3: Format as EXT4

``` bash
sudo mkfs.ext4 -L DATA /dev/sda1
```

Verify:

``` bash
lsblk -f /dev/sda
sudo blkid /dev/sda1
```

### Step 4: Mount DATA partition

``` bash
sudo mkdir -p /data
sudo mount LABEL=DATA /data
```

Verify:

``` bash
df -hT /data
```

### Step 5: Configure automatic mount

Backup fstab:

``` bash
sudo cp /etc/fstab /etc/fstab.backup-before-data
```

UUID সংগ্রহ:

``` bash
sudo blkid /dev/sda1
```

`/etc/fstab` edit:

``` bash
sudo nano /etc/fstab
```

UUID অনুযায়ী নিচের entry যোগ করতে হবে:

``` fstab
UUID=<actual-UUID> /data ext4 defaults,nofail 0 2
```

### Step 6: Test automatic mounting

``` bash
sudo umount /data
sudo mount -a
```

Verify:

``` bash
findmnt /data
df -hT /data
```

User ownership প্রয়োজন হলে:

``` bash
sudo chown "$USER:$USER" /data
```

------------------------------------------------------------------------

## 10. Final Validation Checklist

### Ubuntu Migration

-   [x] UEFI Native mode enabled.
-   [x] M.2 SSD partitioned with GPT.
-   [x] Ubuntu filesystem copied to M.2.
-   [x] Target `/etc/fstab` updated.
-   [x] GRUB installed on M.2 EFI.
-   [x] M.2 GRUB configuration corrected.
-   [x] BIOS boot option corrected to select M.2.
-   [x] Ubuntu successfully booted from M.2.

### DATA Drive Preparation

-   [ ] Crucial SSD identity verified.
-   [ ] Old partitions removed.
-   [ ] New GPT partition table created.
-   [ ] New EXT4 DATA partition formatted.
-   [ ] DATA partition mounted at `/data`.
-   [ ] `/etc/fstab` configured.
-   [ ] Automatic mounting tested.
-   [ ] DATA partition ownership configured.

## 11. Important Lessons Learned

1.  Disk migration-এর সময় `/dev/sda` বা `/dev/sdb` নামের ওপর একা নির্ভর
    করা যাবে না। Model ও UUID যাচাই করতে হবে।
2.  GRUB install সফল হলেই BIOS সঠিক disk থেকে boot করবে---এমন নিশ্চয়তা
    নেই।
3.  UEFI boot-এর জন্য EFI partition সঠিক SSD-তে থাকা জরুরি।
4.  `fstab`-এ UUID ব্যবহার করা `/dev/sdX` ব্যবহার করার চেয়ে নিরাপদ।
5.  Live USB-এর kernel এবং installed Ubuntu-এর kernel আলাদা হতে পারে।
6.  Kernel-related troubleshooting-এর সময় `uname -r`, `/proc/cmdline`,
    `findmnt` এবং `/boot` যাচাই করা জরুরি।
7.  Destructive disk operation-এর আগে target disk-এর model, capacity ও
    mount status যাচাই করতে হবে।

------------------------------------------------------------------------

## Final Result

Ubuntu সফলভাবে Transcend M.2 SSD থেকে boot করছে। Crucial MX500 SATA
SSD-কে পুরোনো Windows ও Ubuntu installation থেকে মুক্ত করে DATA drive
হিসেবে ব্যবহার করার পরিকল্পনা রয়েছে।

-   **Primary Boot Drive:** Transcend M.2 SSD
-   **Secondary Storage:** Crucial MX500 SATA SSD
-   **Boot Mode:** UEFI Native
