# MemoryManager
Used to obtain data from DynamicMemory and ConfigData.
## Dependencies 
* yaml
* os
## Methods
### __getittem__
Returns requested data from both DynamicMemory and ConfigData.

Parameters:
* key - id (key from dictionary) of requested item (String)

Usage:
```python
mm = MemoryManager()
item = mm['item_id']
```
# DynamicMemory
Stores temporary data at run time.
Implementation:
```python
 def __init__(self):
        self.data = {}
```

## Dependencies 
* yaml
* os
## Methods
### __getittem__
Returns requested data.

Parameters:
* key - id (key from dictionary) of requested item (String)

Usage:
```python
mm = MemoryManager()
item = mm['item_id']
```
### __setitem__
Updates requested data.

Parameters:
* key - id (key from dictionary) of updated item (String)
* value- value for updated item

Usage:
```python
item = Object()
mm = MemoryManager()
mm['item_id'] = item
```