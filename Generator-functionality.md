## Overview

One more thing provided by **InstancedPlugin**, is ability to generate instances with predefined algorithms.
Basically instaces is just an array of transforms, so it is possible to generate some transforms, change them, generate new transforms from previous ones, and so on.
This is done by creating and passing transforms between special operations components, which execute their functions in desired order.

Read detailed information about every operation in [Operation components](https://github.com/redcatbox/Instanced/wiki/Components-classes#operation-components)

## Example of generating instances

For example, place special **IPInstancedHISMActor** in level. By default it contains only scene root and **HierarchicalInstancedStaticMeshComponent** (HISM).
Set static mesh property for HISM, and then add some operations, as childs of this HISM.

![flow1](https://raw.githubusercontent.com/redcatbox/Instanced/pictures/flow1.jpg)

Then you need to adjust order of operations and their parameters.

In this example:

**IPOperationTransformMultiply** created to multiply transforms, but in this case its just creating first initial transfom.

![flow2](https://raw.githubusercontent.com/redcatbox/Instanced/pictures/flow2.jpg)

**IPOperationCircle3D** generates 6 new transforms in circular shape.

![flow3](https://raw.githubusercontent.com/redcatbox/Instanced/pictures/flow3.jpg)

**IPOperationRandomTransform** used to randomize previously created transforms.

![flow4](https://raw.githubusercontent.com/redcatbox/Instanced/pictures/flow4.jpg)

**IPOperationAlignByDirection** will align them in specified direction.

![flow5](https://raw.githubusercontent.com/redcatbox/Instanced/pictures/flow5.jpg)

**IPOperationTransformRemove** will remove one of them just because I want that.

![flow6](https://raw.githubusercontent.com/redcatbox/Instanced/pictures/flow6.jpg)

This is just a little example. There are many variations of how it can be used.
The most interesting one is that you can generate transforms from other transforms, like circular placement inside rectangular shapes, randomized inside spheres.

## Using splines

Also, it is possible to use splines, but for now only **UIPOperationSplinePlacement** working with splines.
Spline component must be a parent for instanced static mesh component, which will be parent for operations components, where one of them must be **UIPOperationSplinePlacement**.

![Spline1.jpg](https://raw.githubusercontent.com/redcatbox/Instanced/pictures/Spline1.jpg)

## Procedural buildings

Additionally, you may ask - is it possible to generate some procedural buildings with this system? Well, it depends.

If you need some simple buildings, like below, you can use IPGrid3DActor to generate it.
Just set section mesh, increase instances on Z axis and adjust it's offset.

![procbuild1](https://raw.githubusercontent.com/redcatbox/Instanced/pictures/procbuild1.jpg)

But if you want something really complex, it requires some really complex work.
And in the end in will look like actor with many instanced static mesh components and operations in it.

![procbuild2](https://raw.githubusercontent.com/redcatbox/Instanced/pictures/procbuild2.jpg)

But in general it's not a procedural generation, but more like semi-procedural construction.