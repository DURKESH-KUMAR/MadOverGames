# MadOverGames: Unity Developer Assignment

> Solutions to the MadOverGames Unity Game Developer assignment: an algorithm task, a scrolling menu and an image downloader.

## 1. Zero-sum algorithms (C#)

| Method | Checks for | Approach | Time |
| --- | --- | --- | --- |
| `IsSumTwoZero` | A pair that sums to 0 | HashSet | O(n) |
| `IsSumThreeZero` | A triplet that sums to 0 | Sorting and two pointers | O(n²) |

## 2. Touch scroll menu

A scrolling, animated menu for phone (9:16) and tablet (3:4) screens, supplied as a Unity package.

## 3. Image download system

- Singleton manager with a request queue
- At most 3 downloads at a time, with a 10-second timeout
- Disk cache that expires after 7 days, and an optional memory cache

## Files

- `C#/SumProject/` - pair and triplet console program
- `MadOverGames Unity/Assets/Download Image/Scripts/Core/` - download manager and request
- `MadOverGames Unity/Assets/Download Image/Scripts/UI/WebImage.cs` - component that shows a downloaded image
- `MadOverGames Unity/Assets/Download Image/Scripts/Utils/ImageCache.cs` - memory and disk cache
- `Download Image.unitypackage` - image downloader as an importable package
- The touch scroll menu is the other `.unitypackage` in the main folder

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/MadOverGames.git
cd MadOverGames
```

- **Algorithms:** run `dotnet run` in `C#/SumProject`, or add the files to a C# console project.
- **Unity tasks:** open the `MadOverGames Unity` folder in Unity Hub and open the **Download Image** scene, or import the `.unitypackage` files into your own project.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
