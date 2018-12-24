On this page, i will show you how to setup your environement to be able to create your own cars.  

# Unity

Spectrum allows to load custom ressources into distance by using Unity **Asset Bundle**.  
In order to make them works properly, the bundle need to be created with exactly the same version of Unity than Distance use.  
Distance is made on **Unity 5.5.5**, you can download this version on the [Unity archives](https://unity3d.com/fr/get-unity/download/archive).  
There are no difference between free and professional licence on that point, you can use the free one without any problem.  
  
After installing Unity (and setting up accounts if you don't already have one), create a new empty projet and open it.  
Download the [tools unitypackage](https://github.com/larnin/CustomCar/raw/master/Unity/Tools.unitypackage) and import it in unity.  
Now you have a new `/Tools/` folder in your Asset directory and a new Scene named `BaseScene`.  
If you open the BaseScene, you will find  something like that.  
  
![Base Scene](http://image.noelshack.com/fichiers/2018/51/5/1545425755-basescene.png)  

## The base Scene

The base Scene contains only some simple primitives.  
- The top surface of the white cube is the ground level.  
- The blue square and transparent cube show you the size of the refractor.  If your car is a lot bigger than that, it will completely hide the view, or if it's too small, the collisions will not match with your model.
- The forward arrow mark the direction in witch the car must face.
- The 4 wheels texts indicate where the wheels must be positionned. We will see that in details in the next page.
  
The tools package also contains a small script that allows you to export your cars Asset Bundle.  
It's accessible on the top menu bar : `Assets -> Build AssetBundles  
We will see how it works on the [Export](https://github.com/larnin/CustomCar/wiki/Exporting-AssetBundle).  

# Distance

In order to add your own car in distance, you will need to install the *Custom Cars* plugin.

## Spectrum

*Spectrum* is an unofficial modding API made by *Ciastex* that allows to import plugin on Distance.

- Download the latest Spectrum release zip from [here](https://github.com/Ciastex/Spectrum/releases/latest) (not the source code).
- Extract the zip and copy the contents to your Distance instalation directory (`/Steam/steamapps/common/Distance/Distance_Data/`).
    - The zip will contain a `/Spectrum/` folder and a `/Managed/` folder.
- Make sure to merge `/Managed/` with `/Distance/Distance_Data/Managed/`
    - Also make sure to put `/Spectrum/` inside `/Distance/Distance_Data/`
- Patch the game with Prism by using `/Distance/Distance_Data/Managed/install_windows.bat` (or the linux equivalent).
    - If you have a console with succes stuff, it's good :)

You can follow [this install guide](https://gist.github.com/TntMatthew/54ab92d326cbdeee35fc91acf092e283) if you have difficulty installing Spectrum.

## Custom Cars

- Download the [latest release](https://github.com/larnin/CustomCar/releases/latest) of the plugin.
- Extract it to `/Distance/Distance_Data/Spectrum/Plugins/` in it's own new folder.
    - The full path to the main plugin dll file should look something like `/Distance/Distance_Data/Spectrum/Plugins/CustomCar/CustomCar.plugin.dll` with other files in this directory as well.
- If you can select the new cars on the garage, everything is ok :)

Now you are ready and have everything you need to make your own cars.