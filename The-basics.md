On this page, i will show you how to create the base of the car on **Unity**.  
At the end, you will have a simple working car, that can be splited with animated wheels.  
  
**Note: Don't forget to save your work regularly.**  

# Setting up the new car

For each car i make, i create a new directory on `/Assets/` and import/create everything that the car need on this directory. It's easier to know witch asset i need to export to an AssetBundle  (archive containing the car assets used by the plugin).  
  
First of all, import all the car mesh you need to Unity.  
If unity don't enconter any problem to read it, it should work well in Distance (i usualy use .obj or .fbx).  
  
Clone the **Base Scene** (to your new car directory) in order to have a clean scene to start to work.  

**Note: If the scene looks realy dark with weird colors, it mean light bake is not enabled, open the Lighting window, and check the auto build checkbox at the bottom of the Scene tab.**  
  
In the hierarchy of the scene, you must have these GameObject.   
![Scene herarchy](http://image.noelshack.com/fichiers/2018/51/5/1545430076-scene.png)  
Just don't remove them, they are usefull for you to work.  

**Create a new Gameobject**, and give it the name of your car.  
It's the root of your car, everything that you add to the car needs to be a **child **of this Gameobject.  
Make sure that it is placed at **(0,0,0)** without orientation and scale.  
![Root inspector](http://image.noelshack.com/fichiers/2018/51/5/1545430433-carinspector.png)  
  
**Node: Never move this Gameobject, it must stay at the same place, or your car will be misplaced in game.**  

# Add the central mesh 

The central part of the car must be on a **Skinned mesh renderer**.  
If your mesh is not skinned, don't worry, the plugin can automaticaly add a fake skin for you.  

If your mesh is skinned, just add it as a child of your root game object.  
You must have 2 new Gameobject, one for the skinned mesh renderer, and an other for the armature/skin, that can have more child objects (for bones).   
![Skinned mesh](http://image.noelshack.com/fichiers/2018/51/5/1545431185-skinnedmesh.png)  
The skinned mesh must reference the Root Bone of the armature.  
If you want to manualy move or scale the position of the car on the scene do it on the Root Bone.  
  
If your mesh is not skinned, add a new Gameobject (i name it **Body**), and add a new Skinned Mesh Renderer component on it.  
On the inspector of the Skinned Mesh Renderer, put the mesh of the central part of your car.  
For the Root Bone, use his own GameObject (Body). With that, you can move the render of this part by simply changing his transform.  
On this step, the Delorean look like that, it don't have any doors nor wheels.  
![Delorean Body](http://image.noelshack.com/fichiers/2018/51/5/1545431775-delorean-body.png)  

You are free to add some others part on your car (as child of the root Gameobject or the Body).  
For the wheels, just move to the next part.  
  
**Note: Your car must have only one skinned mesh renderer, but you can add as many mesh renderer you want.**

# Wheels

If your car mesh have attached wheels, you still need to create the Wheels Gameobject and place them correctly.  
**The renderer of the wheels is optional**.  
For the wheels, you need to create 4 Gameobject, as child of your root car object.  
You must name them and place them exactly like shown on the Base Scene Object. (space word order and case is optional)
- **Front Left Wheel**: at position `x=-0.8 y=0.32 z=1.35`
- **Front Right Wheel**: at position `x=0.8 y=0.32 z=1.35`
- **Back Left Wheel**: at position `x=-0.8 y=0.32 z=-1.4`
- **Back Right Wheel**: at position `x=0.8 y=0.32 z=-1.4`

**Theses Gameobjects must have a scale of 1 and don't have rotation.**  

The wheel can have a multipart renderer. One that rotate, the tire, and others that are static, but move with the suspensions.  
For the tire, you must add a child Gameobject on the wheel, and name it `Tire`.  
On this tire object, add your tire mesh (**the mesh filter and renderer must be on the tire Gameobject, not as a child**).
If you want to add an other object on the wheel, just add it as child of the wheel (don't name it Tire, as it would create conflicts).  
You can move, rotate and scale the tire (and others static objects) to be placed like you wants. But don't move the Wheel object.  

The wheel hierarchy must look like that.  
![Tire](http://image.noelshack.com/fichiers/2018/51/6/1545433436-tire.png)

# Materials

The materials on the (skinned) meshs renderers are replaced by customs and specifics materials on Distance that support spliting, appear effect and reflexions.  
Use a standard material on your car, and only set the **albedo (diffuse), emissive and normal map** texture. All the others properties are not exported to the new material.  
If your texture or UV are reversed, don't use the Tiling and Offset property, open the textures on a drawing tool (like Gimp) and flip it manualy.  
If you want to have more customization on the materials, follow the [advanced materials](https://github.com/larnin/CustomCar/wiki/Advanced-features#materials) page.  
  
  
At this point, you must have a complete car, with a central part that is supported by a Skinned mesh, 4 wheels, and some optionnal Gameobject with a Mesh renderer.  
![Full car](http://image.noelshack.com/fichiers/2018/51/6/1545433660-full-car.png)
  
If you want to add more customization and effect on your car (like animations or boost effect), follow the [Advanced features](https://github.com/larnin/CustomCar/wiki/Advanced-features) pages.