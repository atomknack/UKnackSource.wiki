# Attributes:

All attributes in UnityEditor have little effect on the Runtime environment by themselves. While there is a possibility for future additions, all work of attributes are currently located within their property drawers.

The `DisableEditingInPlaymodeAttribute` can be applied to any attribute but only once.

`ValidPropertyAttribute`, `ProvidedPropertyAttribute`, and `MarkNullAsColorAttribute` each have their own drawer with a common parent class called OneOfMarksAttributeDrawer. This means they share certain characteristics. Each has a restriction that only one of them or an attribute that inherits from them can be used in a property. These attributes can only be applied to objects that have `UnityEngine.Object` as their parent. <details><summary>However, if applied to the broad UnityEngine.Object type without any narrowing, the custom picker will not be shown.</summary> There are two reasons for this: firstly, the standard picker is already optimized for pure `UnityEngine.Objects`, and secondly, because of the abundance of objects in the editor, the UI toolkit List struggles to display them all.</details>

## Custom Picker for attributes
Custom Picker button can appear for: `ValidPropertyAttribute`, `ProvidedPropertyAttribute`, and `MarkNullAsColorAttribute`.
![Picker button appearances](https://raw.githubusercontent.com/wiki/atomknack/UKnackSource/Attributes/PickerButtons2Scaled400.png)
1. If there are suitable picker types then there won't be picker button shown. 
For example, this can happen if attribute used on Unity Engine. Object property without any subtypes or filters

2. If there is only one picker type available for a property, then in the leftmost part of property will be shown grey button.

3. Because button is usually partially transparent it can appear with slightly different color depending of attribute state.

4. If there are multiply picker types available, then in the bottom part of the picker button small yellow line will appear.
Left click on picker button always opens first type of picker options. 
Right click access them all and open the pop-up picker menu.

5. Even that appearance of the button can slightly change yellow line will be shown anyway if there are multiple picker types.