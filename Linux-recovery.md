Highly useful videos
------------------------
1- [Test Disk - How to Recover Files from a Faulty Hard-Drive](https://www.youtube.com/watch?v=Exq-aWBmRyI&list=PL868E3A52393FE8DE&index=12)

2 - [How to recover deleted files in Ubuntu #12](https://www.youtube.com/watch?v=QGAgpl77Vmc&list=PL868E3A52393FE8DE&index=13)

Using [testdisk](http://www.cgsecurity.org/wiki/TestDisk_Step_By_Step)
------------------

STEP 1 (using live ubuntu, never in a installed OS)
------------------------------------------------------
```
$ wget http://www.cgsecurity.org/testdisk-6.14.linux26-x86_64.tar.bz2
$ tar -jxvf testdisk-6.14.linux26-x86_64.tar.bz2
```

STEP 2
-----------
```
$ sudo testdisk-6.14/testdisk_static
```

STEP 3 : choose logging method [No Log]
------------------------------------------

STEP 4 : select a media to recover
------------------------------------
```
>Disk /dev/sda - 500GB/ 465GiB - ST500DM002-1BD142
```
STEP 5 : [Partition table type selection](http://www.cgsecurity.org/wiki/TestDisk_Step_By_Step#Partition_table_type_selection)
-------------------------------------------
eg. Intel


STEP 6 : Current partition table status
-------------------------------------------
"Analyse" to check your current partition structure and search for lost partitions

Advanced

STEP 7
----------------------------------------------------------


References
---------------

[How can I recover my data after replacing Windows with Ubuntu? [duplicate]]([http://askubuntu.com/questions/245987/how-can-i-recover-my-data-after-replacing-windows-with-ubuntu/246508#246508)

[Installing software in the Ubuntu system that has overwritten will destroy even more data and make it almost impossible to recover anything]. (https://help.ubuntu.com/community/DataRecovery#CAUTION)

[How do I recover my accidentally lost Windows partitions after installing Ubuntu?](http://askubuntu.com/a/286206/37643)