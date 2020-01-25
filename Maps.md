# RocketMap
Main widget for maps. Uses Map class.
## Import
### Dependencies:
* PyQt5
* os
* sys
### Import
```python
import RocketMaps
```
## Methods
Methods Inherited from QWidget

# Map
### Dependencies:
* PyQt5
* os
* sys
### Import
```python
from RocketMaps import Map
```
## Methods
### addPointToPath
Implementation:
```python
def addPointToPath(self, x, y, color):
        comand = 'addPointToPath("{}", "{}", "{}");'.format(x, y, color)
        print(comand)
        self.page().runJavaScript(comand)
```

Parameters:
* x - first coordinate for point (float)
* y - second coordinate for point (float)
* color - color of the point (string, Hex color)

Usage:
```python
addPoint(51, 23, '#123123')
```
### Other
Methods Inherited from QtWebEngineWidgets.QWebEngineView.

| Function | Description |
| --- | --- | 
| write config | saves configuration data to file |
| read_config | loads configuration from file |
