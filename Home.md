Special thanks to the guild "[nordic marauders](https://community.crowfall.com/topic/25682-deutsch-nm-nordic-marauders/)" for testing this application. 

[<<<<< download >>>>>](https://github.com/Crowtails/meter/releases)

# Features
Realtime and archive statistics for [Crowfall](https://crowfall.com/en-US/):
 * Detail DMG/DMGin/Heal/Healin Skills->Target incl. crit and skill-tooltip
 * DMG type out
 * DMG type in
 * DMG out Graph
 * Heal out Graph
 * Heal in DMG in Graph
 * Total DMG out
 * Maxhit
 * Total Heal out
 * Max Heal
 * DMG Hit Count
 * Heal Hit count
 * Total Heal in
 * Total DMG in
 * MostdangerEnemy
 * Your Healer
 * Your Target
 * Dodges
 * Fight-Timer
 * DMG Crit Out 
 * Heal Crit Out 
 * DMG Crit In
 * heal hit in 
 * Heal Crit In 
 * group user 
 * RAID, full Logtransmition and raidfight detection incl. full group log
 * archiv statisics module.
 * Network / group/raid functions based on firebase simply add a realtime firebase to your crowtails to communicate 10gb for free as of today 11.06.2020.

# about accuracy
   log data provided isnt exactly considered 100% accurate. 
   Some dmg types are still wrong, others are missing. A bunch of nice to have informations are nowhere to be found ...
   Crowtails uses a complete build in skill-list and enemy database to eliminate some of those problems.

# translations
   As of today only english / english client is supported. 

# Sourcecode
   Fast code, no documentation, no nice classes, no nice structure.

# Installation
   Enable Crowfalls log function, by logging in the game > click settings > last settings page "write combat log".
   Use installer.

# it's not working / troubleshotting
   make shure, crowfall write log options is on
   make sure the Dotnetframework 4.7 is installed.
   check if "windowskey + r" %appdata%/../locallow/Art+Craft/Crowfall/CombatLogs does contain log-files
   reinstall crowtails

# reporting crashes, bugs, and suggestions
   use github or ingame "Schnee"

# limitations
   dmg types
   group dmg/heal without server
   pve inaccuracy

# Server
   1.) Log into > https://console.firebase.google.com/ (user your google account)
   2.) Click database > realtime db > create testdb
   3.) add:
         {
           "rules": {
             ".read": true,
             ".write": true,
             ".indexOn": ["t"]
           }
          }
       into rules.
   4.) Set server to https://*this string*.firebaseio.com/ (server need to be only the db id) 
![](https://cdn.discordapp.com/attachments/699668994336096297/722473157516197968/firebase_login_getstartet.PNG)
![](https://cdn.discordapp.com/attachments/699668994336096297/722473159344783373/firebase_newproject.PNG)
![](https://cdn.discordapp.com/attachments/699668994336096297/722473154869461123/firebase_database.PNG)
![](https://cdn.discordapp.com/attachments/699668994336096297/722473122368061541/firebase_rules.PNG)

# Configuration
![](https://cdn.discordapp.com/attachments/699668994336096297/722473133998866452/buttons.PNG)
![](https://cdn.discordapp.com/attachments/699668994336096297/722473129426812968/settings.PNG)
## Windows
## Base
## Network

# Using the app
## Graphs
### DPS
![](https://cdn.discordapp.com/attachments/699668994336096297/722473150373167114/dpsoutgraph.PNG)
![](https://cdn.discordapp.com/attachments/699668994336096297/722473152831160320/dpsoutskillsbars.PNG)
### HPS in / DPS in
![](https://cdn.discordapp.com/attachments/699668994336096297/722473148125020183/dpsin_hpsin.PNG)
### HPS out
![](https://cdn.discordapp.com/attachments/699668994336096297/722473124905353296/hpsout.PNG)

## Details
![](https://cdn.discordapp.com/attachments/699668994336096297/722473143121477672/detail_menu.PNG)
![](https://cdn.discordapp.com/attachments/699668994336096297/722473146208485417/detail_skill_tooltip.PNG)
### DPS
![](https://cdn.discordapp.com/attachments/699668994336096297/722473138574589982/detail_dps.PNG)
### HPS
![](https://cdn.discordapp.com/attachments/699668994336096297/722473141141635205/detail_hpsout.PNG)
### DPSin
![](https://cdn.discordapp.com/attachments/699668994336096297/722473140323745878/detail_dpsin.PNG)
### HPSin

## Raid
![](https://cdn.discordapp.com/attachments/699668994336096297/722473126880870420/raidinfo.PNG)
## Archive
![](https://cdn.discordapp.com/attachments/699668994336096297/722473132446711828/Archiv.PNG)
