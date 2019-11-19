# Welcome

## Basic setup
* Clone this repo to your root server
* Make sure you follow the installation guide in the [readme](https://github.com/Katalam/slotlist-discord-bot/blob/master/README.md)
* Once you have all requirements installed, you need to set up the database with `python3 init-database.py` or manually described in the [readme](https://github.com/Katalam/slotlist-discord-bot/blob/master/README.md)
* You can now start the bot with `python3 bot.py`
* Your bot is now running and will tell you his ready status with a terminal output line

## Adding a mission
### `!addMission <name_of_your_mission> <date> <time>`<br/>
* <name_of_your_mission> is a string, you need to have a name that fits discord's channel name requirements, but it will be converted in some way if not correctly
* <date> is a string with European syntax like dd.mm.yyyy but you can also use yyyy/mm/dd or any other
* <time> is a string with European syntax like hh:mm but you can also use any other without a space between

### `!addSlotsT "Groupname,Slotname\n"` (optional)
* if remote connection is not available for the discord membr who adds a mission, he can also create a slots.txt with this command
* argument have to be the output of the slotlist-editor.py or selfwriten with same data type

Data type of slots will be:
* each line is one slot starting with the first and ending with the last slot
* no empty lines inside the slotlist
* last character have to be a '\n' (a linebreak or slots have to be ended with a empty line)
* lines are groupname a comma and without a space the slotname eneded with a line break

### `!addSlots <mission_id>`
* <mission_id> is returned in the `!addMission` command and you can always check all missions with `!missions`
* it is a integer
* after that you can use `!slot`, mission is ready now

## Slotting
### `!slot <mission_id> <slot>`
* <mission_id> is returned in the `!addMission` command and you can always check all missions with `!missions` or the channel name for the mission
* <slot> yeah the number of the slot checked with `!missioninfo <mission_id>` with <mission_id> from above or the channel for the mission

### `!rslot <mission_id>`
* <mission_id> explained above for the mission you want to remove your slot

### `!aslot <player> <mission_id> <slot>`
* <mission_id> <slot> explained in `!slot`
* <player> is the tagged discord member, don't use something else, it will probably break something

## Other
### `!missioninfo <mission_id>`
* <mission_id> explained above
* output will be the mission slotlist and the informationen similar to the messages in the missions channels

### `!missions`
* Will list all missions inside the database