steps
1. download patch/OPatch and placed in shared folder

2. Identified when was lat patch applied by command

   'Opatch lsinventory'

3. verify OPatch utility version

4. backup old OPatch
   'mv OPatch bkp_OPatch

5. unzip patch
   
'unzip p33859214_190000_Linux-x86-64.zip -d /u01/app/oracle/product/19.0.0/dbhome_1/'
'unzip p6880880_190000_Linux-x86-64.zip -d /u01/app/oracle/product/19.0.0/dbhome_1/'

6 prerequisite

    6.1 Run OPatch Conflict Check

        '/u01/app/oracle/product/19.0.0/dbhome_1/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/app/oracle/product/19.0.0/dbhome_1/33859214/33803476/33806152'



<img width="1355" height="345" alt="image" src="https://github.com/user-attachments/assets/1ee8516a-5305-4317-a8d0-632d6df5bc64" />


'/u01/app/oracle/product/19.0.0/dbhome_1/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/app/oracle/product/19.0.0/dbhome_1/33859214/33803476/33815596'


<img width="1355" height="351" alt="image" src="https://github.com/user-attachments/assets/3b8b2a34-8a9e-488c-a01b-f5a2de838e29" />

     6.2 Run OPatch System Space Check

         'vi /tmp/patch_list_dbhome.txt'

           
<img width="644" height="71" alt="image" src="https://github.com/user-attachments/assets/7cdde464-44d3-4768-a7b4-5d532d8db833" />

<img width="1008" height="285" alt="image" src="https://github.com/user-attachments/assets/11b20099-c70d-4c96-8e55-eb36edbf90a7" />
##(space is not available)




