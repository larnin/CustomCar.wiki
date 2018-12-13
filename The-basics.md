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