#Class SceneElement

SceneElement is the mother class of every graphical element in the scene (circles, tube etc...).

## Constructor

```cpp
SceneElement();
```

## Member functions

#### prepare
```cpp
virtual void SceneElement::prepare(float time) = 0;
```
Computes the element position and eventually its images to display.
### show
```cpp
virtual void SceneElement::show() = 0;
```
Displays the element.
