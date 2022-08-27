Every event have it's own set with allowed cars. 

Each event entry consists of EventId, Cars array, and PartUnlockIds array. Meanwhile, every Car entry contains CarId, Unknown Array #1, Part Unlock Type Index, "The FF Array", Parts Amount Id and Difficulty Id. Note that all values on JSON file is presented as HEX strings without any Integer representation, it's done to ensure that the original file byte structure will be identical.

**EasyDrive UI limit notice**: Game will display only 8 various events, and when there is more than 8 - some of event positions will be overlapped by other events. For now the only solution to have more than 8 events - is to use World Map, where all your events should be displayed.

Event ID list: https://github.com/VladManyanov/NFSMW2012ModdingTools/blob/main/docs/EventIDs.txt

Modification Parts ID list: https://github.com/VladManyanov/NFSMW2012ModdingTools/blob/main/docs/PartsIDs.txt

Let's take event "Collateral Damage" as example:

***

![Collateral Damage event example](https://github.com/VladManyanov/NFSMW2012ModdingTools/blob/main/pics/event_example.png)

**EventId**: ID of the event race. That ID is not the same ID which you probably used on various trainers, it can be found in the event .dat file with specific offset, or just use our Event IDs list.

_Example: 80 03 16 00 is "Collateral Damage" event._

**CarId**: Car ID represented in byte array form, can be taken from any Car ID list.

_Example: 8C BD 10 00 is Lancia Delta HF car._

**UnknownArray1**: Unknown byte array. 

**PartUnlockTypeIndex**: Integer index of the Parts Unlock pair.

_Example: ID 0 means that 1st place on event must unlock Part IDs 0400 and 0700._

**TheFFArray**: Unknown byte array, usually is all FF bytes, but sometimes not.

**PartsAmountId**: Byte array with amount of unlockable Parts after winning, where first byte is the amount.

_Example: "02" to unlock two parts (1st and 2nd places), "01" to unlock one part on 1st place only, "00" to disable unlocks._

**DifficultyId**: Event difficulty label, where third byte means difficulty value. Not sure if have any gameplay impact, but it controls the UI placement of event, as well as the color line.

_Example: 03 00 02 00, where third "02" means Medium difficulty, can be "03" for Hard, "01" for Easy, and "00" for unknown (looks as Gray) difficulty label._

**PartUnlockIds**: Parts byte arrays, each line represents Performance Part ID to be unlocked. Full list of values can be found in Modification Parts ID list file.