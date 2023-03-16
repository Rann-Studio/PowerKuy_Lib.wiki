Below is a list of functions included in PowerKuy_Lib, along with a brief description of each function and an example of how to use it:

# add_magplant
This function is used to press the add item button on magplant

```lua
--@function: add_magplant
--@param: {position: string, offset: int}
--@return: no return

--@note:
--position: top, bottom, left, right [required]
--offset: int [optional]

--@example:
add_magplant{
  position = "top",
  offset = 1
}
```


# retrieve_magplant
This function is used to press the retrieve button on magplant

```lua
--@function: retrieve_magplant
--@param: {position: string, offset: int}
--@return: no return

--@note:
--position: top, bottom, left, right [required]
--offset: int [optional]

--@example:
retrieve_magplant{
  position = "top",
  offset = 1
}
```


# find_item
This function is used to find for items and get them

```lua
--@function: find_item
--@param: {item_id: int}
--@return: no return

--@note:
--item_id: id of the item you want to find [required]

--@example:
find_item{
  item_id = 123
}
```


# recycle_item
This function is used to recycle items in backpack

```lua
--@function: recycle_item
--@param: {item_id: int, amount: int}
--@return: no return

--@note:
--item_id: id of the item you want to recycle [required]
--amount: amount of the item you want to recycle [required]

--@example:
find_item{
  item_id = 123,
  amount = 200
}
```


# recycle_all_item
This function is used to recycle all items in backpack

> **Warning**
> Please don't forget to drop all important items

```lua
--@function: recycle_all_item
--@param: no param needed
--@return: no return

--@example:
recycle_all_item()
```

# drop_item
This function is used to drop items in backpack

```lua
--@function: drop_item
--@param: {item_id: int, amount: int}
--@return: no return

--@note:
--item_id: id of the item you want to drop [required]
--amount: amount of the item you want to drop[required]

--@example:
find_item{
  item_id = 123,
  amount = 200
}
```


# drop_all_item
This function is used to drop all items in backpack

```lua
--@function: drop_all_item
--@param: no param needed
--@return: no return

--@example:
drop_all_item()
```

# show_notification
This function is used to display adventure notification and you can edit the icon and sound

```lua
--@function: show_notification
--@param: {icon: path, message: str, sound: path}
--@return: no return

--@note:
--icon: Icon to show in notification [optional] (default: interface/large/adventure.rttex)
--message: Message to show in notification [optional] (default: Hello Growtopians)
--sound: Sound to play when a notification is shown [optional] (default: audio/gong.wav)
--for Windows device, icon and sound path can be found at: %LOCALAPPDATA%/Growtopia (I don't know where files are stored in android 😂 )

--@example:
show_notification{
  icon = "interface/large/adventure.rttex",
  message = "Hello Growtopians"
  sound = "audio/achievement.wav"
}
```