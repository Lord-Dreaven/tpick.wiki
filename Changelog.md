```
Version 55:
  Fixed bug with script hanging if a scarab trap had been disarmed with 408.
  Fixed a bug and potentially other bugs that could see someone else in the room
  disarm a trap and the script mistakenly thinking you disarmed the trap so
  the script would move onto the lockpicking phase without disarming the trap.
```
---
```
Version 54:
  I broke the SCAN feature in an earlier version if your lockpick container was a keyring.
  This version unbreaks what I broke earlier so the SCAN feature should be working again for keyrings.
```
---
```
Version 53:
  Fixed bug with 407 not working properly.
```
---
```
Version 52:
  Fixed bug with script hanging when using a fossil charm.
```
---
```
Version 51:
  Fixed bug with script hanging when using gnomish bracers.
```
---
```
Version 50:
  Script should stop hanging when finding traps that have already been disarmed.
```
---
```
Version 49:
  Fixed bug with script not properly handling a failed lockpick attempt.
```
---
```
Version 48:
  Fixed bug with the "Calibrate Auto" setting calibrating calipers after every box.

  Fixed bug I introduced in previous version:
    Instead of fixing "Use Vaalin When Fried" I accidentally broke the "Always Use Vaalin" setting.
    "Always Use Vaalin" setting should be working again.
    "Use Vaalin When Fried" should now work like I described in Version 47 note.
  
  Fixed bug with spells and Lmastery Focus not being recast at the needed time.

  Fixed bug with script hanging when finding an already disarmed Glyph trap.
```
---
```
Version 47:
  Fixed bug with script hanging when finding a Needle trap that has already been disarmed.

  The setting "Use Vaalin When Fried" will now always use calipers/loresinging first.
  If a lock is too difficult even with a Vaalin lockpick then the script will handle
  difficult boxes like usual (407/wedges/give up).
  If the box isn't too difficult the script will always use a Vaalin lockpick.

  Changed the color scheme of the windows so it is easier to read.
```
---
```
Version 46:
  Fixed a couple of bugs introduced in the last version that happened depending on the outcome
  of the lockpick attempt.
```
---
```
Version 45:
  Removed the Version History tab.
    -Version History is now found in this Wiki.

  While picking at the Locksmith's pool.
    There are some ways to open a box (such as using 407 or a wedge) that automatically triggers the NPC
    to pay you without you having to ask the NPC to check the box. Before the stats from this box
    (payment, opened 1 box, etc) weren't being saved.
    This issue has now been fixed and all stats from using the locksmith pool should be properly recorded.

  Added images! Everyone loves images!

  Cleaned up code.
    -This (hopefully) won't have any effect on using this script.
    -This is purely a behind the scenes change to the code.
```
---
```
Version 44:
  Bug Fix:
    -Fixed issue with recent Water Lore change.
```
---
```
Version 43:
  Bug Fix:
    -Script no longer use LOOT if it will pick up a cursed item.
```
---
```
Version 42:
  New Option: Use Loot
    -When this option is checked the script will LOOT boxes instead of getting each each item individually from a box.
    -This is a checkbox option found under the 'Other' tab.
    -Note: The script no longer tracks silvers or items you get from boxes when this option is checked. This is because the tracking is tied to getting each item individually and I'm too lazy to change it at the moment, maybe in a future update.

  New Option: Water Lore Pick (99% of the credit for coding this goes to Larston because I was much too lazy to code it.)
    -If checked: If you have any ranks of Water Lore the script will track how much you have corroded the lock when using 407. If you corrode the lock enough to pick it with a lockpick then the script will attempt to pick the box with a lockpick instead of continuing to use 407.
    -This is a checkbox option found under the 'Other' tab.
	
  New Option: Water Lore Disarm (99% of the credit for coding this goes to Larston because I was much too lazy to code it.)
    -If checked: If you have any ranks of Water Lore the script will use 408 to corrode the trap so you can disarm it. This uses the 'Only Disarm Safe' option found under the 'Popping' tab
    -This is a checkbox option found under the 'Other' tab.
```
---
```
Version 41:
  Bug fixes:
    -For reaslsies this time: fixed issue with script getting caught in a loop when trying to put something away.

```
---
```
Version 40:
  Bug fixes:
    -Fixed issue with script getting caught in a loop when trying to put something away.
```
---
```
Version 39:
  Bug fixes:
    -Fixed issue with script trying to use a wedge when you don't have enough guild ranks to use a wedge.
```
---
```
Version 38:
  Bug fixes:
    -Fixed bug with script freezing after disarming an acid vial trap while ground picking.
```
---
```
Version 37:
  Bug fixes:
    -Fixed bug with script freezing after disarming a cloud trap while ground picking.
```
---
```
Version 36:
  Bug fixes:
    -Fixed crashing caused by Version 35 if you had a container with a non-standard message of 'You put' when trying to STOW something in it.
```
---
```
Version 35:
  Bug fixes:
    -Script should no longer get caught in a loop trying to STOW something if there is no room to stow the item.
```
---
```
Version 34:
  Bug fixes:
    -Script no longer crashes if Locksmith's Container is closed when script is started.
```
---
```
Version 33:
  All credit for this update goes to Renian.
  
  Bug fixes:
    -Storing the weapon you use to disarm scales traps in a container that doesn't report <Inv> or <Container> no longer causes you to attempt to disarm the box indefinitely.
    -If the scale trap weapon ID cannot be found, the script will exit.
    -Script no longer spams trying to put objects away if your STOW contaner is full. Instead, it pauses until you deal with it.
  
  Update:
    -;tpick pool will now fire ;go2 and bring you to the pool instead of complaining that you aren't there.
```
---
```
Version 32:
  Bug fixes with using calipers.
  Fixed errors found in the debug file.
```
---
```
Version 31:
  Bug fixes with using Gnomish Bracers.
```
---
```
Version 30:
  Bug fixes:
```
---
```
Version 29:
  Bug fixes:
    -Fixed bugs with Gtk.
```
---
```
Version 28:
  Bug fixes:
    -Fixed bug when using the POP feature.
```
---
``` 
Version 27:
  Update:
    -Script should now work proplery with the 'Emergency Module' of Gnomish Bracers.
```
---
```
Version 26:
  Update:
    -Script will only try DISARMing a plated box with vials bundled into your locksmith's container 3 times. After 3 times it will give up trying to DISARM and move on.
    -New setting 'Open Boxes' under the 'Other' tab. When checked you will automaticaly open boxes when using the GROUND option after you have disarmed/picked the box (the script has always done this.) When unchecked you will NOT open boxes after disarming/picking them. If you are using GROUND LOOT you will still open/loot the box no matter what this is set to.
```
---
```
Version 25:
  Bug fixes:
    -Script should no longer try to pop open boxes with glyph traps.
```
---
``` 
Version 24:
  Bug fixes:
    -Script should now properly recognize the new un-poppable box type: rune-incised
```
---
``` 
Version 23:
  Update:
    -There is now an option to use a Fossil Charm under the 'Other' tab of the setup menu.
```
---
```
Version 22:
  Bug fixes:
    -Script should now properly report how many vials of acid you have if you have unlimited putty and cotton.
```
---
```
Version 21:
  Update:
    -Script should now work with unlimited putty and cotton.
```
---
``` 
Version 20:
  Bug fixes:
    -Adding new messaging for using an acid vial on a plate trap.
```
---
```
Version 19:
  Bug fixes:
    -Dropping off and picking up boxes at the locksmith's pool wasn't working. Should be working now.
```
---
```
Version 18:
  Bug fixes:
    -Fixed issue with script not properly recognizing when you have turned in a difficult box at the locksmith's pool.
```
---
```
Version 17:
  Added messaging:
    -Added warning messaging about now having 20 ranks of Arcane Symbols to disarm scarabs.
```
---
```
Version 16:
  Added messaging:
    -The script might not work properly when working at the Locksmith's pool in Solhaven.
    -If this happens try this: set Description OFF then move to another room and back to the Locksmith's pool room.
    -I also added these instructions when starting the script at the Locksmith's pool in Solhaven.
```
---
``` 
Version 15:
  Bug Fixes:
    -The BUY feature should now work in every town, assuming the town locksmith shop has been properly tagged.
```
---
``` 
Version 14:
  Bug Fixes:
    -Fixed issue with Vaalin Lock Roll setting not working properly if you had 403 set to never.
```
---
``` 
Version 13:
  Bug Fixes:
    -The 'Start With Copper' feature wasn't working properly. This should now be working properly.
```
---
``` 
Version 12:
  Bug Fixes:
    -The POPPING feature of the script wasn't working at all. It should work now.
    -You no longer need to fill out red settings if you are popping boxes unless you have 'Pick Enruned' checked as well.
```
---
```
Version 11:
  Bug Fixes:
    -Fixed bug with containers with the word 'and' in them not showing up in list of containers in setup menu.
```
---
```
Version 10:
  Bug Fixes:
    -Fixed bug with fixing broken lockpicks task when using ;rogues.
```
---
``` 
Version 9:
  Bug Fixes:
    -Fixed bug where giving up on a box at the locksmith's pool was causing issues.
```
---
``` 
Version 8:
  Bug Fixes:
    -For real this time: Fixed issue with script not dropping an empty box if there are no trash receptacle in the current room.
```
---
```
Version 7:
  Bug Fixes:
    -Fixed issue with script hanging when trying to get things you can't pickup when bashing open boxes.
```
---
```
Version 6:
  Bug Fixes:
    -Fixed issue with Lmas Tricks not working properly when using ;rogues.
```
---
```
Version 5:
  Bug Fixes:
    -Fixed issue with script not dropping an empty box if there are no trash receptacle in the current room.
```
---
```
Version 4:
  Bug Fixes:
    -Fixed issue with script sometimes not working properly if you changed your profession.
    -Fixed issue with the 'Bash' feature not working when used as a command line variable.
    -Fixed bug with 'Picks On Level' setting only using Copper or Vaalin lockpicks.
    -Fixed bug with Trap Lore Bonus always being set to 0 if your character doesn't know 404 but they do know Lmas Focus.
```
---
```
Version 3:
  Bug Fixes:
    -Fixed issue with script not moving onto wedges/other options the first time you roll higher than your 'Vaalin Lock Roll' setting and don't pick the lock.
```
---
``` 
Version 2:
  Bug Fixes:
    -Fixed bug with script not properly calculating your lockpicking/disarming bonus from using Lock Mastery Focus.
```
---
```
Version 1:
  New and improved ;tpick!
      
  Cleaned up some code.
      
  Settings page:
    -Redid the settings page.
    -Changed some settings to be more clear in what they do.
    -If a setting doesn't pertain to your character (such as a setting only a Rogue would use and you're not a Rogue) then those settings are hidden.
    -Settings are now saved to a file in your Lich folder named 'Tpick Settings.'
    -You can now load settings from a different character.
    -Every setting has a tooltip to describe what that setting does.
    -Most of your old settings should transfer to the new settings when you first start the script.
        
  Stats:
    -Stats are now saved to a file in your Lich folder named 'Tpick Stats.'
    -Your old stats should save to the new stats when you first start the script.
      
  Information Window:
    -Created an Information Window that displays various information while the script is running.
    -The Information Window is now where you can see all of your stats.
    -You can select picking mode and options from the Information Window and start a picking session by clicking the 'Start' button.
    -You can click now click the 'Stop' button on the Information Window to finish up the current box you are working on and then stop working on anymore boxes.
    
  Command Line Variables:
    -You can now use the word 'pool' instead of 'worker'. Both now work and do the same thing.
    
  Other Things:
    -Many other things I am sure I'm forgetting.
```