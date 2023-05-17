# Attributes:

All attributes in UnityEditor have little effect on the Runtime environment by themselves. While there is a possibility for future additions, all work of attributes are currently located within their property drawers.

The `DisableEditingInPlaymodeAttribute` can be applied to any attribute but only once.

`ValidPropertyAttribute`, `ProvidedPropertyAttribute`, and `MarkNullAsColorAttribute` each have their own drawer with a common parent class called OneOfMarksAttributeDrawer. This means they share certain characteristics. Each has a restriction that only one of them or an attribute that inherits from them can be used in a property. These attributes can only be applied to objects that have `UnityEngine.Object` as their parent. <details><summary>However, if applied to the broad UnityEngine.Object type without any narrowing, the custom picker will not be shown.</summary> There are two reasons for this: firstly, the standard picker is already optimized for pure `UnityEngine.Objects`, and secondly, because of the abundance of objects in the editor, the UI toolkit List struggles to display them all.</details>