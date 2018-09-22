### Hierarchy: Orchid.Elements.Selection
**Description:** Methods for selecting elements<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Selection.ElementHasMaterial.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Selection.ElementHasMaterial<br>
_(System.Collections.IList{Autodesk.DB.Document})_<br>
**Description:** Get elements that has material quantities in document, return element grouped by category.<br>
<br>
**Input:** document --> Autodesk.DB.Document<br>
**Output:** Element --> Element<br>
**Output:** Category --> Category<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Selection.ElementByCategory.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Selection.ElementByCategory<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList)_<br>
**Description:** Get all elements by category in document, return element grouped by category.<br>
<br>
**Input:** document --> Autodesk.DB.Document<br>
**Input:** category --> Category<br>
**Output:** Element --> Element<br>
**Output:** Category --> Category<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Selection.ElementByCategoryType.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Selection.ElementByCategoryType<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})_<br>
**Description:** Get all elements by category in document, return element grouped by category and category type.<br>
<br>
**Input:** document --> Autodesk.DB.Document<br>
**Input:** categoryType --> CategoryType<br>
**Output:** Element --> Element<br>
**Output:** Category --> Category<br>
**Output:** CategoryType --> CategoryType<br>
<br>
### Hierarchy: Orchid.Elements.Family
**Description:** FamilyType methods for elements<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Family.GetFamilyDocument.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Family.GetFamilyDocument<br>
_(System.Collections.IList)_<br>
**Description:** Open family document by family <br>
<br>
**Input:** family --> family<br>
**Output:** Document --> Autodesk.DB.Document<br>
<br>
### Hierarchy: Orchid.Elements.FamilyType
**Description:** FamilyType methods for elements<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.FamilyType.GetFamilyDocument.Small.png" border="1" /><br>
**Node:** Orchid.Elements.FamilyType.GetFamilyDocument<br>
_(System.Collections.IList)_<br>
**Description:** Open family document by family type<br>
<br>
**Input:** familyType --> family types<br>
**Output:** Document --> Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.FamilyType.ByFamilyName.Small.png" border="1" /><br>
**Node:** Orchid.Elements.FamilyType.ByFamilyName<br>
_(System.Collections.IList)_<br>
**Description:** Create family type by name <br>
<br>
**Input:** familyName --> The name of the family type<br>
**Output:** FamilyType --> FamilyType<br>
<br>
### Hierarchy: Orchid.Elements.Floor
**Description:** Floor methods for elements<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Floor.SetAreaLoad.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Floor.SetAreaLoad<br>
_(System.Collections.IList,System.Collections.IList,System.Collections.IList)_<br>
**Description:** Set (structural) floor area load<br>
<br>
**Input:** element --> Element(s)<br>
**Input:** value --> Load value<br>
**Input:** areaLoadType --> AreaLoadType<br>
**Output:** value --> Load value<br>
<br>
### Hierarchy: Orchid.Elements.Parameter
**Description:** Methods for parameters<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Parameter.AddProjectParameter.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Parameter.AddProjectParameter<br>
_(System.Collections.IList{System.String},System.String,System.String,System.Boolean,System.Collections.IList{Revit.Elements.Category})_<br>
**Description:** Add (create) project parameter by name. If the parameter exists in the project is the category binding being updated.<br>
<br>
**Input:** parameterName --> The name of the parameter to add<br>
**Input:** type --> Parameter Type<br>
**Input:** group --> Parameter Group<br>
**Input:** instance --> Is instance parameter, otherwise it's a type parameter<br>
**Input:** category --> Category(ies) the parameter applies to, If no category is supplied, all possible categories are selected<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Parameter.AddSharedParameter.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Parameter.AddSharedParameter<br>
_(System.Collections.IList{System.String},System.String,System.String,System.String,System.Boolean,System.Collections.IList{Revit.Elements.Category})_<br>
**Description:** Add (create) shared parameter by name in the project. If the parameter exists in the project is the category binding being updated.<br>
<br>
**Input:** parameterName --> The name of the parameter to add<br>
**Input:** groupName --> Group of the parameter for shared parameters<br>
**Input:** type --> Parameter Type<br>
**Input:** group --> Parameter Group<br>
**Input:** instance --> Is instance parameter, otherwise it's a type parameter<br>
**Input:** category --> Category(ies) the parameter applies to, If no category is supplied, all possible categories are selected<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Parameter.ChangeCategory.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Parameter.ChangeCategory<br>
_(System.Collections.IList{System.String},System.Boolean,System.Collections.IList{Revit.Elements.Category})_<br>
**Description:** Change category binding for parameter by name in the project<br>
<br>
**Input:** parameterName --> The name of the parameter to delete<br>
**Input:** instance --> Is instance parameter, otherwise it's a type parameter<br>
**Input:** category --> Category(ies) to change the parameter binding to<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Parameter.DeleteParameter.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Parameter.DeleteParameter<br>
_(System.Collections.IList{System.String})_<br>
**Description:** Delete parameter by name in the project<br>
<br>
**Input:** parameterName --> The name of the parameter to delete<br>
<br>
### Hierarchy: Orchid.Elements.SystemFamily
**Description:** Methods for system families<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.SystemFamily.SetCompoundLayerMaterial.Small.png" border="1" /><br>
**Node:** Orchid.Elements.SystemFamily.SetCompoundLayerMaterial<br>
_(System.Collections.IList,System.Collections.IList,System.Collections.IList)_<br>
**Description:** Sets the material by index at a specified compound layer in a system<br>
family type that have a compound structure (walls, floors, roofs etc.).<br>
<br>
**Input:** elementType --> The name of the system family type<br>
**Input:** material --> The material (dynamo type)_<br>
**Input:** index --> The index to set<br>
**Output:** ElementType --> FamilyType<br>
<br>
### Hierarchy: Orchid.Elements.Boolean
**Description:** Boolean methods for elements<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Boolean.Flipped.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Boolean.Flipped<br>
_(System.Collections.IList)_<br>
**Description:** Get the element flip condition, output as boolean<br>
<br>
**Input:** element --> List of elements<br>
**Output:** bool --> List of booleans<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Boolean.HandFlipped.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Boolean.HandFlipped<br>
_(System.Collections.IList)_<br>
**Description:** Get the element hand flip condition, output as boolean<br>
<br>
**Input:** element --> List of elements<br>
**Output:** bool --> List of booleans<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Boolean.FaceFlipped.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Boolean.FaceFlipped<br>
_(System.Collections.IList)_<br>
**Description:** Get the element face flip condition, output as boolean<br>
<br>
**Input:** element --> List of elements<br>
**Output:** bool --> List of booleans<br>
<br>
### Hierarchy: Orchid.Elements.Element
**Description:** Methods for elements<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Element.Flipped.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Element.Flipped<br>
_(System.Collections.IList)_<br>
**Description:** Get the element flip condition, output as element<br>
<br>
**Input:** element --> List of elements<br>
**Output:** true --> List of flipped elements<br>
**Output:** false --> List of not flipped elements<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Element.HandFlipped.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Element.HandFlipped<br>
_(System.Collections.IList)_<br>
**Description:** Get the element hand flip condition, output as element<br>
<br>
**Input:** element --> List of elements<br>
**Output:** true --> List of flipped elements<br>
**Output:** false --> List of not flipped elements<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Element.FaceFlipped.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Element.FaceFlipped<br>
_(System.Collections.IList)_<br>
**Description:** Get the element face flip condition, output as element<br>
<br>
**Input:** element --> List of elements<br>
**Output:** true --> List of flipped elements<br>
**Output:** false --> List of not flipped elements<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Element.Delete.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Element.Delete<br>
_(System.Collections.IList)_<br>
**Description:** Delete elements<br>
<br>
**Input:** element --> List of elements<br>
**Output:** watch --> Add a watch node to verify the data processing<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Element.MaterialDensity.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Element.MaterialDensity<br>
_(System.Collections.IList)_<br>
**Description:** Get material density, return physical and thermal values in SI unit (kg/m3)_<br>
<br>
**Input:** material --> List of materials<br>
**Output:** physical --> Physical value<br>
**Output:** thermal --> Thermal value<br>
**Output:** name --> Name as string<br>
<br>
<img src="nodeImg/Orchid.Revit.Elements.Element.SetAnalyticalLocation.Small.png" border="1" /><br>
**Node:** Orchid.Elements.Element.SetAnalyticalLocation<br>
_(System.Collections.IList,System.String)_<br>
**Description:** Set (structural) element analytical location<br>
<br>
**Input:** element --> Element(s)<br>
**Input:** location --> Element analytical location<br>
**Output:** Element --> Analytical floor element<br>
