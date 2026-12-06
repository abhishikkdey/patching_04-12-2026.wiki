`![alt](url)steps`
`1. download patch/OPatch and placed in shared folder`

`2. Identified when was lat patch applied by command`

   `'Opatch lsinventory'`

`3. verify OPatch utility version`

`4. backup old OPatch`
   `'mv OPatch bkp_OPatch`

`5. unzip patch`
   
`'unzip p33859214_190000_Linux-x86-64.zip -d /u01/app/oracle/product/19.0.0/dbhome_1/'`
`'unzip p6880880_190000_Linux-x86-64.zip -d /u01/app/oracle/product/19.0.0/dbhome_1/'`

`6 prerequisite`

    `6.1 Run OPatch Conflict Check`

        `'/u01/app/oracle/product/19.0.0/dbhome_1/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/app/oracle/product/19.0.0/dbhome_1/33859214/33803476/33806152'`



`<img width="1355" height="345" alt="image" src="https://github.com/user-attachments/assets/1ee8516a-5305-4317-a8d0-632d6df5bc64" />`


`'/u01/app/oracle/product/19.0.0/dbhome_1/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/app/oracle/product/19.0.0/dbhome_1/33859214/33803476/33815596'`


`<img width="1355" height="351" alt="image" src="https://github.com/user-attachments/assets/3b8b2a34-8a9e-488c-a01b-f5a2de838e29" />`

     `6.2 Run OPatch System Space Check`

         `'vi /tmp/patch_list_dbhome.txt'`

           
`<img width="644" height="71" alt="image" src="https://github.com/user-attachments/assets/7cdde464-44d3-4768-a7b4-5d532d8db833" />`

`<img width="1008" height="285" alt="image" src="https://github.com/user-attachments/assets/11b20099-c70d-4c96-8e55-eb36edbf90a7" />`
`##(space is not available)`


`# Adding a disk in VM`

``[oracle@localhost ~]$ df -h``
``Filesystem             Size  Used Avail Use% Mounted on``
``devtmpfs               1.8G     0  1.8G   0% /dev``
``tmpfs                  1.8G     0  1.8G   0% /dev/shm``
``tmpfs                  1.8G  9.5M  1.8G   1% /run``
``tmpfs                  1.8G     0  1.8G   0% /sys/fs/cgroup``
``/dev/mapper/ol00-root   50G   48G  3.0G  95% /``
``/dev/sda1             1014M  250M  765M  25% /boot``
``/dev/mapper/ol00-home   27G   77M   27G   1% /home``
``oracle_db_softwares    327G  161G  166G  50% /media/sf_oracle_db_softwares``
``tmpfs                  360M   24K  360M   1% /run/user/1000``
``/dev/sr0                51M   51M     0 100% /run/media/oracle/VBox_GAs_7.2.2``


``[root@localhost ~]# vgs (to view amount of free space available)``
  ``VG   #PV #LV #SN Attr   VSize   VFree``
  ``ol00   1   3   0 wz--n- <79.00g 4.00m``

``[root@localhost ~]# vgdisplay``
  ``--- Volume group ---``
  ``VG Name               ol00``
  ``System ID             ``
  ``Format                lvm2``
  ``Metadata Areas        1``
  ``Metadata Sequence No  4``
  ``VG Access             read/write``
  ``VG Status             resizable``
  ``MAX LV                0``
  ``Cur LV                3``
  ``Open LV               3``
  ``Max PV                0``
  ``Cur PV                1``
  ``Act PV                1``
  ``VG Size               <79.00 GiB``
  ``PE Size               4.00 MiB``
  ``Total PE              20223``
  ``Alloc PE / Size       20222 / 78.99 GiB``
  ``Free  PE / Size       1 / 4.00 MiB``
  ``VG UUID               5ie6d2-JbBr-dRlY-VbPd-XJhD-jRfX-GPBBEH``


``[root@localhost ~]# pvcreate /dev/sdb``
  ``Physical volume "/dev/sdb" successfully created.``
``[root@localhost ~]# pvs``
  ``PV         VG   Fmt  Attr PSize   PFree ``
  ``/dev/sda2  ol00 lvm2 a--  <79.00g  4.00m``
  ``/dev/sdb        lvm2 ---   20.00g 20.00g``


``[root@localhost ~]# **vgextend ol00 /dev/sdb**``
  ``Volume group "ol00" successfully extended``
``[root@localhost ~]# **vgs**``
  ``VG   #PV #LV #SN Attr   VSize  VFree ``
  ``ol00   2   3   0 wz--n- 98.99g 20.00g``


``'lvextend -L+20G /dev/mapper/ol00-root'``


``**xfs_growfs /******``


```[root@localhost ~]# df -h```
```Filesystem             Size  Used Avail Use% Mounted on```
```devtmpfs               1.8G     0  1.8G   0% /dev```
```tmpfs                  1.8G     0  1.8G   0% /dev/shm```
```tmpfs                  1.8G  9.5M  1.8G   1% /run```
```tmpfs                  1.8G     0  1.8G   0% /sys/fs/cgroup```
```/dev/mapper/ol00-root   70G   48G   23G  68% /```
```/dev/sda1             1014M  250M  765M  25% /boot```
```/dev/mapper/ol00-home   27G   77M   27G   1% /home```
```oracle_db_softwares    327G  161G  166G  50% /media/sf_oracle_db_softwares```
```tmpfs                  360M   24K  360M   1% /run/user/1000```
```/dev/sr0                51M   51M     0 100% /run/media/oracle/VBox_GAs_7.2.2```

apply the patch with following command

/u01/app/oracle/product/19.0.0/dbhome_1/OPatch/opatch apply /u01/app/oracle/product/19.0.0/dbhome_1/33859214/33803476/33806152







