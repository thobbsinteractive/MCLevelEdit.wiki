
## Generating Creating Terrain
The Editor loads with random terrain. 
Select the **[World]** node to adjust the terrains attributes:

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/69a6b0b0-058a-40b5-bb77-dd15a16166b8)

You can change the attributes and see the terrain re-generate by clicking on the **[Increase]** and **[Decrease]** button for each field:

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/7de0405e-28e6-48d5-8f75-13a2000af432)

You can also edit each field to specific values and click **[Generate Terrain]**

***

## Level Properties
Select the **[World]** node to adjust the Level Properties:

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/f75b30bb-bdf1-44ee-a2c3-196966a14b79)

The Mana Total will be automatically calculated (based on the number of Monsters) when you first save the level.
The Mana Target is a percentage will also be automatically set (to 35%) when you first save the level.

***

## Navigation of the Map Editor
There are Zoom and Pan buttons for the map editor:

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/113dd7ec-0748-4ec3-8de2-9e760e161a19)

But you can also:
* Press the **Middle Mouse Button** to Pan.
* Scroll the **Middle Mouse Button** to Zoom in/out

**[Show Connections]** This will display the connections from any Switches (that trigger events) to Entities (Monsters, Volcanoes etc...).

**[Show Height-map]** This will switch between the Height Map and the Rendered Terrain.

***

## Building a Basic Level
To build a basic level you will need somewhere to Spawn (or you will start at 0,0), some basic spells and something to kill.

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/b2d05e52-0e62-4bf2-bcd5-1dbd4bce4c03)

1. Click the **[Add Spawn]** button...

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/0cdd9ac9-964f-421c-96ca-b831503e9186)

And click somewhere in the Map to place the Player Spawn point.

2. Click the **[Add Spell Jar]** button

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/039d6007-e2a3-4860-a463-75a36cb97f6b)

And click somewhere near the Player Spawn in the Map to place the Fireball Spell Jar.

You will also need to place a Possession Spell Jar to capture Mana. Use the Drop down menu to select the Possession Jar:

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/4903fd28-3570-4e43-a20b-d4d72d48b368)

Then click somewhere near the Player Spawn in the Map to place the Possession Jar.

You now need to add a Creature or two

3. Click the **[Add Creature]** button...

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/424b5758-e348-4c18-b52e-86e9f9d47269)

And click somewhere in the Map to place a Dragon. Add more if you like by clicking on other free places on the map

4. Run the game
Click **[Run]** to run your map.

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/cb570d16-b6ea-410c-8ae1-a8ff772db3e2)

If this is the first time you have run a level the Game Settings dialog will appear. Here you must first backup the levels and setup the game settings:

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/d60cba00-6d53-4a7d-a2d3-500110d73bd4)

Assuming you have the GOG Version of Magic Carpet and it is installed in the default location in Windows, Click **[Backup Original Levels]** then **[Save Settings]**
Close the Game Settings 

Click **[Run]** again to run your map:

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/cb570d16-b6ea-410c-8ae1-a8ff772db3e2)

You will be prompted to save you map and the game will run.
Once in-game. Click the Spinning Globe to play your level!

***

## Level Validation
In the **Game** menu you will find a option called **Validate Level**, Clicking this (or Saving your map) will check your map for any missing essentials or other problems that could cause a your map to crash.
The number Errors are Warnings is surmised on the buttons:

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/f0c128f5-79cb-426d-a8ac-8091fb8cab51)

Clicking either of these buttons will display the Validation Results dialog where you can see a list of problems with your level.

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/7131bb12-01f3-4332-bbfe-6b60e488e54e)

***

## Adding AI
You can adjust the number of enemy players using the **[Wizards]** node...

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/91859f5a-65dd-40a6-b5da-4010141a1f3e)

And adjust the Wizards Slider to add Enemy Players:

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/9fd5026a-e840-4c82-a76b-09372cf29d30)

The AI Players names will appear (They are always in the same colours/order)

Clicking on **[Vodor]** will show his Attributes:

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/01054417-9d79-4c21-9ddb-342c4d22f4d1)

Each of the above Spell Icon represents spells the AI player will have. You can set four states for each of their spells: 

**Will Learn the spell at the same time you pick it up**

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/d2edc65a-2e2d-4e5e-a011-2558521290b1)

**Carries the spell, but cannot use it** (note in testing this did not work and we think it was hard-coded)

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/23599089-e708-46bd-8cfb-ac60118a7c7e)

**Cannot use the spell at all**

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/36341529-1617-43d6-b3d1-c8036afd4abc)

**Starts With the spell**

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/adafc8d0-f975-471f-8ed9-4ed910d4a018)


