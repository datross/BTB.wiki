#Class tree

- Controller : _Processes the event loop, send the events to Model (which passes them to PlayerSession) ; triggers the update processing of the View._

- Model : _Contains the internal game data._

    * [MapData](https://github.com/datross/BTB/wiki/Class-MapData) : _Contains the raw current map data (read from his Json file)_
    * MapReader : _Throws scene elements to PlayerSession in real time_
    * PlayerSession : _Computes the score_

- View : _Display and play the entire game._

    * GameScene (public : InterfaceElement) : _The game part of the display_
        + [SceneElement](https://github.com/datross/BTB/wiki/Class-SceneElement) : _(Abstract class) Generic graphical object in the scene_
    * Menus... (public : InterfaceElement) : _Menu parts of the display_
        + Button : _Simple button_
    * GameSound : _Sound playing_