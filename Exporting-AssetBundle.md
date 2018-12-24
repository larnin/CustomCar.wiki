If you have a followed [The Basics](https://github.com/larnin/CustomCar/wiki/The-basics) tutorial, you must have a complet car that is ready to export.  

# Export

To export your car, you must create a **prefab **of it. It's realy simple, you just need to drag and drop it from the scene hierarchy to the Asset folder you want to save it.  
If you change something on the car on the scene after you have created a prefab, don't forget to save it to the prefab by using the Apply button at the to of the inspector when a Gameobject of the car is selected, or your change will not be exported.  
  
Now you need to mark all the asset you used to create the car (mesh, prefab, texture, materials, animations ...) to the **Asset bundle**.  
Just select all the assets you want to export and use the assetBundle buttons at the bottom of the inspector.  
![Asset bundle](http://image.noelshack.com/fichiers/2018/51/6/1545480758-bundle.png)  
  
**Note: Don't mark a scene or the exporter will not be able to export the package.**  
  
To be correctly readen by the game, an AssetBundle must contains **only one prefab** (the car).  
If you want to create more than one car, just mark the part that is used for the other car on an other bundle name.  
If you have some parts (mesh, materials ...) that is used on more than one bundle, you must duplicate the asset, and fix the reference. The game don't support assets that are on differents bundle.  
  
When you have marked all the assets, the bundles are ready to export.  
Go on the top menu bar and click on `Assets/Build AssetBundles`.  
A popup with a progress bar is shown, if there are an error on the process, you will have some information in the **console**.  

The builded AssetBundle can be found on the `/Assets/AssetsBundle` folder.  
![Exported Bundles](http://image.noelshack.com/fichiers/2018/51/6/1545487298-exportedbundles.png)   
On this folder, you have 4 files for each bundle created, and 4 "AssetBundles" files.  
Ignore the .meta files, it's specific to an unity project, it's not usefull for us.  
The `AssetBundles.manifest` is a resume for all the exported bundle.  
The `.manifest` file is a resume of what it was exported on this bundle, you can open it with notepad or a text editor to see if you have exported everything you wanted. If the manifest shows a dependency on an other bundle, your car can not works.  
**The file without extension** is the exported bundle, it's what you need to clone to the game directory.  
Clone this file to the `/Assets/` directory of the plugin.  
**Note: The name of this file is used to name the car ingame, you can rename it (to add majuscule for exemple).**  
![Imported cars](http://image.noelshack.com/fichiers/2018/51/6/1545488053-importedcars.png)  
  
If you have made everything right, you can now found your car in game, on the garage.  
If the plugin detect something wrong on the imported car, you will have a popup on the Main menu.  
  
**Congratulation, you managed to create and import your own car in distance :)**