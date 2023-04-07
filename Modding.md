Welcome to SimCovid Modding Page!
# Modding

## Overview

Modding SimCovid requires a basic understanding of C#. However, you don't have to be a good programmer to create mods in SimCovid if you follow the guides. 
Currently, SimCovid only supports modding via C# using SimCovidAPI. We have no plans to support in-game modding in the foreseeable future.

SimCovidAPI.dll is **NOT** released yet as of this writing, however, developers can build the dll files themselves in Unity.

SimCovid application reads the mods from (Build Directory)\SimCovid_Data\Mods\, please see [Folder Structure](https://github.com/Anson-Cheung1227/SimCovid/wiki/Modding#folder-structure) on how to set it up

## Folder structure

SimCovid application reads every folder inside (Build Directory)\SimCovid_Data\Mods\ as a **seperate** mod, every folder in Mods folder should include the following:

* settings.json
* (Mod Name).dll

*Note: the folder name **MUST** be identical as the dll file name
## Tools
Modding SimCovid requires the following tools: 

* Visual Studio 2022 / JetBrains rider (recommended)
* [Unity 2021.3.16f1 LTS](https://unity.com/releases/editor/whats-new/2021.3.16)
* SimCovidAPI.dll 

## Building SimCovidAPI.dll

<ins>1: Cloning the repository</ins>

Get SimCovid using `git clone https://github.com/Anson-Cheung1227/SimCovid`.

<ins>2: Opening the Project with Unity</ins>

Open Unity Hub, navigate to  **Open->Add Project from disk**, select the directory that you've cloned this project to. 

Wait until Unity opens the Project.

Go to **Window->TextMeshPro->Import TMP Essentials Resources**

A prompt should pop up asking which resources you'd like to import, click **All**, and **Import**

Load All scenes

Go to **File->Build Settings**

Select all scenes to build, and make sure _boot has a build number of 0

Go to **(Build Directory)\SimCovid_Data\Managed\** and find **SimCovidAPI.dll**

<ins>3: Creating a mods folder</ins>

Navigate to **(Build Directory)\SimCovid_Data\Mods\**

Create a sub folder of your mod name

## Creating a project

Open the IDE of your choosing, create a new class library under **Dotnet framework**

![image](https://user-images.githubusercontent.com/97768450/229690007-1c61c43f-5d3d-46ef-b294-a1ea789b6d9a.png)

Select your project and click **Add Reference**

![image](https://user-images.githubusercontent.com/97768450/229689965-e7ea9589-4f5d-4610-b4da-337b0ae9ec88.png)

Add the following as a reference: 
* SimCovidAPI.dll ((Build Directory)\SimCovid_Data\Managed\)
* UnityEngine.dll ((Build Directory)\SimCovid_Data\Managed\ or [Unity installation location](https://docs.unity3d.com/2021.3/Documentation/Manual/UsingDLL.html))

*Please refer to the documentation of your IDE if you have issues with the steps above

## Creating your mod

The first step is to add the using directives to your C# file
```cs
using SimCovidAPI;
using UnityEngine;
```
After that, you can create a class that inherits from IMod in SimCovidAPI namespace
```cs
public class ExampleMod : IMod
{
    
}
```
Add a name and description to the mod by implementing the following properties
```cs
public class ExampleMod : IMod
{
    public string Name { get { return "Example Mod"; } }
    public string Description { get { return "Test Mod"; } }
}
```
Finally, you can implement the OnLoadMod() method! This will run once your mod has been loaded (only once). You should set up all the resources you need here.
```cs
public class ExampleMod : IMod
{
    public string Name { get { return "Example Mod"; } }
    public string Description { get { return "Test Mod"; } }
    public void OnLoadMod()
    {
        Debug.Log("Hello from " + Name);
    }
}
```

*Note: any classes that implements IMod **MUST** have a parameterless constructor
```cs
public ExampleMod() { }
```
Then, build your project.

Place your .dll file inside (Build Directory)\SimCovid_Data\Mods\(YourModName)\

## Creating settings.json

SimCovid application will read **settings.json** to obtain information about your mod. The "main" value **MUST** be set to the name of the class that implements IMod.

Navigate to (Build Directory)\SimCovid_Data\Mods\(YourModName)\

Create a file called "**settings.json**"

Edit the file and provide the name of the class that implements IMod using the "**main**" value
```json
{
    "main" : "ExampleMod"
}
```
Lastly, save the file.

Congratulations! You've created your first mod in SimCovid!