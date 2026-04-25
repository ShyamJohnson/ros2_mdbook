# <center>Ubuntu Setup</center>

## What is a Dual Boot ?

**Dual Boot** means installing two operating systems (e.g., Windows + Ubuntu) on the same physical machine, and choosing one at startup. 

## How Dual Boot Works 

- Firstly, our storage disk (which contains everything like our OS,files etc) will be partitioned or **divided into two parts**.

- In one part **windows** will be installed and in another part **ubuntu** will be installed

- Bootloaders like **GRUB (GNU GRand Unified Bootloader)**  is used to initialise during start and allows us to select the OS which we are going to use.

## Charecterstics 

- Runs directly on hardware.

- Has full access to CPU,RAM,GPU.

- Only one OS runs at a time (we have to select using bootloader).

## Advantages 

- Maximum performance when compared to other methods like VMs etc.

- Better hardware compatibility.

- Very reliable support to ROS 2.

- Easy to setup.


## Disadvantages 

- Even one mistake can delete the entire OS and its data which cannot be recovered.

