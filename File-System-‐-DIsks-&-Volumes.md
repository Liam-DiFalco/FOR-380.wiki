* Disks & Partitions
* Partitioning schemes
 * Master boot record (MBR)
    * Has a size of 512 bytes, includes a partition table and bootstrap code
![image](https://github.com/user-attachments/assets/07150a24-ab62-4c1f-8daa-d91a2592e978)

 * GUID Partition Table (GPT)
    * Protective MBR Block, Primary GPT Header, and Partition Entries 
![image](https://github.com/user-attachments/assets/04db220b-3eab-461a-ac84-8b4e3762e0a0) 
    * You can recover this disk by taking the GPT backup info and repairing the broken GPT info.


* Corrupting volume information
  * You can find a backup of file system info at the end of the volume and repair the volume.
![image](https://github.com/user-attachments/assets/69a85f47-d432-4457-9f9a-8fbc246b8a1a)

* Disk Formatting 
  * The only thing that you do when formatting is file information like its location and name, but not the actual data.
  * You cannot recover with the Backup of File System info
  * You can recover individual files with carving. 

* Disk Wiping
  * There is not anything to be recovered.

