## Template Summary

This template allows you to easily create new MethodCall components. A MethodCall component is a generic component that can expose any method exposed in the list offered in its menu. here's an example of the CreateBHoM component that implement the MethodCall template:

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Grasshopper_Toolkit/GH_MethodComponent.png)

As you can see, the component start in a generic form without input or output. The user then select the method he wants to use from the component's menu and the components that update itself to match that method. The template itself takes care of most of the complexity involved in that process. The only thing required to create a new MethodCall component is to provide a GetRelevantMethods() function to define the methods that will be exposed. Let's get into the details on how we get to that.

## Creating the menu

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

## Transforming the component

