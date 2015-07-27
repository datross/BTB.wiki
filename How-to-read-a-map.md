#How to read a map
##MapReader
* Create a MapReader object.
```cpp
MapData map_data = MapData("my_map.json");
MapReader reader = MapReader(map_data);
```

* Start the song : 
```cpp
reader.startSong();
```

* Get the new SceneElementData s which have to appear : 
```cpp
vector<SceneElementData*> new_elements = reader.getNewElements();
```


##SceneElementData
* Get the type of your element : 
```cpp
string type = element->getType()
```

* Cast toward the specific class data : 
```cpp
circle = dynamic_cast<SceneCircleData*>(element);
```

* You can then get the specific arguments : 
 + SceneCircleData : getRadius, getColor

* You can also get the mother data : 
 + getClickTime
 + getDuration
 + getEmergence
 + getRatio


