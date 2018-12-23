All the steps on this page are optionnal and independent.  
  
- [Jets and trails](https://github.com/larnin/CustomCar/wiki/Advanced-features#jets-boost-and-trails)
- [Materials](https://github.com/larnin/CustomCar/wiki/Advanced-features#materials)
- [Animations](https://github.com/larnin/CustomCar/wiki/Advanced-features#animations)
- [Default colors](https://github.com/larnin/CustomCar/wiki/Advanced-features#default-colors)
- [Color changer](https://github.com/larnin/CustomCar/wiki/Advanced-features#color-changer)
  
On this page, some Gameobject needs more custom property, theses properties all follows the same format.  
- A property is defined on the name of a child Gameobject. Only the name of the property gameobject is important, don't put anything else as component or child of this property gameobject
- The property gameobject name start with a #
- Each values of the property are separated with a ; without space.
- For exemple : `#mat;0;transparentglow`

# Jets and trails

## Jets

The jets are the flame effect that are activated when you use the boost, rotation, drags and wings.  
There are 3 different type of jet :  
- BoostJet : Are only active when the boost key is pressed.
- RotationJet : Are active on grip and when his rotation direction is selected.
- WingsJet : Are active when wings are opened, can be set as rotation jet too.

To place a jet, it realy simple, just add an empty Gameobjet where you want to have your jet, and name it BoostJet, RotationJet or WingJet, depending of the type of jet you want to add.  
The name must contain this word, you can add something else on it, it's not a problem.  
The jet direction follow the green arrow of the Gizmo (when you are in pivot and local mode)  
The global scale of the Gameobject affect the scale of the flame, if one parent have a scale of 2, the flame is going to be bigger.  
![Jets](http://image.noelshack.com/fichiers/2018/51/7/1545574229-jet.png)  
I usualy add a small sphere on this Gameobjet, to know exactly where i place it, and remove it (the sphere) later.  
For each WingJet and RotationJet, you must set the rotation jet input direction, with a property. If not, theses jet will just not works for rotation.  
- `#dir;[x];[y];[z]`
    - [x][y][z] : 3 axis values
or
- `#dir;[direction]`  
    - [direction] : front, back, left, right   
Theses 4 directions have predifined axis values
        - front: x=-1 y=0 z=0
        - back: x=1 y=0 z=0
        - left: x=0 y=1 z=1
        - right: x=0 y=-1 z=1

## Trails

Like jet, trails are empty Gameobject that you name WingTrail and place where you want.  
They don't need anything more, and are not sensible to the Gameobject rotation.  

# Materials

# Animations

# Default colors

# Color changer