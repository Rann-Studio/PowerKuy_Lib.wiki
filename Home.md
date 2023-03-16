# Welcome to the PowerKuy_Lib wiki!
PowerKuy_Lib is a library project designed to simplify the process of running a Lua executor in the Powerkuy application.\
It is important to note that PowerKuy_Lib is specifically designed to work with Growtopia Creative Private Servers (CPS).

## List Function
Below is a list of functions included in PowerKuy_Lib, along with a brief description of each function and an example of how to use it:

### add_magplant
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


### retrieve_magplant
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

