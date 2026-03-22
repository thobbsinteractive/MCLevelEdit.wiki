# Install and Run Magic Carpet
## Install DOS Box:
Before you can run Magic Carpet from the original CD on a modern PC you will need to install the DOS Box emulator. You can download it here: https://sourceforge.net/projects/dosbox/

## Create a Magic Carpet directory to run from
On your C drive create the following directory:  
`C:\Magic Carpet`

## Configure dosboxMC.conf
After installing DOS Box you must download the following file: https://github.com/thobbsinteractive/MCLevelEdit/blob/development/DOSBox/dosboxMC.conf  
And copy it to `C:\Magic Carpet`  

Edit the following lines in dosboxMC.conf:  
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

## Running Magic Carpet
If everything has been done right, Magic Carpet will run. If you are using Magic Carpet Plus, you will have to choose, pick Magic Carpet and NOT Hidden Worlds  

<img width="642" height="506" alt="image" src="https://github.com/user-attachments/assets/4dc499c4-41a6-4428-ae43-c5a46658ce14" />

Select your language:  

<img width="643" height="506" alt="image" src="https://github.com/user-attachments/assets/a4e01c55-3c45-4652-bbed-f423af549bd2" />

You now have to set the Sound Settings:  

<img width="643" height="507" alt="image" src="https://github.com/user-attachments/assets/83312774-59a2-49b2-a79a-f6bc09178f0c" />

Use the following Sound Settings:  
- Sound Blaster 16  
- Sound Blaster 16 FM  
- I/O = 220  
- IRQ = 5  
- DNA = 1  

Watch the Into and when you finally get to the main menu, click the spinning globe to start playing the first level
Once the level loads, Press "R" to switch to High Res (otherwise it will be too fast to play)

<img width="642" height="505" alt="image" src="https://github.com/user-attachments/assets/092bedba-ec55-4e3e-a065-27f6c40ec795" />

# Run the Level Editor
Now that Magic Carpet is running it is time to run your own level. Install the Level Editor:  https://github.com/thobbsinteractive/MCLevelEdit/releases/latest  

Create and Save or Load an existing Level: https://github.com/thobbsinteractive/MCLevelEdit/wiki#getting-started-by-building-a-basic-level

Then open the Game Settings and set them accordingly:  

<img width="992" height="573" alt="image" src="https://github.com/user-attachments/assets/112ea396-f712-4498-ba21-c93353c0827e" />

Click "Check Paths", if everything is okay you will see a success message. You can run your selected level now  

<img width="240" height="157" alt="image" src="https://github.com/user-attachments/assets/85fe2b4a-ea8b-4886-9cee-cfbb4f81b4c4" />
