**_This feature is new in version 1.5_**

# Overview
You can use custom heads as eggs. So you are not limited to the default blocks and items which are contained in standard minecraft. You can go to a public head database, select a head from there and copy its data to the ostereier plugin. See [[custom heads]] for a conceptional description of this feature.

# Syntax definition
Befor you can use a custom head in your egg definition, you must first declare the head in the **heads.yml** file.  
This file is simply a list of Name/Value pairs. Each line there contains one head. The Syntax of a head definition is as follows:

    <Name>: <Data>

The _Name_ is the internal name of the head as it will be used further in the egg definition. 

The _Data_ is the content of the custom head, as it can be taken from polular custom head databases in the internet. It will be handled as String, so you must put it in quotation marks.

# Import from _Minecraft Heads_
_Mineceaft heads_ is a large database for custom heads. According to their own statements, they have over 40,000 heads in their database. We think you can give them a try:

[https://minecraft-heads.com/](https://minecraft-heads.com/)

The import is very simple: Search the database until you find a head you like, then select this head with a left-mouse-click. You can now see the datail pane of this head. Now scroll down to the field named "value". Use this String as _data_.

Let's have an example. Goto [Minecraft Heads](https://minecraft-heads.com/) and enter "easter egg" in the search box. Then you will see 200+ eggs. Pick a random Easter egg that you like, for example the "Easter Egg (blue)". This lead you to the property page of this egg, in my example [44346-easter-egg-blue](https://minecraft-heads.com/custom-heads/decoration/44346-easter-egg-blue). Scoll down the page until the bottom. 
On the second line from the bottom you will find some data named "value". This is the information you need.

Now open the _heads.yml_ file in the plugin config directory. We will create a new entry there, name it "easter-egg-blue" and attach the data to it:

    "rainbow-dice-all-2s": "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvY2UyNGE2N2ZhYTJhOGVmOGZjYmI2ZGI0MTA1N2RiNTUwNzIwYjg4OTlkYzZjZTU5ZTUwOTI5OGNmZDY0MzgwIn19fQ=="
    "easter-egg-blue" :"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYjE1NGJhNDJkMjgyMmY1NjUzNGU3NTU4Mjc4OTJlNDcxOWRlZWYzMjhhYmI1OTU4NGJlNjk2N2YyNWY0OGNiNCJ9fX0="

**Note**: In our example, we cut off the rest of the line so that it doesn't get too long. The first characters of the string are always the same for all heads.

Now you can got to the [[Eggs]] file and use the head defined there for you eggs.

    demo6:
       material: PLAYER_HEAD
       head: "easter-egg-blue"

Don't forget to link the egg with [[templates]].

