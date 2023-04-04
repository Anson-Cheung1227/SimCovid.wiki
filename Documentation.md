Welcome to SimCovid Documentation!

You will find all the documentation for classes! The Project is split into 4 assemblies, 

* [Assembly-Csharp](https://github.com/Anson-Cheung1227/SimCovid/wiki/Documentation#assembly-csharp)
* [Core](https://github.com/Anson-Cheung1227/SimCovid/wiki/Documentation#core)
* [SimCovidAPI](https://github.com/Anson-Cheung1227/SimCovid/wiki/Documentation#simcovidapi)
* [UI](https://github.com/Anson-Cheung1227/SimCovid/wiki/Documentation#ui)

# Assembly-Csharp

### ModLoader
```cs
public class ModLoader : MonoBehaviour
```
For loading mods

Location: ModLoader.cs

### [Deprecated] Time
```cs
public class Time
```
[Deprecated] Represents a time

Location: TimeModule.cs

### [Deprecated] Date
```cs
public class Date
```
[Deprecated] Represents a date

Location: TimeModule.cs

# Core

### _BootLoader
```cs
public class _BootLoader : MonoBehaviour
```
Loads GameManager at the start of the application

Location: _BootLoader.cs

### Airport
```cs
public class Airport
```
Represent an airport

Location: Airport.cs

### AirportSO
```cs
[CreateAssetMenu(fileName = "New Airport", menuName = "Scriptable Objects/Airport")]
public class AirportSO : ScriptableObject
```
ScriptableObject represents an airport

Location: AirportSO.cs

### AllStatesManager
```cs
public class AllStatesManager : MonoBehaviour
```
Handles all the states

Location: AllStatesManager.cs

### CameraController
```cs
public class CameraController : MonoBehaviour 
```
Handles Camera movement

Location: CameraController.cs

### CoreGameSO
```cs
[CreateAssetMenu(fileName = "New Core Game", menuName = "Scriptable Objects/CoreGameSO")]
public class CoreGameSO : ScriptableObject 
```
ScriptableObject for the resources needed for a scenario

Location: CoreGameSO.cs

### DataManager
```cs
public class DataManager : MonoBehaviour 
```
Manages data for a scenario

Location: DataManager.cs

### [Work in Progress] DeathGeneration
```cs
public class DeathGeneration : MonoBehaviour
```
Generate death cases

Location: DeathGeneration.cs

### DataManager
```cs
public class DataManager : MonoBehaviour 
```
Manages data for the game

Location: DataManager.cs

# SimCovidAPI
# UI
