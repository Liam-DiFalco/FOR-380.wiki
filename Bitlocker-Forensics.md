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
* Replace Z with the drive letter of the encrypted file