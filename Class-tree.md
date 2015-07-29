#Class tree

- Controller : _Processes the event loop, send the events to Model (which passes them to PlayerSession) ; triggers the update processing of the View._

- Model : _Contains the internal game data._

    * [MapData](https://github.com/datross/BTB/wiki/Class-MapData) : _Contains the raw current map data (read from his Json file)_
    * [SceneElementData](https://github.com/datross/BTB/wiki/How-to-read-a-map#sceneelementdata) : _Contains all the data you need to show a scene element_
    * [MapReader] (https://github.com/datross/BTB/wiki/How-to-read-a-map#mapreader) : _Throws scene element data to GameScene in real time. Use this in priority if you want to read a map_
    * PlayerSession : _Computes the score_

- View : _Display and play the entire game._

    * GameScene (public : InterfaceElement) : _The game part of the display_
        + [SceneElement](https://github.com/datross/BTB/wiki/Class-SceneElement) : _(Abstract class) Generic graphical object in the scene_
    * Menus... (public : InterfaceElement) : _Menu parts of the display_
        + Button : _Simple button_
    * GameSound : _Sound playing_
    * [Time/ScoreViewer](https://github.com/datross/BTB/wiki/Class-Time-ScoreViewer) : _Show the time and the score_