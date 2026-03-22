## Install DOS Box:
Before you can run Magic Carpet from the original CD on a modern PC you will need to install the DOS Box emulator. You can download it here: https://sourceforge.net/projects/dosbox/

## Create a Magic Carpet directory to run from
On your C drive create the following directory:  
`C:\Magic Carpet`

## Configure dosboxMC.conf
After installing DOS Box you must download the following file: https://github.com/thobbsinteractive/MCLevelEdit/blob/development/DOSBox/dosboxMC.conf  

Edit the following lines in dosboxMC.conf  

Change this line to point to where you want Magic Carpet to being installed when it is first run from the CD in DOSBox  
`mount C "C:\Magic Carpet"`  
Change this line to point to the either your CD Drive:    
`mount d d:\ -t cdrom`  
OR an iso of the CD:  
`imgmount d "C:\Magic Carpet\CD.iso" -t iso -fs iso`  
OR you can also mount a folder as a CD drive:  
`mount d "C:\Magic Carpet\CARPET.CD" -t cdrom`  

## Launch DOS Box with the dosboxMC.conf
The best way to do this is to copy the existing DOS Box shortcut and edit to run with the following command:  
`"C:\Program Files (x86)\DOSBox-0.74-3\DOSBox.exe" -conf "C:\Magic Carpet\dosboxMC.conf"`  

<img width="399" height="565" alt="image" src="https://github.com/user-attachments/assets/f16703ee-094e-40f4-aeda-2713e09f558d" />