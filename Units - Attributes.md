## Inventory Generation System

This system can be used to generate random inventory for a container. It works by using a weighted system of categories (Weapon Mags, Medical, Grenades, etc.) that can be set per container object (Vehicle, Supply Box, etc.).  When enabled on the object it works in one of two ways:  
- It can use an exact number to generate items, using the weighted categories.
- It can fill the container to %80 of it's max capacity using the weighted categories.  

When weighting a category, they higher the number it is the higher the chance of it being picked.  To disable a category, move the slider all the way to the left to 0.1.

## Vehicle Toughness

This adds a HandleDamage event handler to each vehicle that has toughness (I guess a more accurate term would be damage reduction) set higher than 0 that takes incoming damage and reduces it by the percentage set on the object (up to 95%).

Internally testing this using a Rooikat and a CSAT AT Missile specialist; at 0% (normal game damage) 1 Titan AT missile hit destroys the Rooikat.  At 95%, 3 Titan AT missile hits bring the vehicle damage to about 98% (and a few times blowing it up) making it completely unusable.

This was added mainly because it seems so hard to kill enemy tanks while they (AI controlled OPFOR) can obliterate us in one hit usually, so this makes the playing field a bit fairer.  

## Infinite Fuel

This spawns a handler that checks all enabled vehicles (even respawned ones) if their fuel is less than 100% and sets it back to full every 300 seconds.  I added this because I am working on a operation where vehicle tech had progressed faster than in our world and everything was "infinitely powered".  

## Conversation Dialog Helper

This tool sets up a unit (usually an NPC) to start a conversation defined in CfgSentences ([see Conversations Biki](https://community.bistudio.com/wiki/Conversations)).

When enabled, it takes the provided class path (i.e. MyAwesomeMission >> Briefing) and sets up an ACE interaction menu option to start the conversation.

You can also provide a Task ID to complete when the conversation starts, and code to run when the conversation starts.

## Timed Interaction

This option is on most placeable objects, when enabled it creates an ACE interaction menu option on the object that when selected will play a progress bar timer, then execute a code block on completion.

## Retain Vehicle Customization

When enabled, any vehicle attached to a vehicle respawn module will retain it's customizations upon respawn.