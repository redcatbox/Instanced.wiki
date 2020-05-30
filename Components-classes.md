## Operation components

Operation components used to generate instances by desired algorithms.
Basically instances is just an array of transforms, so we can generate desired transforms or change them.
For example, place instances by circle shape, align their positions by line trace, randomize transformations and so on.

Base class that works with operation components is [AIPInstancedActor](https://github.com/redcatbox/Instanced/wiki/Actors-classes#aipinstancedactor).

There are few specializations of existing operations:
- to generate transforms by geometrical shapes, splines or random values;
- to change them by randomization or manually;
- to append, replace or remove transforms;
- to align locations with traces.

Operation components must be added as child components to InstancedStaticMeshComponent (ISM) or it's sub-classes. Operation added to any ISM will be executed only for this ISM. There is no ability to execute the same operation for more than one ISM. But, below you will find operation that allows you to distribute only specified amount of transforms for current ISM, so it kinda simulates multiple execution.

Every operation have **bEnabled** flag, which specifies is this operation should be processed or ignored.

Every operation have **ExecutionOrder** parameter, which specifies this operation order in execution chain, so every operation must have unique execution order value. Execution will sort operations by their order parameter, and execute one by one.

Every operation have one "operation" function that will be called during execution. This function will take and return array of generated or changed transforms. So, generation process takes transforms from one operation and passes them to another, until proceed through all operations. Final array of transforms will be applied to ISM and create instances.

Additionally, every operation have **InstancesNum** parameter that can be used in operation algorithm. But it depends on operation. For example, UIPOperationGrid3D, instead of **InstancesNum** uses integer vector **InstancesNum3D**, to specify number of instances per axis.

See operations example in [Generator functionality](https://github.com/redcatbox/Instanced/wiki/Generator-functionality)

## Base components classes

### **UIPOperationComponent**

Base **blueprintable** class for operation component.

- InstancesNum. Number of instances to create.
- bEnabled. Process this operation or not.
- ExecutionOrder. Order in operations execution chain.
- BlueprintOperation. Operation function to override in blueprint.

### **UIPOperationDynamicComponent**

Base **blueprintable** class for dynamic operation component used during runtime.

- BlueprintOperationDynamic. Operation function to override in blueprint and call during runtime.

## Transforms operations

### _**UIPOperationTransformBase**_

Base _abstract_ class for operations with transforms.
- OperationTransforms - array of structures with instances ids and transforms to operate with.
![OperTransf1.jpg](https://github.com/redcatbox/Instanced/blob/pictures/OperTransf1.jpg)

- CopyTransforms - editor callable function to copy existing instances transforms to OperationTransforms, with replacing all it's existing data.

### **UIPOperationTransformAdd**

Adds operation transforms to existing instances transforms by formula:
- FVector Location = Location1 + Location2;
- FRotator Rotation = Rotation1 + Rotation2;
- FVector Scale = Scale1 + Scale2;

- InstanceId = -1, in OperationTransforms array means that it's transform will be added to all existing instances transforms.
- bPerInstanceIncremental - multiplies additional transform on instance id, so will be increased per instance.

### **UIPOperationTransformMultiply**

Multiplies existing instances transforms with operation transforms. If OperationTransforms contains item with InstanceId = -1, all existing instances transforms will be multiplied on it.

### **UIPOperationTransformReplace**

Replaces existing instances transforms with operation transforms. If OperationTransforms contains item with InstanceId = -1, all existing instances transforms will be replaced with it.

### **UIPOperationTransformAppend**

Appends new transforms from OperationTransforms to existing instances transforms. In OperationTransforms parameters InstanceId are not editable and set automatically.

### **UIPOperationTransformRemove**

Removes transform from existing instances transforms by InstanceId parameter specified in OperationTransforms (NewTransform parameter is ignored).

## Randomization operations

### **UIPOperationRandomTransform**

### **UIPOperationRandomBox**

### **UIPOperationRandomSphere**

## Shape-based operations

### **UIPOperationArc**

### **UIPOperationAlignBase**

### **UIPOperationCircle3D**

### **UIPOperationGrid3D**

### **UIPOperationGrid3DHexagonal**

### **UIPOperationRectangle3D**

### **UIPOperationSpiral**

## Spline-based operations

### **UIPOperationSplinePlacement**

## Trace-based operations

### **UIPOperationAlignByDirection**

### **UIPOperationAlignFromAxis**

### **UIPOperationAlignFromPoint**