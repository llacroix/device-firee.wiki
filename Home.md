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
