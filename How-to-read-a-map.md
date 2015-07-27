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

*Get the new SceneElementData s which have to appear : 
```cpp
vector<SceneElementData*> new_elements = reader.getNewElements();
```

