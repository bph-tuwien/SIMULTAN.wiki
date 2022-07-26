**Content**

- [General](#general)
- [Active/Inactive Objects](#activeinactive-objects)

# General

* Use spaces instead of Tabs (4 Spaces)
* Commit unix style line endings

# Version Numbers

Simultan Uses Version numbers with 3 relevant parts of the form `Major.Minor.Patch`

 * Major: Should be increased when major new features are released
 * Minor: Should be increased when non-major features are released
 * Patch: The release contains bugfixes for the previouse version

# Active/Inactive Objects

Simultan Objects are considered active when they are attached to a Project (or to another active object in case of child objects). Active objects can be identified by the fact that the `Factory` property is set and that the Id has a `CalledFromLocation`. Inactive objects may still have an Id, but the global Id has to be Empty.

When creating objects, they always start in inactive state. They should be activated when they get attached to another active object (or a Factory) or when the parent object gets activated. Objects should be deactivated when they get detached from their parent, or when the parent gets deactivated.

It should be possible to construct and associate all objects to each other in inactive state without any errors. It is actually preferred to create as many objects as possible before activating them. Changes only need to be propagated when an object is active, though it is valid to also propagate updates in inactive state as long as the update does not modify other active objects.

All combinations of object construction and activation are valid and should be tested by unittests. For example, all of the following examples should produce the same result:

```
//Create inactive subtree
SimComponent root = new SimComponent(...);
SimComponent child = new SimComponent(...);
root.Components.Add(child);

//Activate subtree
project.Components.Add(root);
```

```
//Create inactive root
SimComponent root = new SimComponent(...);

//Activate root
project.Components.Add(root);

//Add Child
SimComponent child = new SimComponent(...);
root.Components.Add(child);
```

For example, updating the instance parameters of an inactive object on parameter changes is valid (since an Instance of an inactive Component will also be inactive). Updating a referencing parameter is only valid when the referencing parameter is also inactive.