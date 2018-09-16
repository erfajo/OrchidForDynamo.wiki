### Hierarchy: Orchid.FamilyDocument.Document
**Description:** Families methods for family documents<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Document.LoadFamily.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Document.LoadFamily<br>
_(System.Collections.IList{Autodesk.DB.Document})_<br>
**Description:** Load family by file name, same core process as File.LoadFamily<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Document.AddLookupTable.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Document.AddLookupTable<br>
_(System.Collections.IList{Autodesk.DB.Document},System.String)_<br>
**Description:** Load lookup file by name<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** file --> Lookup file (path) to load.<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Document.GetCategory.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Document.GetCategory<br>
_(System.Collections.IList{Autodesk.DB.Document})_<br>
**Description:** Get the family document category.<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** Category --> Gategory<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Document.SetCategory.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Document.SetCategory<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList)_<br>
**Description:** Set the family document category.<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** category --> Gategory as string<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
### Hierarchy: Orchid.FamilyDocument.Family
**Description:** Families methods for families<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Family.GetNested.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Family.GetNested<br>
_(System.Collections.IList{Autodesk.DB.Document})_<br>
**Description:** Get nested family in the familyDocument<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** Family --> Autodesk.DB.Family<br>
<br>
### Hierarchy: Orchid.FamilyDocument.FamilyType
**Description:** Families methods for family types<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.Current.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.FamilyType.Current<br>
**Description:** Get the current family type<br>
<br>
**Output:** FamilyType --> Autodesk.DB.FamilyType<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.Name.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.FamilyType.Name<br>
_(Autodesk.DB.FamilyType)_<br>
**Description:** Get the family type name<br>
<br>
**Input:** familyType --> The name of the family type<br>
**Output:** string --> string<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.All.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.FamilyType.All<br>
_(System.Collections.IList{Autodesk.DB.Document})_<br>
**Description:** Get all family types<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** FamilyType --> List of family type<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.Create.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.FamilyType.Create<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})_<br>
**Description:** Create family type by name. If no input to name is provided,<br>
then a default family type will be created named as the familyDocument.<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** name --> The family type name<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.Rename.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.FamilyType.Rename<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.String})_<br>
**Description:** Rename family type by name<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** sourceName --> The name of the source family type<br>
**Input:** targetName --> The name of the target family type<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.Delete.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.FamilyType.Delete<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})_<br>
**Description:** Delete family type by name<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** familyType --> The name of the family type to delete<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.GetNested.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.FamilyType.GetNested<br>
_(System.Collections.IList{Autodesk.DB.Document})_<br>
**Description:** Get nested family in the familyDocument<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** FamilyType --> Autodesk.DB.FamilySymbol<br>
<br>
### Hierarchy: Orchid.FamilyDocument.Formula
**Description:** Families methods for formulas<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Formula.GetValue.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Formula.GetValue<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})_<br>
**Description:** Get family formula value by parameter name<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** parameterName --> The name of the parameter to get<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** formula --> Formula as string<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Formula.SetValue.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Formula.SetValue<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.Object})_<br>
**Description:** Set family formula value by parameter name. Please notice a default type must exist!<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** parameterName --> The name of the parameter to set<br>
**Input:** value --> The value<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Formula.Remove.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Formula.Remove<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})_<br>
**Description:** Remove family formula value by name<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** parameterName --> The name of the parameter to remove formula<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
### Hierarchy: Orchid.FamilyDocument.Parameter
**Description:** Families methods for parameters<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.Parameters.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Parameter.Parameters<br>
_(System.Collections.IList{Autodesk.DB.Document})_<br>
**Description:** Obtain all of the Parameters from the family document, sorted by Name.<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** Parameter --> Parameter<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.AddParameter.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Parameter.AddParameter<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.String,System.String,System.String,System.Boolean,System.Boolean)_<br>
**Description:** Add (create) parameter by name<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** parameterName --> The name of the parameter to create<br>
**Input:** type --> Parameter Type<br>
**Input:** group --> Parameter Group<br>
**Input:** tooltip --> Tooltip for the parameter<br>
**Input:** instance --> Is instance parameter, otherwise it's a type parameter<br>
**Input:** reporting --> Is reporting parameter. Is only available to Length and Angle parameters!<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.AddParameter.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Parameter.AddParameter<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},Revit.Elements.Category,System.String,System.String,System.Boolean,System.Boolean)_<br>
**Description:** Add (create) parameter by name<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** parameterName --> The name of the parameter to create<br>
**Input:** category --> Category for Family Type as Parameter Type<br>
**Input:** group --> Parameter Group<br>
**Input:** tooltip --> Tooltip for the parameter<br>
**Input:** instance --> Is instance parameter, otherwise it's a type parameter<br>
**Input:** reporting --> Is reporting parameter. Is only available to Length and Angle parameters!<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.AddSharedParameter.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Parameter.AddSharedParameter<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.String,System.String,System.String,System.String,System.Boolean,System.Boolean)_<br>
**Description:** Add (create) shared parameter by name<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** parameterName --> The name of the parameter to add<br>
**Input:** groupName --> Group of the parameter for the shared parameter<br>
**Input:** type --> Parameter Type<br>
**Input:** group --> Parameter Group<br>
**Input:** tooltip --> Tooltip for the parameter<br>
**Input:** instance --> Is instance parameter, otherwise it's a type parameter<br>
**Input:** reporting --> Is reporting parameter. Is only available to Length and Angle parameters!<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.GetValue.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Parameter.GetValue<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.String})_<br>
**Description:** Get family parameter value by parameter name<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** familyType --> The name of the family type<br>
**Input:** parameterName --> The name of the parameter to get<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
**Output:** valueByType --> Value by familyType<br>
**Output:** valueByParameter --> Value by parameterName<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.SetValue.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Parameter.SetValue<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.String},System.Collections.IList)_<br>
**Description:** Set family parameter value by parameter name. Please notice a default type must exist!<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** familyType --> The name of the family type<br>
**Input:** parameterName --> The name of the parameter to set<br>
**Input:** value --> The value to set<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.Rename.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Parameter.Rename<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.String})_<br>
**Description:** Rename family parameter by parameter name<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** sourceName --> The name of the source parameter<br>
**Input:** targetName --> The name of the target parameter<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.Delete.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Parameter.Delete<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})_<br>
**Description:** Delete family parameter by parameter name<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** parameterName --> The name of the parameter to delete<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.IsReporting.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Parameter.IsReporting<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})_<br>
**Description:** Verify if parameter is a reporting parameter<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** parameterName --> The name of the parameter to verify<br>
**Output:** bool --> List of booleans<br>
<br>
<img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.Associate.Small.png" border="1" /><br>
**Node:** Orchid.FamilyDocument.Parameter.Associate<br>
_(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{Revit.Elements.Element},System.Collections.IList,System.Collections.IList)_<br>
**Description:** Associate document parameter with nested family parameter<br>
<br>
**Input:** familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
**Input:** familyType --> Nested element (family type) in the familyDocument<br>
**Input:** documentParameter --> The name of the familyDocument parameter to be associated<br>
**Input:** familyParameter --> The name of the nested element parameter to be associated<br>
**Output:** Document --> Family document (rfa) as Autodesk.DB.Document<br>
