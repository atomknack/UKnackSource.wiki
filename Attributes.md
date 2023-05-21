[![Attributes diagram](/atomknack/UKnackSource/wiki/Attributes/AttributesDiagram.png)](/atomknack/UKnackSource/wiki/Attributes/AttributesDiagram.png)

# Attributes:

All UKnack attributes have in most effect in UnityEditor. They act in a way like a contract and therefore have almost no power on the Runtime environment by themselves. While there is a possibility for future additions, all work of attributes are currently located within their property drawers.

The `DisableEditingInPlaymodeAttribute` can be applied to any attribute but only once.

`ValidReferenceAttribute`, `ProvidedComponentAttribute`, and `MarkNullAsColorAttribute` each have their own drawer with a common parent class called OneOfMarksAttributeDrawer. This means they share certain characteristics. Each has a restriction that only one of them or an attribute that inherits from them can be used in a property. These attributes can only be applied to objects that have `UnityEngine.Object` as their parent. <details><summary>However, if applied to the broad UnityEngine.Object type without any narrowing, the custom picker will not be shown.</summary> There are two reasons for this: firstly, the standard picker is already optimized for pure `UnityEngine.Objects`, and secondly, because of the abundance of objects in the editor, the UI toolkit List struggles to display them all.</details>

## Custom Picker for attributes

Custom Picker button can appear for: `ValidReferenceAttribute`, `ProvidedComponentAttribute`, and `MarkNullAsColorAttribute`.

[![Picker button appearances](/atomknack/UKnackSource/wiki/Attributes/PickerButtons2Scaled200.png)](/atomknack/UKnackSource/wiki/Attributes/PickerButtons2Scaled400.png)

1. If there is no suitable selector type or for attribute specific reasons the selector button will not be displayed. If so, the field will just have a monotonous background color.

2. If there is only one picker type available for a property, then in the leftmost part of property will be shown grey button.

3. Because button is usually partially transparent it can appear with slightly different color depending of attribute state.

4. If there are multiply picker types available, then in the bottom part of the picker button small yellow line will appear.
Left click on picker button always opens first type of picker options. 
Right click access them all and open the pop-up picker menu.

5) Although the appearance of the button may change slightly depending on the status of the attribute, the yellow line will always show up if there are multiple types of selectors.