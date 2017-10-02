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

### FAQs
1. > ***Q:*** My points or geometries are not displayed in the correct position compared to the Grasshopper geometries<br>
How can i solve this?<br>
   ***A:*** This display is a Rhinoceros/Grasshopper issue in rendering geometries.
From the Canvas Toolbar on the right hand side, disable the `Bump Preview` option.<br>
[[https://ibb.co/bV4ook]]<br>
For more info <a href="http://www.grasshopper3d.com/forum/topics/everything-you-need-to-know-about-displaying-in-grasshopper">here</a>
2. > ***Q:*** Component returns a System.Collections.Generic.Dictionary<string,object>.<br>
How do I lookup at the content of that?<br>
   ***A:*** You can use the ViewCustomData component that splits the dictionary into Property Names and Values