Welcome to the Grasshopper_Toolkit wiki!

When creating new project, add as Alligator dependency in solution>project dependecies. 
This is to make sure proper post build process.

## Creating a new component
The Grasshopper_Toolkit has got two proper BHoM types, which help defining two proper BHoM/Grasshopper Parameters.
![](https://ibb.co/h1WoKQ)
When creating a new component that collects or sets a BHoM object, it is useful to define it as a BHoM Parameter.
![](https://ibb.co/h1WoKQhttps://ibb.co/crVtm)

Benefits are:
1. Performance; this will speed up the Grasshopper action of outputting data of approximately 100 times.
![](https://ibb.co/dffheQ)
2. Automatic casting from BHoM geometry types to grasshopper types. You can input a Grasshopper point into a component that requires a BHoM point, it will implicitly be cast. Works with all geometries.
![](https://ibb.co/e5EQzQ)
3. Automatic preview of BHoM geometries. The display will be a little different from the Grasshopper one.
![](https://ibb.co/edhdKQ)