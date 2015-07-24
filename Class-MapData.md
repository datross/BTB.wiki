#Class MapData

* Constructor : 

```cpp
 MapData(string fileName)
```

###How to get data
The attributes _song_ and _sceneData_ are public.

* _song_ (sf::music*) : the only thing you have to do to play it is
```cpp
myMapData.song->play()
``` 
Maybe could be better to use RAII

* _sceneData_ (vector < sceneElementInfo >) : _sceneData_ contains all the time line.
Here is the declaration of the structure sceneElementInfo : 
```cpp
typedef struct sceneElementInfo
{
  double duration; 
  double time;//the moment at which you must click
  std::string type;
  //maybe could be better to add a json object in sceneElementInfo 
  //and let each scene element parse its own Json object. 
  //Could allow much more flexibility about the JSon file.
} sceneElementInfo;
```

