All the steps on this page are optionnal and independent.  
  
- [Jets and trails](https://github.com/larnin/CustomCar/wiki/Advanced-features#jets-boost-and-trails)
- [Materials](https://github.com/larnin/CustomCar/wiki/Advanced-features#materials)
- [Animations](https://github.com/larnin/CustomCar/wiki/Advanced-features#animations)
- [Default colors](https://github.com/larnin/CustomCar/wiki/Advanced-features#default-colors)
- [Color changer](https://github.com/larnin/CustomCar/wiki/Advanced-features#color-changer)
  
On this page, some Gameobject needs more custom property, theses properties all follows the same format.  
- A property is defined on the **name of a child Gameobject**. Only the name of the property Gameobject is important, don't put anything else as component or child of this property gameobject
- The property Gameobject name **start with a #**
- Each values of the property **are separated with a ; without space**.
- For exemple : `#mat;0;transparentglow`

# Jets and trails

## Jets

The jets are the flame effect that are activated when you use the boost, rotation, drags and wings.  
There are 3 different type of jet :  
- **BoostJet** : Are only active when the boost key is pressed.
- **RotationJet** : Are active on grip and when his rotation direction is selected.
- **WingsJet** : Are active when wings are opened, can be set as rotation jet too.

To place a jet, it's realy simple, just add an empty Gameobjet where you want to have your jet, and name it BoostJet, RotationJet or WingJet, depending of the type of jet you want to add.  
**The name must contain this word**, you can add something else on it, like `Front rotationJet2`.  
The jet direction follow **the green arrow of the Gizmo**, when you are in pivot and local mode.  
The **global scale** of the Gameobject affect the scale of the flame, if one parent have a scale of 2, the flame is going to be bigger.  
![Jets](http://image.noelshack.com/fichiers/2018/51/7/1545574229-jet.png)  
I usualy add a small sphere on this Gameobjet, to know exactly where i place it, and remove it (the sphere) later.  
For each **WingJet and RotationJet**, you must set the rotation jet input direction, with a property. If not, theses jet will just not works for rotation.  
- `#dir;[x];[y];[z]`
    - **[x][y][z]** : 3 axis values
or
- `#dir;[direction]`  
    - **[direction]** : front, back, left, right   
Theses 4 directions have predifined axis values
        - **front**: x=-1 y=0 z=0
        - **back**: x=1 y=0 z=0
        - **left**: x=0 y=1 z=1
        - **right**: x=0 y=-1 z=1

## Trails

Like jet, trails are empty Gameobject that you name `WingTrail` and place where you want.  
They don't need anything more, and are not sensible to the Gameobject rotation.  
WingTrails are only active when the wings are open.

# Materials

On each renderer, you can customize the materials that are used in Distance, and import custom uniform values.

## Material type

To set the material type, you can add a property as child of each renderer.  
`#mat;[matindex];[matname]`
- **[matindex]**: The index of the material on this renderer. The first material have an index of 0.
- **[matname]**: The name of the new material in Distance  
carpaint, carwindow, wheel, carpaintbump, interceptor, transparentglow, donotreplace

Each material have different effect in game.
- **carpaint**: Only support Diffuse texture, have car dent, spliting and appear effect.
- **carwindow**: Only support Emissive and Normal map texture, have car dent, spliting and appear effect.
- **wheel**: Support Diffuse, Emissive and Normal map texture, have spliting and appear effect.
- **carpaintbump**: Support Diffuse and Normal map, have car dent, spliting and appear effect.
- **interceptor**: Special material that is used on the interceptor, support Diffuse, Emissive and Normal map, have car dent, spliting and appear effect. (I never played that car, i'm not sure if this material have theses effect, but must have it).
- **transparentglow**: Transparent material (used on the skeleton car), support Normal map and Emissive texture, have spliting and appear effect.
- **donotreplace**: Use the material you have set, **it doesn't support split, dent or appear effect**.

## Material uniforms

If you know what you are doing, you can export custom uniform from your material, to the Distance material you have set with the previous property.  
For each uniform, you must add one property on your Gameobject.
`#export;[matindex];[type];[fromName/ID];[toName/ID]`
- **[matindex]**: The index of the material on this renderer. The first material have an index of 0.
- **[type]**: The type of the uniform that you want to export  
Color, ColorArray, Float, FloatArray, Int, Matrix, MatrixArray, Texture, Vector, VectorArray
- **[fromName/ID]**: The name or ID of the uniform you want to export.
- **[toName/ID]**: The name or ID of the uniform on the Distance material where you want to set it.
  
I will not help you to find what uniform does what on Distance materials, use this uniform exporter only if you know what you do.

# Animations

Distance have some animations on the car for wings, boost and rotation.
All the animations are optional, if your car don't have one animation (for exemple boost), just don't add it.
There are 6 different animations clip, and you must name it exactly like that (**case sensitive**):
- **BaseAnimation**: This animation does nothing, i don't realy know when it is played, but i think it must be here if you add others animations, just add an empty animation, and it will do the works.
- **BoostOpen**: Played when the player start boosting and hold the last frame, until the player stop, and play it backward.
- **JetsOpen**: Same behaviour than BoostOpen when the player use the rotation jets and grip.
- **WingsOpen**: Same behaviour than BoostOpen and JetsOpen, played when the player open the wings.
- **Assemble**: I don't realy know when this one is played, maybe at the start of the campaign, or something like that, some official cars don't have one.
- **Overheat**: Played in loop when the car overheat.

To add animations on the car you need to add an **animation component** (not an animator, an animation) somewhere in the hierarchie of the car, and having all the Gameobjects you want to animate as child (or itself).  
**Note: The wheels can't be animated, the car take the controles of it.**  
On the animation component, add all your animations clip on the Animations list.  
![Animations](http://image.noelshack.com/fichiers/2018/51/7/1545599140-animations.png)  

## Create an animation clip

Animations can be imported, or created in Unity.  
To create an animation clip, right clic on the `Project window -> Create -> Animation`.  
The clip must be marked as **Legacy**, if they are not, they will simply not works.  
To do that, select you animation, and put the inspector to **Debug mode**.  
![Legacy animation](http://image.noelshack.com/fichiers/2018/51/7/1545599427-legacy-animation.png)  
When you have passed all your animation to Legacy, put the inspector back to **Normal **mode, it's easier to use it.  
I have never used imported animation, but i think you must mark them too as legacy.  
  
Add the animations clip on the animation component, and create your animations with the **Animation window**.  
**Note: You must select the Gamecomponent on the scene hierarchy that support the animation component in order to be allowed to change the animation.**  
![Animation](http://image.noelshack.com/fichiers/2018/51/7/1545599735-animation.png)  
  
## Configurate animations

After you have created and set them on the animation component, you must configurate there **blend mode** with property object.  
Animations can have 2 blend mode:  
- **blend**: Positions are interpolated between 2 keyframe, animations are created this way on unity.  
- **additive**: The offset between 2 keyframe is added. Some animations can be imported on this mode.  
It's the default blend mode in distance.  
  
You have multiple ways to configurate blendmode with properties:  
`#blend`: All the animations are set to blend mode.  
`#additive`: All the animations are set to additive mode.  
`#[animationName];blend`: Set this animation to blend mode.  
`#[animationName];additive`: Set this animation to additive mode.

# Default colors

If you don't set the default colors of the car, they will be the same than the refractor (grey, white, blue).  
  
To set your default colors, you must create a new child Gameobject on the car root Gameobject, named `DefaultColor`.  
As child of this Gameobject, you must have 4 property object, one for each color layer.  
`#[colorType];[colorEx]`  
- **[colorType]**: The type of the layer.  
primary, secondary, glow or sparkle
- **[colorEx]**: The hexadecimal code of the color.  
Just search color picker on google, to find a color tool to create hexadecimal code.

# Color changer

You can link the materials of the renders of your car with the color system on the garage.  
On each renderer, you can use this property to set some uniform of the materials to the color changer.  
`#color;[matIndex];[colorType];[uniformName];[multiplier];[alpha]`  
- **[matIndex]**: The index of the material on this renderer. The first material is at the index 0.
- **[colorType]**: The type of the color layer, in the Distance garage  
primary, secondary, glow or sparkle
- **[uniformName]**: The name of the uniform on the material  
color, color2, emitcolor, reflectcolor, speccolor
- **[multiplier]**: How mush effect of the color type is aplyed on the uniform.
- **[alpha]**: Boolean (true/false), that indicate if this color support alpha (if you don't know, just use true)
  
If you use a custom imported material, you must have some specific color uniform in order to have the color changer to works.  
Each **[uniformName]** have a specific name on the material:  
- **color**: _Color
- **color2**: _Color2
- **emitcolor**: _EmitColor
- **reflectcolor**: _ReflectColor
- **speccolor**: _SpecColor