#Class SceneElement

SceneElement is the mother class of every graphical element in the scene (circles, tube etc...).

## Constructor

```cpp
SceneElement();
```

## Member functions

### `virtual void SceneElement::prepare(float time) = 0;`
Lets the element compute his position and eventually his images to display.
### `virtual void SceneElement::show() = 0;`
Displays the element.
