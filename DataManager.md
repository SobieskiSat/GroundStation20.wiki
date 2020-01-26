# MemoryManager
Used to obtain data from DynamicMemory and ConfigData.
## Dependencies 
* yaml
* os
## Methods
### __getittem__
Returns requested data from both DynamicMemory and ConfigData.

Parameters:
* key - id (key from dictionary) of requested item [String]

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
* time

## Methods
### __getittem__
Returns requested data.

Parameters:
* key - id (key from dictionary) of requested item [String]

Usage:
```python
dm = DynamicMemory()
item = dm['item_id']
```
### __setitem__
Updates requested data.

Parameters:
* key - id (key from dictionary) of updated item [String]
* value- value for updated item

Usage:
```python
item = Object()
mm = MemoryManager()
mm['item_id'] = item
```
# ConfigData
Used to obtain and save configuration data with configuration files.

## Dependencies 
* yaml
* os
* time

## Implementation
```python
def __init__(self, file = None, default_file = None):
        self.default_file = default_file
        self.file_dir = file
        self.conf = {}
        self.read_config()
```
Parameters:
* file - path to configuration file [String]
* default_file - path to default configuration file (used if regular configuration file fails) [String]

## Methods
### __getittem__
Returns requested configuration data.

Parameters:
* key - id (key from dictionary) of requested item [String]

Usage:
```python
cd = ConfigurationData()
item = cd['item_id']
```
### __setitem__
Updates requested data and saves it in the configuration file.

Parameters:
* key - id (key from dictionary) of updated item [String]
* value- value for updated item [String / Number]

Usage:
```python
value = 'text'
cd = ConfigurationData()
cd['key'] = value
```

### change_file
Changes configuration file path.

Parameters:
* path- path to new configuration file[String]

Usage:
```python
cd = ConfigurationData('oldFile.yaml')
cd.change_file('newFile.yaml')
```
### Other

| Function | Description |
| --- | --- | 
| write config | saves configuration data to file |
| read_config | loads configuration from file |

# DataManager
Stores revived data and saves it to the file.

## Dependencies 
* yaml
* os
* time

## Implementation
```python
def __init__(self, dir = 'readings/', file_name = 'reading', max = 500):
        self.data = []
        self.max = max
        self.dir = dir
        if not os.path.isdir(dir):
            try:
                os.mkdir(dir)
            except Exception as e:
                print('[DM] mkdir:', e)
        self.file_name = file_name
        self.file = open(self.file_dir, 'a+')
```
Parameters:
* dir - directory to folder where data will be saved [String]
* filename - name for the file where data will be saved (without extension) [String]
* max - maximal number of inputs stored in memory [int]

## Methods
### append
Adds new input to memory and saves it in the file. 
File format is: [timestamp]@[input]. Timestamp is a float unix time.

Parameters:
* value - input [String]

Usage:
```python
dm = DataManager()
dm.append('new_input')
```

### file_dir @property
Returns directory with filename and extension.



