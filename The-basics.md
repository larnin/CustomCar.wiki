On this page, i will show you how to create the base of the car.  
At the end, you will have a simple working car, that can be splited with animated wheels.  

# Setting up the new car

For each car i make, i create a new directory on /Assets/ and import and create everything that the car need on this directory. It's easier to know witch asset i need to export to a bundle.

First of all, import all the car mesh you needs to unity.  
If unity don't have any problem to read it, it must works well on Distance (i usualy use .obj or .fbx).  

Clone the Base scene (on your new car directory) in order to have a clean scene to start to works.  
If the scene look realy dark with weird colors, the light bake is not enabled, open the Lighting window, and check the auto build checkbox at the bottom of the Scene tab. 

In the hierarchy of the scene, you must have theses GameObject.   
![Scene herarchy](http://image.noelshack.com/fichiers/2018/51/5/1545430076-scene.png)  
Just don't remove them, they are usefull for you to works.  

Create a new Gameobject, and give it the name of your car.  
It's the root of your car, everything that you add to the car need to be a child of this Gameobject.  
Make sure that it placed at (0,0,0) without orientation and scale.  
![Root inspector](http://image.noelshack.com/fichiers/2018/51/5/1545430433-carinspector.png)  
Never move this Gameobject, it must stay at the same place, or your car will be misplaced in game.  

# Add the central mesh 

The central part of the car must be on a skinned mesh renderer.
If your mesh is not skinned, don't worry, the plugin can automaticaly add a fake skin for you.

If your mesh is skinned, just add it as a child of your root game object.
You must have 2 new Gameobject, one for the skinned mesh renderer, and an other for the armature/skin, with more child objects (for bones).   
![Skinned mesh](http://image.noelshack.com/fichiers/2018/51/5/1545431185-skinnedmesh.png)  
The skinned mesh must reference the Root Bone of the armature.  
If you want to manualy move or scale the position of the car on the scene do it on the Root Bone.  
  
If your mesh is not skinned, add a new Gameobject (i name it Body), and add a new Skinned Mesh Renderer component on it.  
On the inspector of the Skinned Mesh Renderer, put the mesh of the central part of your car.  
For the Root Bone, use his own GameObject (Body). With that, if you can move the render of this part by simply changing his transform.  
On this step, the Delorean look like that, it only don't have any doors nor wheels.  
![Delorean Body](http://image.noelshack.com/fichiers/2018/51/5/1545431775-delorean-body.png)

## Car creation
- Base gameobject at (0,0,0) without orientation nor scale (we will name it **Car**).  
  - If the model is a skinned mesh (mesh with armature)  
Add it to that base gameobject, in order to have the skinned mesh component in the child of **Car**  
  - If the model is a simple mesh, add a child gameobject (named **Body**) on the base gameobject and add a skinned mesh component on it.  
Put the mesh on this component, and the **Body** as the rootbone (yes itself)  
- Add 4 gameobject as child of **Car** for the 4 Wheels, you must name them and place them like showed on the base scene. (no scale and rotation)
- If you have a mesh for the Wheels, add it as child, with the name Tire
- The tire can be moved and rescale

## Export
- Create a prefab of the car (or save it if you already made one)
- Put an asset bundle name on the prefab and all the assets you used to create it
- **Don't add a scene on a bundle**
- Use the option Assets/Build AssetBundle
- Bundles are exported at Assets/AssetBundle
- Clone the file with the same name than your asset bundle on the plugin directory /CustomCars/Assets/