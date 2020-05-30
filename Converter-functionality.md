## Overview

Plugin provides ability to convert static meshes to instances and vice-versa.

Convertation process takes into account static mesh property and level property. So if you select different actors in different levels, converter will group them by levels and then by static meshes they using, and converted actors will use static mesh property of their originals and will be placed in levels where their originals was.

Original actors will be deleted after convertation, and new actors will be selected. Any remained empty groups will be deleted.

New actors will be created with **default** properties, so if originals had some special settings for collision or so, you need to setup it again.

Converter section located on editor's main toolbar:

![ConvertFun_01.jpg](https://github.com/redcatbox/Instanced/blob/pictures/ConvertFun_01.jpg)

### Convert static meshes to instances

Replace selected StaticMeshActors or actors containing StaticMeshComponents with instances.

Selected actors will be converted into IPTransformsArrayActor. This actor contains HierarchicalInstancedStaticMeshComponent that stores instances, and IPOperationTransformsArray that stores original actors transforms and generates instances from it. 

Converter takes materials from first static mesh in static mesh property group and uses it for all generated instances of this group.

### Convert instances to static meshes

Replace selected instances with static meshes.

This function will process all selected actors, search for InstancedStaticMeshComponent and it's child classes, and convert them into regular static meshes.

Original actors will be deleted after convertation, and new actors will be selected.

New static mesh actors will have the same materials that original instances.

### Check negative scale

Check selected actors and instances for containing negative scale values.

This one will write warning to OutputLog in special format.

#### For static meshes

**map name -> actor name -> component name -> scale value**

`IPELog: Warning: Negative scale value in component:`

`IPELog: Warning: Test_S2 -> SM_Hexagon_105 -> StaticMeshComponent0 -> (X=-2.750 Y=1.000 Z=1.000)`

#### For instances

**map name -> actor name -> component name -> instance id -> scale value**

`IPELog: Warning: Negative scale value in instance:`

`IPELog: Warning: Test_P -> IPTransformsArrayActor1 -> HISMComponent -> 0 -> (X=-0.750 Y=0.750 Z=0.750)`

## Limitations

1. For now, there is no Undo/Redo supported for converter.

2. Static meshes will be converted into special IPTransformsArray actor with HierarchicalInstancedStaticMeshComponent.