Okay, the quick lazy way to do this (while having a framework for what is needed in a battlescribe unit entry) is to duplicate a datasheet and edit it so that the new one becomes your new unit.

Expand The Shared Selection Entries section and right click + copy a unit (At the moment, don't choose a weapon profile or something like that). For our example, we will create a Castellan from the Company Commander.

![image](https://user-images.githubusercontent.com/118828186/203455637-8ddc70e8-8345-4241-b5eb-7438c15029cd.png)

Select the Shared Selection Entries heading and paste in the Company Commander. You want to get the heading selected so that you don't then paste the copy of the company commander as a nested entry under the original Company Commander.

![image](https://user-images.githubusercontent.com/118828186/203456007-b08dcf75-9507-4dec-802c-8b2c4a71d885.png)

When copying things this way, the second copy will generally be the second one in the list. To save yourself a headache and to avoid messing up things that have referenced your 'donor' entry, immediately rename the copy to something else (In this case, the Cadian Castellan) in the Name field on the right panel, under 'Basics'.

![image](https://user-images.githubusercontent.com/118828186/203456196-0f06b6be-a060-4b68-9708-6682d9771316.png)

On this panel, you will find some things you can edit.

_Unique ID:_ Don't touch this
_Name:_ The Name of the unit
_Reference:_ The book and page number where these rules are referenced from. It is good practice to get this up to date and correct if possible so that people can easily find the actual rules in rulebooks for tournaments etc. 
_Selection Entry:_ For this, you can choose whether the Entry is a Model, Unit or Upgrade.
- Models are Single-Model units and most of the new guard units are like this
- Units are more complex entries that would generally have multiple models, like command squads, infantry squads and Russ squadrons.
- Upgrades are generally wargear choices
_Costs:_ Same as what they are in 40k. Add in the base costs without extra paid wargear at the top level and add in individual wargear costs in the nested wargear selection entries.
_Entry:_ Hidden by default hides the selection entry, and people use these in conjunction with modifiers to unhide the entry when certain criteria is met. For example, you could gate off warlord traits for a unit from being visible unless that unit is a character and the player selects it as their warlord.
I don't know what Collective or Import mean here.

_Categories:_ Simply put, these are Keywords. The Primary selection circle will be explained later but it's what you use to designate what battlefield role a unit is. For the other keywords for a unit, like Imperium or Astra Militarum, you can find these in the filter categories box by typing them in and ticking the SQUARE box on them adds the keyword to the unit. You can see the current keywords assigned to a unit by looking at the box above the filter categories section.

_Quick Constraints:_ Idek

What we want to do next is to update the Reference, Costs and Categories fields as explained above to include the appropriate values and keywords. In the Categories section, be sure to remove the existing 'Faction:<REGIMENT>' Category/Keyword as this is no longer relevant for 9th ed.

**Unit Datasheet Stats**

To fix up the stats for our Company Commander-Turned Castellan, find the 'Company Commander' Profile on the left 

![image](https://user-images.githubusercontent.com/118828186/203458039-ac978454-7121-4945-ab86-bf5e05d3a0ba.png)

After that, simply enter in the stats as appropriate. Ideally, stick to the formatting that is already present.

![image](https://user-images.githubusercontent.com/118828186/203458131-4caf642a-f4c4-4f32-b451-7ae8e8c1ad62.png)

_Wargear choices:_
It can be said that the Castellan can swap its chainsword or laspistol with a few other options that already exist in the 8th ed book, and the old Company Commander just so happens to have the same starting choices. 
![image](https://user-images.githubusercontent.com/118828186/203458770-25dc1773-c95f-4b1c-b3e5-87885d649966.png)
What we want to do now is to update the Chainsword options so that they match up with the new choices. The 'Chainsword' entry group acts as a menu which lists out the possible things that can be taken in the chainsword slot (Including the chainsword). Ignore the Legends entries for the Power Axe and Power Maul for now, but let's add the Boltgun to this list and remove it from the Laspistol section.

Right click the Chainsword heading and add a new Entry Link.

![image](https://user-images.githubusercontent.com/118828186/203459228-96bf0a04-71f9-439c-b036-af5865e6dacc.png)

It will come up as a <NO TARGET> entry and what you want to do is click the Target dropdown. Find 'Boltgun' and a couple of these should come up. I don't know what the difference is between Shared and Collective for now, so just choose either boltgun option. You've now essentially linked the existing boltgun rule to the a dropdown choice for the Chainsword slot on the Castellan.

![image](https://user-images.githubusercontent.com/118828186/203460030-00b85093-cd84-4771-a1bd-c45dd773363b.png)


If you click the new entry again (or click away from it and click it again so it refreshes), it should be renamed to the Target that you linked. Right click the new Boltgun entry and click 'Constraint'. This will limit this particular option to a single Boltgun for the Chainsword slot if you then change the maximum value on the constraint to '1'.

![image](https://user-images.githubusercontent.com/118828186/203460237-6dd95121-abd0-411e-a613-b146e5ff2eda.png)

Conversely, on the Laspistol entry group, find the original Boltgun entry and delete it.

![image](https://user-images.githubusercontent.com/118828186/203460329-a700304b-5bf2-48d7-855e-c047c1247bad.png)

Also delete the Field Commander entry as this is no longer relevant.

### Updating the Senior Officer ability:
Let's rewrite the rules for the Senior Officer rule so that it becomes more up to date.
Right click the Senior Officer Profile and note that this is a shared profile that is used by multiple units. Click 'Follow Link' to see where this referenced rule lies.

![image](https://user-images.githubusercontent.com/118828186/203460718-e31eac51-fe03-41eb-8de7-7aa3d09c1dfa.png)

This should take you to the Shared Profiles section where Senior Officer is. Simply edit the Description/Name boxes on the right and write down new descriptions that fit the new rules. As we know that the Senior Officer rule is exactly the same across multiple units, feel free to just update it for use with other new units.

Next, right click the Cadian Castellan heading and add in a new Info Link. We are going to link in the new Regimental Tactics ability (Splashing orders).

![image](https://user-images.githubusercontent.com/118828186/203461312-1365fc72-225f-4937-8032-86d35d8a3217.png)

On the right, change the link type to Profile (as Regimental Tactics is an Ability Profile like Senior Officer) and look for Regimental Tactics in the dropdown (At the time of writing this I have already added Regimental Tactics in).

Now, we want to add in the 'Commanding Authority' section that new Guard officers have. We are just going to carve out a little row on the battlescribe datasheet for the unit that just shows what orders it knows and how many orders it can give. Right click the Cadian Castellan heading and add in a new Profile, and edit the fields on the right as appropriate.
![image](https://user-images.githubusercontent.com/118828186/203461762-8ca017f3-909a-4231-9428-6ed28d99f68f.png)

You can play around with this some more, but for the sake of this guide, let's just make this usable in Battlescribe for now. Save the library data file and open up the Imperial_Guard_9th_Ed.cat file.

![image](https://user-images.githubusercontent.com/118828186/203462106-942a2e5a-1b8b-4e56-9a41-d0ba6baa7abe.png)

Right click Root Selection Entries and add in a new Entry Link. Link it to the newly made Cadian Castellan

![image](https://user-images.githubusercontent.com/118828186/203462205-8f73b02b-82a6-4abb-bee1-08988f0e7544.png)

Under Categories, add in 'HQ'. You don't need to re-add the keywords you had previously added in as they will be duplicated if you do. By adding in HQ here, you are giving the Castellan a Battlefield role.

Save the file and create a new roster in battlescribe with the 9th ed imperial guard force. You should now be able to see your Castellan where you can equip him with both a boltgun and a bolt pistol if you want.

![image](https://user-images.githubusercontent.com/118828186/203462411-c18f5ecf-2318-40c4-bcda-44f6e82f5361.png)


You can add most of the new units by following this format.