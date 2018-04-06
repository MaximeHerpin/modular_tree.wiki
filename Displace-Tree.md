After the tree generation process, the **displace trunk** operator adds details to the base of the trunk, taking advantage of the high resolution provided by the final visualisation mode.

You can find the operator in the Tools panel, under the tree category.

After clicking on the operator button, parameters will appear:

![bark_disp_1](https://user-images.githubusercontent.com/15239308/38428281-ba633d48-39bb-11e8-912a-acd7dc058216.PNG)

* **height**: Spread of the effect.
* **weight shape**: shape of slope that controls the strength of the displacement.
* **pattern_type**: What type of texture is used to displace the trunk.
  * **Bands**: Wood texture, controlled by an empty object.
  * **Cloud**: Cloud texture.
* **displace strength**: Strength of the effect.


After the operator execution, a displacement modifier is added to the tree object, you can change the parameters in the modifiers tab inside the properties panel.
If The pattern_type was Bands, you can adjust the effect by scaling, translating and rotating the empty object that has been created by the operator.

![trunk_displace modifier](https://user-images.githubusercontent.com/15239308/38428284-bc01dbc8-39bb-11e8-86b5-806f09c2a9d4.PNG)