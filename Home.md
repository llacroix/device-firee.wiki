# Alcatel OneTouch Fire E or 6015x

The device has multiple versions. The official version of the Alcatel 6015x is running under FirefoxOS 1.3 and the german version of the phone is apparently running under Firefox 2.0.

# Partition sizes for OT-6015x Russian

| Size(bytes)| Name          | Location              | Description   |
|:----------:|:-------------:|:---------------------:|:--------------|
|     524288 | abootbk       | /dev/block/mmcblk0p28 |   |
|     524288 | aboot         | /dev/block/mmcblk0p5  |   |
|   15728640 | boot          | /dev/block/mmcblk0p7  | Boot partition used to boot FirefoxOS |
|   75497472 | cache         | /dev/block/mmcblk0p14 |   |
|  209715200 | custpack      | /dev/block/mmcblk0p31 | Custom package storing webapps and some settings |
|      32768 | DDR           | /dev/block/mmcblk0p4  |   |
|      10240 | fota          | /dev/block/mmcblk0p27 |   |
|       1024 | fsc           | /dev/block/mmcblk0p18 |   |
|    1572864 | fsg           | /dev/block/mmcblk0p17 |   |
|    1048576 | misc          | /dev/block/mmcblk0p16 |   |
|   67108864 | modem         | /dev/block/mmcblk0p1  | Firmware partition |
|    1572864 | modemst1      | /dev/block/mmcblk0p10 |   |
|    1572864 | modemst2      | /dev/block/mmcblk0p11 |   |
|    1048576 | pad           | /dev/block/mmcblk0p9  |   |
|   33554432 | persist       | /dev/block/mmcblk0p13 |   |
|   15728640 | recovery      | /dev/block/mmcblk0p15 | Recovery partition |
|     512000 | rpmbk         | /dev/block/mmcblk0p6  |   |
|     512000 | rpm           | /dev/block/mmcblk0p29 |   |
|     524288 | sbl1          | /dev/block/mmcblk0p2  |   |
|     131072 | sdi           | /dev/block/mmcblk0p3  |   |
|     262144 | secro         | /dev/block/mmcblk0p26 |   |
|   10485760 | splash        | /dev/block/mmcblk0p20 |   |
|       8192 | ssd           | /dev/block/mmcblk0p19 |   |
|    1572864 | studypara1    | /dev/block/mmcblk0p23 |   |
|    1572864 | studypara2    | /dev/block/mmcblk0p24 |   |
|    1572864 | studypara3    | /dev/block/mmcblk0p25 |   |
|  377487360 | system        | /dev/block/mmcblk0p12 |   |
|    1048576 | traceability  | /dev/block/mmcblk0p21 |   |
|    1048576 | tuningpara    | /dev/block/mmcblk0p22 |   |
|     512000 | tzbk          | /dev/block/mmcblk0p30 |   |
|     512000 | tz            | /dev/block/mmcblk0p8  |   |
| 1879030784 | usbmsc        | /dev/block/mmcblk0p33 |   |
| 1140850688 | userdata      | /dev/block/mmcblk0p32 | Partition where data of the user are stored.  |

## Mounting points

    rootfs / rootfs ro,relatime 0 0
    tmpfs /dev tmpfs rw,seclabel,nosuid,relatime,size=203012k,nr_inodes=50753,mode=755 0 0
    devpts /dev/pts devpts rw,seclabel,relatime,mode=600 0 0
    proc /proc proc rw,relatime 0 0
    sysfs /sys sysfs rw,seclabel,relatime 0 0
    selinuxfs /sys/fs/selinux selinuxfs rw,relatime 0 0
    debugfs /sys/kernel/debug debugfs rw,relatime 0 0
    none /acct cgroup rw,relatime,cpuacct 0 0
    tmpfs /mnt/secure tmpfs rw,seclabel,relatime,size=203012k,nr_inodes=50753,mode=700 0 0
    tmpfs /mnt/asec tmpfs rw,seclabel,relatime,size=203012k,nr_inodes=50753,mode=755,gid=1000 0 0
    tmpfs /mnt/obb tmpfs rw,seclabel,relatime,size=203012k,nr_inodes=50753,mode=755,gid=1000 0 0
    none /dev/cpuctl cgroup rw,relatime,cpu 0 0
    /dev/block/platform/msm_sdcc.1/by-name/system /system ext4 ro,seclabel,relatime,data=ordered 0 0
    /dev/block/platform/msm_sdcc.1/by-name/custpack /custpack ext4 ro,seclabel,relatime,data=ordered 0 0
    /dev/block/platform/msm_sdcc.1/by-name/userdata /data ext4 rw,seclabel,nosuid,nodev,relatime,noauto_da_alloc,data=ordered 0 0
    /dev/block/platform/msm_sdcc.1/by-name/cache /cache ext4 rw,seclabel,nosuid,nodev,relatime,data=ordered 0 0
    /dev/block/platform/msm_sdcc.1/by-name/persist /persist ext4 rw,seclabel,nosuid,nodev,relatime,data=ordered 0 0
    /dev/block/platform/msm_sdcc.1/by-name/modem /firmware vfat ro,relatime,uid=1000,gid=1000,fmask=0337,dmask=0227,codepage=cp437,iocharset=iso8859-1,shortname=lower,errors=remount-ro 0 0
    /dev/block/vold/259:1 /storage/sdcard0 vfat rw,dirsync,nosuid,nodev,noexec,relatime,uid=1000,gid=1015,fmask=0207,dmask=0207,allow_utime=0020,codepage=cp437,iocharset=iso8859-1,shortname=mixed,utf8,errors=remount-ro 0 0
    /dev/block/vold/179:65 /storage/sdcard1 vfat rw,dirsync,nosuid,nodev,noexec,relatime,uid=1000,gid=1023,fmask=0207,dmask=0207,allow_utime=0020,codepage=cp437,iocharset=iso8859-1,shortname=mixed,utf8,errors=remount-ro 0 0


## Partitions on German OT-6015X with Firefox OS 2.0

```
adb shell  parted /dev/block/mmcblk0 print
Model: MMC N5XZMB (sd/mmc)
Disk /dev/block/mmcblk0: 3909MB
Sector size (logical/physical): 512B/512B
Partition Table: gpt

Number  Start   End     Size    File system  Name          Flags
 1      8389kB  75.5MB  67.1MB  fat16        modem
 2      75.5MB  76.0MB  524kB                sbl1
 3      76.0MB  76.2MB  131kB                sdi
 4      83.9MB  83.9MB  32.8kB               DDR
 5      92.3MB  92.8MB  524kB                aboot
 6      92.8MB  93.3MB  512kB                rpm
 7      101MB   116MB   15.7MB               boot
 8      117MB   118MB   512kB                tz
 9      118MB   119MB   1049kB               pad
10      119MB   121MB   1573kB               modemst1
11      121MB   122MB   1573kB               modemst2
12      126MB   503MB   377MB                system
13      503MB   537MB   33.6MB  ext4         persist
14      537MB   612MB   75.5MB  ext4         cache
15      612MB   628MB   15.7MB               recovery
16      629MB   630MB   1049kB               misc
17      638MB   639MB   1573kB               fsg
18      646MB   646MB   1024B                fsc
19      646MB   646MB   8192B                ssd
20      646MB   656MB   10.5MB               splash
21      656MB   657MB   1049kB               traceability
22      657MB   659MB   1049kB               tuningpara
23      659MB   660MB   1573kB               studypara1
24      660MB   662MB   1573kB               studypara2
25      662MB   663MB   1573kB               studypara3
26      663MB   663MB   262kB                secro
27      663MB   664MB   10.2kB               fota
28      664MB   664MB   524kB                abootbk
29      664MB   665MB   512kB                rpmbk
30      665MB   665MB   512kB                tzbk
31      665MB   875MB   210MB   ext2         custpack
32      881MB   2022MB  1141MB  ext4         userdata
33      2022MB  3901MB  1879MB  fat32        usbmsc

cat /proc/partitions
major minor  #blocks  name

 179        0    3817472 mmcblk0
 179        1      65536 mmcblk0p1
 179        2        512 mmcblk0p2
 179        3        128 mmcblk0p3
 179        4         32 mmcblk0p4
 179        5        512 mmcblk0p5
 179        6        500 mmcblk0p6
 179        7      15360 mmcblk0p7
 179        8        500 mmcblk0p8
 179        9       1024 mmcblk0p9
 179       10       1536 mmcblk0p10
 179       11       1536 mmcblk0p11
 179       12     368640 mmcblk0p12
 179       13      32768 mmcblk0p13
 179       14      73728 mmcblk0p14
 179       15      15360 mmcblk0p15
 179       16       1024 mmcblk0p16
 179       17       1536 mmcblk0p17
 179       18          1 mmcblk0p18
 179       19          8 mmcblk0p19
 179       20      10240 mmcblk0p20
 179       21       1024 mmcblk0p21
 179       22       1024 mmcblk0p22
 179       23       1536 mmcblk0p23
 179       24       1536 mmcblk0p24
 179       25       1536 mmcblk0p25
 179       26        256 mmcblk0p26
 179       27         10 mmcblk0p27
 179       28        512 mmcblk0p28
 179       29        500 mmcblk0p29
 179       30        500 mmcblk0p30
 179       31     204800 mmcblk0p31
 259        0    1114112 mmcblk0p32
 259        1    1834991 mmcblk0p33
 179       32        512 mmcblk0rpmb
lrwxrwxrwx    1 root     root            20 Jan  6 20:14 DDR -> /dev/block/mmcblk0p4
lrwxrwxrwx    1 root     root            20 Jan  6 20:14 aboot -> /dev/block/mmcblk0p5
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 abootbk -> /dev/block/mmcblk0p28
lrwxrwxrwx    1 root     root            20 Jan  6 20:14 boot -> /dev/block/mmcblk0p7
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 cache -> /dev/block/mmcblk0p14
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 custpack -> /dev/block/mmcblk0p31
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 fota -> /dev/block/mmcblk0p27
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 fsc -> /dev/block/mmcblk0p18
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 fsg -> /dev/block/mmcblk0p17
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 misc -> /dev/block/mmcblk0p16
lrwxrwxrwx    1 root     root            20 Jan  6 20:14 modem -> /dev/block/mmcblk0p1
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 modemst1 -> /dev/block/mmcblk0p10
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 modemst2 -> /dev/block/mmcblk0p11
lrwxrwxrwx    1 root     root            20 Jan  6 20:14 pad -> /dev/block/mmcblk0p9
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 persist -> /dev/block/mmcblk0p13
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 recovery -> /dev/block/mmcblk0p15
lrwxrwxrwx    1 root     root            20 Jan  6 20:14 rpm -> /dev/block/mmcblk0p6
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 rpmbk -> /dev/block/mmcblk0p29
lrwxrwxrwx    1 root     root            20 Jan  6 20:14 sbl1 -> /dev/block/mmcblk0p2
lrwxrwxrwx    1 root     root            20 Jan  6 20:14 sdi -> /dev/block/mmcblk0p3
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 secro -> /dev/block/mmcblk0p26
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 splash -> /dev/block/mmcblk0p20
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 ssd -> /dev/block/mmcblk0p19
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 studypara1 -> /dev/block/mmcblk0p23
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 studypara2 -> /dev/block/mmcblk0p24
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 studypara3 -> /dev/block/mmcblk0p25
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 system -> /dev/block/mmcblk0p12
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 traceability -> /dev/block/mmcblk0p21
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 tuningpara -> /dev/block/mmcblk0p22
lrwxrwxrwx    1 root     root            20 Jan  6 20:14 tz -> /dev/block/mmcblk0p8
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 tzbk -> /dev/block/mmcblk0p30
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 usbmsc -> /dev/block/mmcblk0p33
lrwxrwxrwx    1 root     root            21 Jan  6 20:14 userdata -> /dev/block/mmcblk0p32

```