# EX---4-ORACLE-VM-VIRTUAL-BOX-INSTALLATION--
## AIM: To install Oracle VM VirtualBox, a free and open-source hosted hypervisor, on a computer system,enabling the creation and management of virtual machines for running multiple operating systems on a single host machine

## EQUIPMENTS REQUIRED:

• Hardware: PCs • Software: Oracle VM ware , CENT OS • A system with Oracle VM VirtualBox installed. At least 4 GB RAM and 20 GB free disk space. • Kali Linux ISO image, which can be downloaded from the official website. Procedure: Step 1: Download VirtualBox Go to the VirtualBox official website: VirtualBox Downloads Choose the appropriate version for your operating system: Windows hosts (for Windows users) macOS hosts (for Mac users) Linux distributions (for Linux users)

Step 2: Install VirtualBox (Windows/macOS) For Windows: 1. Open the downloaded installer ( VirtualBox-x.x.x-xxxx-Win.exe ). 2. Follow the setup wizard: Click Next. Select the installation location (default is recommended). Choose the components you want to install and click Next. The installer may show a warning about network interfaces; allow it to proceed by clicking Yes. 3. Click Install and allow the process to complete.

Step 3: Verify the Installation

Launch VirtualBox from the desktop or start menu.

The VirtualBox Manager should open, showing options to create and manage virtual machines.

Step-by-Step Installation Guide: Step 1: Download Kali Linux ISO

Go to the Kali Linux download page.

Download the Kali Linux ISO file.

Choose between 32-bit or 64-bit depending on your system (most systems are 64-bit). Download the Installer version for a full installation.

Step 2: Open Oracle VM VirtualBox

Launch VirtualBox on your computer.
<img width="1919" height="999" alt="688486760-d04bf4de-2efd-4cc6-80ca-687a81f7f7b0" src="https://github.com/user-attachments/assets/e56b5087-abc4-49c6-8053-2297100ad66e" />

Step 3: Create a New Virtual Machine

In VirtualBox, click on the New button to create a new virtual machine.

Name and Type Settings:

Name: Give a name like "Kali Linux". Type: Select Linux. Version: Select Debian (64-bit) or Debian (32-bit) depending on the ISO version you downloaded. 3. Click Next to proceed.

Step 4: Allocate Memory (RAM)

Choose how much RAM to allocate to your virtual machine.

Recommended: At least 2 GB (2048 MB) for Kali Linux, or 4 GB if possible. 2. Click Next.

Step 5: Create a Virtual Hard Disk

Select Create a virtual hard disk now.

Click Create.

Step 6: Select Hard Disk File Type Choose VDI (VirtualBox Disk Image). 2. Click Next. Step 7: Storage on Physical Hard Disk

Select Dynamically allocated (so the disk will grow as needed).

Click Next.

Step 8: Allocate Storage Space

Set the hard disk size. Kali Linux requires at least 20 GB of storage.
You can increase this if you plan to install many additional tools later. 2. Click Create.
Step 9: Configure Kali Linux ISO

Select the VM from the list in VirtualBox and click Settings.

Navigate to Storage from the side menu.

Under Controller: IDE, click the Empty CD icon.

On the right, click the CD icon next to Optical Drive and choose Choose a disk file....

Locate and select the Kali Linux ISO you downloaded.

Click OK.

Step 10: Start the Virtual Machine

In VirtualBox, click Start to boot up your Kali Linux virtual machine.
<img width="1603" height="974" alt="688486897-4509bc2a-1f35-4ba9-8892-7d402787d607" src="https://github.com/user-attachments/assets/1bc55bca-5cef-41ba-8fdf-45f284839511" />

Step 11: Begin Kali Linux Installation

The VM will now boot from the ISO. You’ll see a boot menu. Select Graphical Install and press Enter.

Step 12: Select Language and Region

Choose your language, location, and keyboard layout. These can be configured to your preference.
Click Continue after each selection.

Step 13: Configure the Network

You’ll be prompted to configure the network.

Enter a hostname for your system (e.g., kali). You can leave the domain name empty if you don’t need to set up a domain.

Step 14: Set Up Users and Passwords

Create a root password for the administrator account.

Choose a strong password and re-enter it for confirmation.

Step 15: Partition Disks

Choose Guided - use entire disk for simplicity (recommended for beginners).
Select the virtual disk you created earlier.

Choose All files in one partition.

Finish partitioning and confirm to write the changes to disk.

Step 16: Install the System

The installer will now copy files and install Kali Linux. This may take several minutes. Step 17: Install GRUB Bootloader
When prompted to install the GRUB bootloader, choose Yes.

Select the virtual hard disk as the location to install GRUB.

Step 19: Login to Kali Linux

Once the machine reboots, you’ll be presented with a login screen.

Log in using the root account and the password you set earlier.

EXPECTED OUTPUT
<img width="1920" height="1003" alt="688554456-8213ed3f-6574-4d8f-b712-4668ab249a60" src="https://github.com/user-attachments/assets/b4073eb5-81bc-40bb-9b08-3660be8238b6" />
<img width="1920" height="1003" alt="688555118-17e8a62d-a06c-4c8f-af87-b312d5ef58b9" src="https://github.com/user-attachments/assets/d641afe3-f2fa-47c7-b72a-c2311c491eba" />
<img width="1920" height="1003" alt="688554337-57a46264-8336-41f3-9382-303850945052" src="https://github.com/user-attachments/assets/1fec6c2c-9e7d-4d35-a325-43fa1b1ff93d" />

