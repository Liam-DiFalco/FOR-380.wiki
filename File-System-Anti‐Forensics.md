## Overview 

Hiding Volumes: Disk Management, DIskpart, Etc

Slack Space

NTFS
* NTFS file tunneling
* Alternate data streams
* time stomp 
* Extrended Attributes

Hiding Files

File System Recovery

Encrypted File Systems: EFS, VeraCrypt, etc

### Hiding a volume

* Remove drive letter (mount point) using Disk Management

Step 1: Click remove to remove drive letter assignment
Step 2: Use diskpart to list and remove volumes

### Hiding data in slack space

* **Slack space** = extra allocated (unused) space in files

![image](https://github.com/user-attachments/assets/cfbe3bea-b8db-4bc4-96e6-4e644a5569c6)

Windows will only copy the content of the file, not the un-allocated file slack space

**Slacker**

Slacker hides data in slack space
* Works with NTFS volumes only
* Features file obfuscation and pseudo-random data scatter


![image](https://github.com/user-attachments/assets/1fcd1a02-d2e5-4b71-a80b-fc683df945ea)

![image](https://github.com/user-attachments/assets/9651c0c8-94b3-4fa2-8637-deb2d9a87f0b)


### NTFS File System Tunneling

Deleting a file then creating a new file with the same name within a very limited timeframe, will preserve the creation time of the old file and get used by the new one.

The file system entry for the old file will be reused by the new file


### NTFS Alternate Data Stream

Every file has a single $Data stream by default, but NTFS allows multiple data streams

![image](https://github.com/user-attachments/assets/94cdecb8-bfef-4825-ad50-55d5266012f8)

A place to store (Hide) data, which is not displayed by Windows Explorer or command line 'dir' view.

Intended to store extra file metadata
* Used by outlook, IE, AV programs, etc

Exploited by malware to hide malicious tools

