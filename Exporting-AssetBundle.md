If you have a followed The Basics tutorial, you must have a complet car that is ready to export.

# Export

To export your car, you must create a prefab of it. It's realy simple, you just need to drag and drop it from the scene hierarchy to the Asset folder you want to save it.  
If you change something on the car on the scene after you have created a prefab if it, don't forget to save it to the prefab, by using the Apply button at the to of the inspector when a Gameobject of the car is selected, or your change will not be exported.  
  
Now you need to mark all the asset you used to create the car (mesh, prefab, texture, materials, animations ...) to the asset bundle.  
Don't mark a scene or the exporter will not be able to export the package.  
Just select all the assets you want to export and use the assetBundle buttons at the bottom of the inspector.  
![Asset bundle](http://image.noelshack.com/fichiers/2018/51/6/1545480758-bundle.png)
  
TO be correctly readen by the game, an AssetBundle must contains only one prefab (the car). If you want to create more than one car, just mark the part that is used for the other car on an other bundle.  
If you have some parts (mesh, materials ...) that is used on more than one bundle, you must duplicate the asset, and fix the reference. The game don't support assets that are on differents bundle.

## Export
- Create a prefab of the car (or save it if you already made one)
- Put an asset bundle name on the prefab and all the assets you used to create it
- **Don't add a scene on a bundle**
- Use the option Assets/Build AssetBundle
- Bundles are exported at Assets/AssetBundle
- Clone the file with the same name than your asset bundle on the plugin directory /CustomCars/Assets/