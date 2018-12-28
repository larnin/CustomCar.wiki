If you have a followed [The Basics](https://github.com/larnin/CustomCar/wiki/The-basics) tutorial, you should have a complete car that is ready to export.  

# Export

To export your car, you must create a **prefab** of it. It's really simple, you just need to drag and drop it from the scene hierarchy to the Asset folder you want to save it in.  
If you change something on the car or the scene after you have created a prefab, don't forget to save it to the prefab by using the Apply button at the top of the inspector when a GameObject of the car is selected, or your change will not be exported.  
  
Now you need to mark all the assets you used to create the car (mesh, prefab, texture, materials, animations, etc.) to the **Asset bundle**.  
Just select all the assets you want to export and use the AssetBundle buttons at the bottom of the inspector.  
![Asset bundle](http://image.noelshack.com/fichiers/2018/51/6/1545480758-bundle.png)  
  
**Note: Don't mark a scene or the exporter will not be able to export the package.**  
  
To be correctly read by the game, an AssetBundle must contain **only one prefab** (the car).  
If you want to create more than one car, just mark the part that is used for the other car as another bundle name.  
If you have some parts (mesh, materials, etc.) that are used on more than one bundle, you must duplicate the asset, and fix the reference. Custom cars doesn't support assets that are on different bundles.  
  
When you have marked all the assets, the bundles are ready to export.  
Go to the top menu bar and click on `Assets/Build AssetBundles`.  
A popup with a progress bar is shown, if there is an error during the process, you will have some information in the **console**.  

The built AssetBundle can be found in the `/Assets/AssetsBundle` folder.  
![Exported Bundles](http://image.noelshack.com/fichiers/2018/51/6/1545487298-exportedbundles.png)   
In this folder, you have 4 files for each bundle created, and 4 "AssetBundles" files.  
Ignore the .meta files, those are specific to the unity project and are not useful for us.  
The `AssetBundles.manifest` is a resume for all the exported bundles.  
The `.manifest` file is a resume of what was exported in this bundle; you can open it with notepad or a text editor to see if you have exported everything you wanted. If the manifest shows a dependency on another bundle, your car will not work properly.  
**The file without extension** is the exported bundle, it's what you need to clone to the game directory.  
Clone this file to the `/Assets/` directory of the plugin.  
**Note: The name of this file is used to name the car in-game, you can rename it (to add capitalization for example).**  
![Imported cars](http://image.noelshack.com/fichiers/2018/51/6/1545488053-importedcars.png)  
  
If you have made everything correctly, you can now find your car in-game, in the garage.  
If the plugin detects something wrong with the imported car, you will have a popup on the Main menu.  
  
**Congratulation, you managed to create and import your own car in distance :)**