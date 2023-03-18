# Find Game Grave + Add In Magplant ( Loop )
```lua
while true do
  find_item{ item_id = 1656 }
  Sleep(1000)

  add_magplant{position = "top"}
  Sleep(1000)
end
```

# Retrieve Magplant + Recycle ( Loop )
```lua
while true do
  retrieve_magplant{position = "top"}
  Sleep(1000)

  recycle_item{item_id = 1656, amount = 250 }
  Sleep(1000)
end
```