# <center>Ubuntu Setup</center>


## Add a Restore Point

Doing this will make sure your current files, folders and data is safe by capturing the current OS copy.

- First, Search **Create a Restore Point** in Windows -> Start
- Then You Should see a local disk in **Available Drives**
- Click on **Create** 


<center><img src="/assets/img/Res1.png" width="400" height="500"></center>

<br>

- After clicking create, Type your restore point name for future backup.
- Click **Create**.

<br>

<center><img src="/assets/img/Res2.png" width="500" height="300"></center>

<br>

---

## Bitlocker Encryption

BitLocker prevents Ubuntu from accessing and modifying your disk, so it **must be disabled before installing Ubuntu** to avoid errors and data loss.

- Mostly, Bitlocker will not be available in Windows.
- Bitlocker will be available in Windows Pro, Windows Enterprises, Windows.

**To Check whether the protection is turned on/off for a drive :**

- Go to Start 
- Type **Powershell** 
- right click on powershell 
- click on **run as administrator**.

**Paste this line in Powershell** and press enter.

```
manage-bde -status
```
<br>

- **Check if the protection is Off, then Its fine.**
<br>

<center><img src="/assets/img/prooff.png" width="500" height="300"></center>

<br>

- **If the protection is On**
<br>

<center><img src="/assets/img/proon.png" width="500" height="300"></center>

**Then paste this command**

```
Disable-Bitlocker -MountPoint "F:"
```
> In the place of "F" check your volume name and replace it.

---

## Disk Partition

This is a important part in ubuntu installation.

We are going to partition two different OS (windows and Ubuntu) in a same disk.

**How it is done**

- Firstly, we are going to reduce the partition volume (usually C drive) because before shrinking volume we will have only a single partition where we cannot add another. 

- We are going to shrink volume so that we will get unallocated disk space where we can place another OS.

**Steps for Disk partition**

Firstly, Open the command prompt and paste this

```
diskmgmt.msc
```

- You can see a window like this, and right click on C drive disk.

<center><img src="/assets/img/disk1.png" width="900" height="400"></center>

<br>

- After right click , Select Shrink volume 

<center><img src="/assets/img/disk3.png" width="600" height="400"></center>

<br>

- Now you have to enter the amount of size to be shrinked (3rd option) :

    - 1 GB is equal to 1024 MB
    - For example -> If you want to allocate 100 gb, you have to multiply 100 by 1024, which is 102400.

- **But you have to check how much size you are allowed to shrink**

<center><img src="/assets/img/disk4.png" width="600" height="400"></center>

<br>

- Now divide that number with 1024 and check how many GB you can shrink.

- For eg: If we have 370940 MB as available space, and divide it by 1024 we get aprroximately 362 GB.

- So choose how much GB to be allocated for ubuntu and type that number in MB

- We recommend to **Allocate minimum of 80 GB** as we have to install some packages and also to run simulations.
    
****
<br>

| Category       | RAM        | Disk Space | Usage Level          |
|---------------|-----------|------------|----------------------|
| Low config       | 4 GB      | 50-70 GB   | Basics + Light ROS 2 |
| Mid config     | 8 GB      | 70-100 GB   | Full ROS 2 + Projects |
| High config      | 16 GB+    | 100-150 GB or more | Simulation + Heavy Work |



<br>

> 💡 **Tip:**  
> Always dont utilise complete shrink size for ubuntu itself , leave some for windows too.

---


**After these steps you will now have a unallocated free space (storage depends on your input eg 150gb,100gb).**

<br>

<center><img src="/assets/img/disk5.png" width="800" height="400"></center>
