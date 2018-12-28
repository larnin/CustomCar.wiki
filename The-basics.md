On this page, I will show you how to create the base of the car in **Unity**.  
In the end, you will have a simple working car that supports being split by saws/lasers and has animated wheels.  
  
**Note: Don't forget to save your work regularly.**  

# Setting up the new car

For each car I make, I create a new directory in the `/Assets/` folder and import/create everything that the car needs in this directory. This makes it easier to know which asset I need to export to an AssetBundle (archive containing the car assets used by the plugin).  
  
First of all, import all of the car mesh you need to use in Unity.  
If unity doesn't encounter any problem reading it, then it should work well in Distance (I usually use .obj or .fbx).  
  
Clone the **Base Scene** (to your new car directory) in order to have a clean scene to start to work.  

**Note: If the scene looks really dark with weird colors, it means light bake is not enabled, so open the Lighting window, and check the auto build checkbox at the bottom of the Scene tab to enable it.**  
  
In the hierarchy of the scene, you must have these GameObjects:   
![Scene herarchy](http://image.noelshack.com/fichiers/2018/51/5/1545430076-scene.png)  
You can disable them in order to see what you do, but don't remove them, they allows you to know the size of objets and provides light to the scene.

**Create a new GameObject**, and give it the name of your car.  
This is the root of your car, and everything that you add to the car needs to be a **child** of this GameObject.  
Make sure that it is placed at **(0,0,0)** without orientation and scale.  
![Root inspector](http://image.noelshack.com/fichiers/2018/51/5/1545430433-carinspector.png)  
  
**Note: Never move this GameObject, it must stay at the same place, or your car will be misplaced in the game.**  

# Add the central mesh 

The central part of the car must be on a **Skinned mesh renderer**.  
If your mesh is not skinned, don't worry, the plugin can automatically add a fake skin for you.  

If your mesh is skinned, just add it as a child of your root game object.  
You must have 2 new GameObjects, one for the skinned mesh renderer, and another for the armature/skin that can have more child objects (for bones).   
![Skinned mesh](http://image.noelshack.com/fichiers/2018/51/5/1545431185-skinnedmesh.png)  
The skinned mesh must reference the Root Bone of the armature.  
If you want to manually move or scale the position of the car on the scene do it on the Root Bone.  
  
If your mesh is not skinned, add a new GameObject (I named it **Body**), and add a new Skinned Mesh Renderer component on it.  
On the inspector of the Skinned Mesh Renderer, put the mesh of the central part of your car.  
For the Root Bone, use its own GameObject (Body). With that, you can move the render of this part by simply changing its transform.  
On this step, the Delorean looks like this, with no doors or wheels:  
![Delorean Body](http://image.noelshack.com/fichiers/2018/51/5/1545431775-delorean-body.png)  

You are free to add some others part on your car (as a child of the root GameObject or the Body).  
For the wheels, just move to the next part.  
  
**Note: Your car must have only one skinned mesh renderer, but you can add as many mesh renderer you want.**

# Wheels

If your car mesh has attached wheels, you still need to create the Wheels GameObject and place them correctly.  
**The renderer of the wheels is optional**.  
For the wheels, you need to create 4 GameObjects as children of your root car object.  
You must name them and place them exactly like shown on the Base Scene Object. (space word order and case is optional)
- **Front Left Wheel**: at position `x=-0.8 y=0.32 z=1.35`
- **Front Right Wheel**: at position `x=0.8 y=0.32 z=1.35`
- **Back Left Wheel**: at position `x=-0.8 y=0.32 z=-1.4`
- **Back Right Wheel**: at position `x=0.8 y=0.32 z=-1.4`

**Theses GameObjects must have a scale of 1 and can't have any rotation.**  

The wheel can have a multipart renderer. One that rotates, the tire itself, and others that are static but move with the suspension.  
For the tire, you must add a child GameObject on the wheel, and name it `Tire`.  
On this tire object, add your tire mesh (**the mesh filter and renderer must be on the tire GameObject, not on a child of it**).
If you want to add another object on the wheel, just add it as a child of the wheel (don't name it Tire, as it would create conflicts).  
You can move, rotate, and scale the tire (and other static objects) to be placed as you want, but don't move the Wheel object.  

The wheel hierarchy must look like this:  
![Tire](http://image.noelshack.com/fichiers/2018/51/6/1545433436-tire.png)

# Materials

The materials on the (skinned) mesh renderers are replaced by custom and specific materials in Distance that support saw/laser slicing, appearance effect, and reflections.  
Use a standard material on your car, and only set the **albedo (diffuse), emissive, and normal map** texture. All the other properties are not exported to the new material.  
If your texture or UV are reversed, don't use the Tiling and Offset property, open the textures on a drawing tool (like Gimp) and flip it manually.  
If you want to have more customization of the materials, follow the [advanced materials](https://github.com/larnin/CustomCar/wiki/Advanced-features#materials) page.  
  
  
At this point, you should have a complete car, with a central part that is supported by a Skinned mesh, 4 wheels, and some optional GameObjects with a Mesh Renderer.  
![Full car](http://image.noelshack.com/fichiers/2018/51/6/1545433660-full-car.png)
  
If you want to add more customization and effects on your car (like animations or a boost effect), follow the [Advanced features](https://github.com/larnin/CustomCar/wiki/Advanced-features) pages.