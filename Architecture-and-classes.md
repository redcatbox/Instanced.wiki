# Actors

# Components

## Transforms operations

### UIPProcedureTransformBase

Base abstract class for procedures with transforms operations.
**OperationTransforms** - array of structures with instances ids and transforms to operate with.
**CopyTransforms** - editor callable function to copy existing instances transforms to OperationTransforms, with replacing all it's existing data.

### UIPProcedureTransformAdd

Adds operation transforms to existing instances transforms.
If **OperationTransforms** contains item with **InstanceId** = -1, it will be added to all existing instances transforms.
**bPerInstanceIncremental** - will use instance id to multiply additional transform, so it will be increased per instance.

### UIPProcedureTransformMultiply

Multiplies existing instances transforms with operation transforms.
If **OperationTransforms** contains item with **InstanceId** = -1, all existing instances transforms will be multiplied on it.

### UIPProcedureTransformReplace

Replaces existing instances transforms with operation transforms.
If **OperationTransforms** contains item with **InstanceId** = -1, all existing instances transforms will be replaced with it.

### UIPProcedureTransformAppend

Appends new transforms from **OperationTransforms** to existing instances transforms. In **OperationTransforms** parameters **InstanceId** are not editable and set automatically.

### UIPProcedureTransformRemove

Removes transform from existing instances transforms by **InstanceId** parameter specified in **OperationTransforms** (**NewTransform** parameter is ignored).