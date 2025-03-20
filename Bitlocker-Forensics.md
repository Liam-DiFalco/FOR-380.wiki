Bitlocker operates by encrpyting the entire drive with either the AES-128, AES-256 or XTS-AES encryption alogrithm

Bitlocker also requires that the user enter a password or pin to access the data. the drive will remain locked until the correct password or PIN is entered

### BDE
Full VOlume Encryption by microsoft
* Method for encrypting a single partition
* FUll Disk Encryption leaves parts of the disk unencrypted

Encrypts data with either 128-bit or 256-bit AES
* Symmetric Key Algorithm 

### How BDE works

Key used to do the encrpytion (Full Volume Encryption Key (FVEK) and or TWEAK key) is stored in the Bitlocker Metadata on the protected volume
* Key encrypted using another key: Volume Master Key VMK
* Several COpies of the VMK are stored in the metadata
* Each VMK is encrypted with another key known as the key-protector key.

![image](https://github.com/user-attachments/assets/235fbb91-66cd-4626-b851-84c3099d0ede)


### Obtain Recovery password
Administrative Command prompt:

manage-bde.exe -protectors -get Z: -Type recoverypassword
* Replace "Z" with the drive letter of the encrypted volume

To Obtain all "protectors" for a volume, simply remove the -type recoverypassword option

### Detecting bitlocker
Any time you see FVE in file name or file hex, its encrypted

### Unlock a Drive
Windows Script Host (Script): Automation program that provides scripting abilities comparable to batch files

Unlock a drive with cscript command, leaving the master key in the clear by using these commands
* cscript manage-bdg.wsd unlock c:
* cscript manage-bdg.wsf autounlock enable c:

### Breaking bitlocker
First make an offline full disk image
Recover the password 
* Booting live, use Bitlocker control panel, record password
Use a program to unlock the encrypted image
* Dislocker
* Arsenal Image Mounter
* EnCase
* Libbde

### Alternative options
Extract the binary decryption key from the computers memory dump
* Must be performed on a live system and unlocked!

Use tools to grab Memory dump
* FTK Imager
* Belkasoft Live RAM Capturer.
* etc

Use Elcomsolft Forensic Disk Decryptor to load the RAM image, locate and extract the bitlocker decrpytion key, and use that key to either mount the encrypted volume or decrypt it for offline analysis