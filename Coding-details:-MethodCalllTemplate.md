# Template Summary

This template allows you to easily create new MethodCall components. A MethodCall component is a generic component that can expose any method exposed in the list offered in its menu. here's an example of the CreateBHoM component that implement the MethodCall template:

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Grasshopper_Toolkit/GH_MethodComponent.png)

As you can see, the component start in a generic form without input or output. The user then select the method he wants to use from the component's menu and the components that update itself to match that method. The template itself takes care of most of the complexity involved in that process. The only thing required to create a new MethodCall component is to provide a GetRelevantMethods() function to define the methods that will be exposed. Let's get into the details on how we get to that.

# Creating the menu

In term of filling the menu itself, nothing very complicated here. We get the method tree from the GetRelevantMethods() provided by the component implementing the template. This is a tree, not a list so the final component has control over the way the methods are organised. This template provides helper to create that tree though. We'll talk about that in the next section.

```
protected override void AppendAdditionalComponentMenuItems(ToolStripDropDown menu)
{
	base.AppendAdditionalComponentMenuItems(menu);

	if (m_Method == null)
	{
		Tree<MethodBase> methods = GetRelevantMethods();
		AppendMethodTreeToMenu(methods, menu);
		AppendSearchMenu(methods, menu);
	} 
}
```

`AppendAdditionalComponentMenuItems(ToolStripDropDown menu)` is provided by Grasshopper so we just need to override it. As you can see once, we have the tree of methods, we use it to create both the drop-down menu and the search box.

The creation of the drop-down menu is straight-forward WindowForm menu creation from a tree structure so the code should be self-explanatory. One thing to note though is that we are storing the link between the menu items (ToolStripMenyItem) and the methods (MethodBase) in this dictionary:

```protected Dictionary<ToolStripMenuItem, MethodBase> m_MethodLinks = new Dictionary<ToolStripMenuItem, MethodBase>();```

For those unused to it, notice that `MethodBase` is a class definition from `System.Reflection`. If you don't know about reflection in C#, it's probably best you do a bit of reading on that first.

Same thing for the search section. We first filter the list of method using the content of the search input (note that spaces are used as separator for multi-words search). We then add the remaining method to the menu below the search. As for the drop-down menu, we store the link between the menu items and the methods in `m_MethodLinks`.

# Transforming the component

The transformation appends when a menu item is clicked:

```
protected void Item_Click(object sender, EventArgs e)
{
	ToolStripMenuItem item = (ToolStripMenuItem)sender;
	if (!m_MethodLinks.ContainsKey(item))
		return;

	m_Method = m_MethodLinks[item];
	if (m_Method == null)
		return;

	this.NickName = m_Method.IsConstructor ? m_Method.DeclaringType.Name : m_Method.Name;

	List<ParameterInfo> inputs = m_Method.GetParameters().ToList();
	Type output = m_Method.IsConstructor ? m_Method.DeclaringType : ((MethodInfo)m_Method).ReturnType;
	ComputerDaGets(inputs);
	UpdateInputs(inputs, output);
}
```

The code is pretty straightforward:
- Recover the method from the menu item and the dictionary `m_MethodLinks`
- Define the nickname of the component: if the method is a constructor, use the returned type, otherwise use the method name.
- Compute the methods that will recover the inputs from Grasshopper (using DA.GetData or DA.getDataList from GH).
- Create the inputs themselves (and the single output obviously).

The last two points are worth exploring further.

### Creating the DAGet methods

In order to create those methods, we will use two template methods, one for the object data and one for the list data:

```
public static T GetData<T>(IGH_DataAccess DA, int index)
{
	IGH_Goo goo = null;
	DA.GetData(index, ref goo);
	return ConvertGoo<T>(goo);
}

/*************************************/

public static List<T> GetDataList<T>(IGH_DataAccess DA, int index)
{
	List<IGH_Goo> goo = new List<IGH_Goo>();
	DA.GetDataList<IGH_Goo>(index, goo);
	return goo.Select(x => ConvertGoo<T>(x)).ToList();
}
```

Those two are just boiler plate around the DA.GetData methods provided by Grasshopper. They take care of unwrapping the data from its GH container and convert it if necessary (i.e. Rhino.Geometry to BHoM.Geometry).

So for each input (i.e. parameter of the function selected by the user), we apply the same logic:
- Define if the object is a list or a single object so we know if we need to use GetData<T> or GetDataList<T>
- Create an instance of the generic GetData[List]<T> by setting T t othe type of that input.
- Storing that instance into `protected List<MethodInfo> m_DaGets = new List<MethodInfo>()`

### Create the component's inputs

This part is taken of by the method `UpdateInputs(List<ParameterInfo> inputs, Type output)`. The code in that method is a bit lengthy so we'll just summarize it here:

- For each input
  - Get the object type (if a list, get the type of object stored by the list)
  - Register the input parameter with Grasshopper (we'll talk more about that in the next section)
  - Define the access type (list or object)
  - Update the description Grasshopper provides when the mouse is over the input.
- Register the output parameter with Grasshopper
- Ask Grasshopper to refresh the component

### Register an input parameter with Grasshopper

