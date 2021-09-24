## Base actors classes

### _**AIPBaseGeneratedActor**_

Base _abstract_ class for something that can be generated. Contains simple scene component as root component and **RunGeneration** function that means generation process itself.

### _**AIPBaseInstancedActor**_

Base _abstract_ class for actor that contains instanced static mesh components and operation components, and generates instances.

### **AIPInstancedActor**

Base **blueprintable** class for actor that contains UInstancedStaticMeshComponent or UHierarchicalInstancedStaticMeshComponent and operations inherited from UIPOperationComponent.

![InstancedActorDetails1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/InstancedActorDetails1.jpg)

Should be used in any case when you want to create your own generated actor in separate blueprint or in level.
Basically you can place it in level, add any instanced mesh component to it, add some operation components to instanced mesh component, press RunGeneration button and it will generate something for you.

### **AIPInstancedHISMActor**

The same as AIPInstancedActor, but already contains one UHierarchicalInstancedStaticMeshComponent.

## Predefined actors

**AIPTransformsArrayActor**. Actor that contains array of transforms and generates instances from it.

![TransfArrayActor1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/TransfArrayActor1.jpg)


**AIPArc3DActor**. Generates instances in arc shape by 3 points.

![ArcActor1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/ArcActor1.jpg)


**AIPCircle3DActor**. Generates instances in circle shape.

![CircleActor1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/CircleActor1.jpg)


**AIPGrid3DActor**. Generates instances in grid.

![GridActor1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/GridActor1.jpg)


**AIPGrid3DHexagonalActor**. Generates instances in hexagonal grid.

![HexGridActor1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/HexGridActor1.jpg)


**AIPRectangle3DActor**. Generates instances in rectangle shape.

![RectangleActor1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/RectangleActor1.jpg)


**AIPSpiralActor**. Generates instances in spiral shape.

![SpiralActor1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/SpiralActor1.jpg)


**AIPRandomBoxAlignedActor**. Generates instances randomly in specified box shape.

![RandBoxActor1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/RandBoxActor1.jpg)


**AIPRandomSphereAlignedActor**. Generates instances randomly in specified sphere shape.

![RandSphereActor1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/RandSphereActor1.jpg)


**AIPSplinePlacementActor**. Generates instances along spline.

![SplinePlaceActor1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/SplinePlaceActor1.jpg)


**AIPSplineMeshActor**. Actor that generates spline meshes along specified spline.

![SplineMeshActor1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/SplineMeshActor1.jpg)


**AIPSplineMeshGradientActor**. The same as AIPSplineMeshActor, but can generate gradient values along spline.

![SplineMeshGradActor1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/SplineMeshGradActor1.jpg)