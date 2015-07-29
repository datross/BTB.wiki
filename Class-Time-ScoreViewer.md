#Time/ScoreViewer
Those two class have the same behaviour. They inherit of both InterfaceElement and sf::Text.
##Constructor
```cpp
TimeViewer tv(&window);//window is of  type sf::RenderWindow
```
Then, you need to set the font, the color, ... with the sf::Text functions. Be careful, you need to store the font otherwise you will get a segfault quite hard to understand.

##setTime/Score
```cpp
tv.setTime(time); // time is of type sf::Time
```

##show
```cpp
tv.show(view);
```
