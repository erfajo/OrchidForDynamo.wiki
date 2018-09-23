# Orchid Dictionary

[Core](#core)  
[Elements](#elements)  
[FamilyDocument](#familydocument)  
[Applications](#applications)  
<br>
<br>
## Core  
  
### Hierarchy: Orchid.Core.Directory
**Description:** Directory methods for core processes<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.Directory.Current.Small.png" border="1" /><br>
**Node:** Orchid.Core.Directory.Current<br>
**Description:** Get current directory<br>
**Output:** directory --> Directory<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.Directory.FromPath.Small.png" border="1" /><br>
**Node:** Orchid.Core.Directory.FromPath<br>
_(System.String)_
**Description:** Creates a directory object from a path, including system variables<br>
**Input:** path --> Path to the directory<br>
**Output:** directory --> Directory object<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.Directory.ContentsAll.Small.png" border="1" /><br>
**Node:** Orchid.Core.Directory.ContentsAll<br>
_(System.String,System.String,System.Boolean)_<br>
**Description:** Get the files in a directory and its subdirectories. Does not<br>
include hidden or readonly files (and thereby system files).<br>
Use string for extension type or * for all filetypes!<br>
<br>
**Input:** directory --> Directory to get contents of<br>
**Input:** searchString --> Search string used to filter results<br>
**Input:** deepSearch --> Search option used to search in all subfolders<br>
**Output:** file --> File<br>
<br>
### Hierarchy: Orchid.Core.Document
**Description:** Document methods<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.Document.Current.Small.png" border="1" /><br>
**Node:** Orchid.Core.Document.Current<br>
**Description:** Get current document<br>
<br>
**Output:** Document --> Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.Document.Name.Small.png" border="1" /><br>
**Node:** Orchid.Core.Document.Name<br>
_(Autodesk.DB.Document)_<br>
**Description:** Get the current document name<br>
<br>
**Input:** document --> The name of the document<br>
**Output:** string --> string<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.Document.BackgroundOpen.Small.png" border="1" /><br>
**Node:** Orchid.Core.Document.BackgroundOpen<br>
_(System.String)_<br>
**Description:** Open documents in background<br>
<br>
**Input:** file --> File (path) to open in the background<br>
**Output:** Document --> Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.Document.Save.Small.png" border="1" /><br>
**Node:** Orchid.Core.Document.Save<br>
_(Autodesk.DB.Document)_<br>
**Description:** Save document<br>
<br>
**Input:** document --> Autodesk.DB.Document<br>
**Output:** Document --> Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.Document.SaveAs.Small.png" border="1" /><br>
**Node:** Orchid.Core.Document.SaveAs<br>
_(Autodesk.DB.Document,System.String)_<br>
**Description:** SaveAs document<br>
<br>
**Input:** document --> Autodesk.DB.Document<br>
**Input:** name --> Name for the document incl. path<br>
**Output:** Document --> Autodesk.DB.Document<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.Document.Close.Small.png" border="1" /><br>
**Node:** Orchid.Core.Document.Close<br>
_(Autodesk.DB.Document,System.Boolean)_<br>
**Description:** Close document<br>
<br>
**Input:** document --> Autodesk.DB.Document<br>
**Input:** save --> Save opened document?<br>
**Output:** watch --> Add a watch node to verify the data processing<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.Document.ImportImage.Small.png" border="1" /><br>
**Node:** Orchid.Core.Document.ImportImage<br>
_(System.String)_<br>
**Description:** Import Image into document<br>
<br>
**Input:** path --> Image path including file name and extension<br>
**Output:** ImageType --> ImageType<br>
<br>
### Hierarchy: Orchid.Core.File
**Description:** File methods for core processes<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.File.FromPath.Small.png" border="1" /><br>
**Node:** Orchid.Core.File.FromPath
_(System.String)_<br>
**Description:** Creates a file object from a path, including system variables<br>
<br>
**Input:** path --> Path to the file<br>
**Output:** file --> File object<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.File.NewProject.Small.png" border="1" /><br>
**Node:** Orchid.Core.File.NewProject<br>
_(System.Collections.IList{System.String},System.Collections.IList{System.String})_<br>
**Description:** Create new project by name<br>
<br>
**Input:** file --> File(s), must be new project file name(s) incl. path<br>
**Input:** template --> Template(s) incl. path<br>
**Output:** watch --> Add a watch node to verify the data processing<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.File.SaveFamily.Small.png" border="1" /><br>
**Node:** Orchid.Core.File.SaveFamily<br>
_(System.String,System.Collections.IList{Revit.Elements.Family},System.Boolean,System.Boolean)_<br>
**Description:** Save family by name<br>
<br>
**Input:** path --> Path to save files(s)<br>
**Input:** family --> Family to be saved<br>
**Input:** subfolder --> Create subfolder by category?<br>
**Input:** overwrite --> Overwrite existing families?<br>
**Output:** watch --> Add a watch node to verify the data processing<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.File.LoadFamily.Small.png" border="1" /><br>
**Node:** Orchid.Core.File.LoadFamily<br>
_(System.Collections.IList{System.String})_<br>
**Description:** Load family by file name, same core process as FamilyDocument.LoadFamily<br>
<br>
**Input:** family --> Path to the family file(s)<br>
**Output:** Family --> Family<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.File.LoadFamily.Small.png" border="1" /><br>
**Node:** Orchid.Core.File.LoadFamily<br>
_(System.Collections.IList{System.String},System.Collections.IList{System.String})_<br>
**Description:** Open document and load family by path, existing families will be overwritten,<br>
and families is upgraded if needed. Documents will be saved and closed.<br>
<br>
**Input:** document --> Path to the documents file(s)<br>
**Input:** family --> Path to the family file(s)<br>
**Output:** Family --> Family<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.File.Rename.Small.png" border="1" /><br>
**Node:** Orchid.Core.File.Rename<br>
_(System.String,System.String,System.Collections.IList{System.String},System.Collections.IList{System.String})_<br>
**Description:** Rename file<br>
<br>
**Input:** directory --> The directory path as string<br>
**Input:** extension --> The file extension<br>
**Input:** source --> NameThe name of the source file<br>
**Input:** targetName --> The name of the target file<br>
**Output:** file --> File<br>
<br>
### Hierarchy: Orchid.Core.List
**Description:** List methods for core processes<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.List.Clean.Small.png" border="1" /><br>
**Node:** Orchid.Core.List.Clean<br>
_(System.Collections.IList,System.Collections.IList)_<br>
**Description:** Clean nD list<br>
<br>
**Input:** list --> List<br>
**Input:** searchFor --> Item(s) to search for<br>
**Output:** list --> List<br>
<img src="nodeImg/Orchid.Generic.Core.List.Replace.Small.png" border="1" /><br>
**Node:** Orchid.Core.List.Replace<br>
_(System.Collections.IList,System.Collections.IList,System.Object)_<br>
**Description:** Replace item in nD list<br>
<br>
**Input:** list --> List<br>
**Input:** searchFor --> Item(s) to search for<br>
**Input:** replaceWith --> Replacement value<br>
**Output:** list --> List<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.List.Sort.Small.png" border="1" /><br>
**Node:** Orchid.Core.List.Sort<br>
_(System.Collections.IList,System.Boolean)_<br>
**Description:** Sort elements using the PC 'locale'. Sort elements recursively preserving elements types and elements structure.<br>
<br>
**Input:** list --> List of values<br>
**Input:** descending --> Return the list in descending order?<br>
**Output:** list --> List<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.List.SortNatural.Small.png" border="1" /><br>
**Node:** Orchid.Core.List.SortNatural<br>
_(System.Collections.IList,System.Boolean)_<br>
**Description:** Sort elements using the PC 'locale'. Sort elements recursively<br>
preserving elements types and elements structure.Sort elements in natural<br>
sort order by splitting digits from string and add leading zeros.<br>
http://en.wikipedia.org/wiki/Natural_sort_order<br>
<br>
**Input:** list --> List of values<br>
**Input:** descending --> Return the list in descending order?<br>
**Output:** list --> List<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.List.SortGroupByKey.Small.png" border="1" /><br>
**Node:** Orchid.Core.List.SortGroupByKey<br>
_(System.Collections.IList,System.Collections.IList,System.Collections.IList)_<br>
**Description:** Sort and group items into sub-lists based on their like key values<br>
<br>
**Input:** list --> List of items to group as sublists<br>
**Input:** keys --> Key values, one per item in the input list, used for grouping the items<br>
**Input:** sortedKeys --> Sorted unique keys, used for grouping the items by their key<br>
**Output:** groups --> List of sublists, with items grouped by like key values<br>
**Output:** unique keys --> key value corresponding to each group<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.List.IndexOf.Small.png" border="1" /><br>
**Node:** Orchid.Core.List.IndexOf<br>
_(System.Collections.IList,System.String)_<br>
**Description:** Returns the index (the full path) of the member in nD list<br>
<br>
**Input:** list --> List of values<br>
**Input:** element --> Element<br>
**Output:** int --> List of indicies<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.List.GetItemAtIndex.Small.png" border="1" /><br>
**Node:** Orchid.Core.List.GetItemAtIndex<br>
_(System.Collections.IList,System.Collections.IList)_<br>
**Description:** Get an item from the given list that's located at the specified index (the full path) in nD list<br>
<br>
**Input:** list --> List to fetch an item from<br>
**Input:** index --> Index of the item to be fetched<br>
**Output:** item --> Item in the list at the given index<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.List.ReplaceItemAtIndex.Small.png" border="1" /><br>
**Node:** Orchid.Core.List.ReplaceItemAtIndex<br>
_(System.Collections.IList,System.Collections.IList,System.Object)_<br>
**Description:** Replace an item from the given list that's located at the specified index (the full path) in nD list<br>
<br>
**Input:** list --> List to replace an item in<br>
**Input:** index --> Index of the item to be replaced<br>
**Input:** item --> The item to insert<br>
**Output:** list --> List<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.List.FilterByKey.Small.png" border="1" /><br>
**Node:** Orchid.Core.List.FilterByKey<br>
_(System.Collections.IList,System.Collections.IList,System.Collections.IList,System.Collections.IList)_<br>
**Description:** Filter two list items based on common key values<br>
<br>
**Input:** list1 --> Items from list 1<br>
**Input:** key1 --> Keys from list 1<br>
**Input:** list2 --> Items from list 2<br>
**Input:** key2 --> Keys from list 2<br>
**Output:** listA --> ListA<br>
**Output:** listB --> ListB<br>
**Output:** key --> Key<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.List.SummationByKey.Small.png" border="1" /><br>
**Node:** Orchid.Core.List.SummationByKey<br>
_(System.Collections.IList,System.Collections.IList)_<br>
**Description:** Summarize items and group by key values<br>
<br>
**Input:** list --> List of items as int and double to group and summarize as sublists<br>
**Input:** keys --> Key values, one per item in the input list, used for grouping the items<br>
**Output:** summarized groups --> List of sublist, with items grouped and summarized by like key values<br>
**Output:** unique keyskey value corresponding to each group<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.List.GroupByEqual.Small.png" border="1" /><br>
**Node:** Orchid.Core.List.GroupByEqual<br>
_(System.Collections.IList)_<br>
**Description:** Group items into sub-lists based on being equal<br>
<br>
**Input:** list --> List of items to group as sublists<br>
**Output:** groups --> List of sublist, with items grouped by like key values<br>
**Output:** unique keys --> Key value corresponding to each group<br>
<br>
### Hierarchy: Orchid.Core.Object
**Description:** Objects methods for core processes<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.Object.Hashing.Small.png" border="1" /><br>
**Node:** Orchid.Core.Object.Hashing<br>
_(System.Object)_<br>
**Description:** Input is transferred to output along with its hassing value.<br>
<br>
**Input:** element --> Element<br>
**Output:** Element --> Element<br>
**Output:** hashing --> Hashing value<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.Object.ToAutodeskElement.Small.png" border="1" /><br>
**Node:** Orchid.Core.Object.ToAutodeskElement<br>
_(Revit.Elements.Element)_<br>
**Description:** Convert Dynamo elements to Autodesk Revit elements<br>
<br>
**Input:** element --> Revit.Elements.Element<br>
**Output:** Element --> Autodesk.DB.Element<br>
<br>
<img src="nodeImg/Orchid.Revit.Core.Object.ToDynamoElement.Small.png" border="1" /><br>
**Node:** Orchid.Core.Object.ToDynamoElement<br>
_(Autodesk.DB.Element)_<br>
**Description:** Convert Autodesk Revit elements to Dynamo elements<br>
<br>
**Input:** element --> Autodesk.DB.Element<br>
**Output:** Element --> Revit.Elements.Element<br>
<br>
### Hierarchy: Orchid.Core.Scripting
**Description:** Scripting methods for core processes<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.Scripting.DynamoPackagesPath.Small.png" border="1" /><br>
**Node:** Orchid.Core.Scripting.DynamoPackagesPath<br>
**Description:** Get the path to the Dynamo package root folder.<br>
<br>
**Output:** string --> Path<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.Scripting.DynamoDefinitionsPath.Small.png" border="1" /><br>
**Node:** Orchid.Core.Scripting.DynamoDefinitionsPath<br>
**Description:** Get the path to the Dynamo definition root folder.<br>
<br>
**Output:** string --> Path<br>
<br>
<img src="nodeImg/Orchid.Generic.Core.Scripting.ScriptFileReader.Small.png" border="1" /><br>
**Node:** Orchid.Core.Scripting.ScriptFileReader<br>
_(System.String,System.String,System.Boolean)_<br>
**Description:** Read 'script' file content, with refreshing option.<br>
<br>
**Input:** path --> Path to file. Note: do not send a list of files as input!<br>
**Input:** file --> Filename including file extension<br>
**Input:** refresh --> Toggle true/false for refreshing<br>
**Output:** script --> Script<br>
<br>
<br>
## Elements  
  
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
<br>
<br>
## FamilyDocument  
  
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
<br>
<br>
## Applications  
  
### Hierarchy: Orchid.Applications.Sigma
**Description:** Sigma methods<br>
<br>
<img src="nodeImg/Orchid.Generic.Applications.Sigma.Document.Small.png" border="2"><br>
**Node:** Orchid.Applications.Sigma.Document<br>
_(System.String)_<br>
**Description:** Open Sigma Estimate project file or create a new empty Sigma document <br>
<br>
**Input:** file --> Path and Filename for Sigma Estimate document (file) including extension!, default will create a new empty Sigma document<br>
**Output:** document --> Sigma Estimate document<br>
<br>
<img src="nodeImg/Orchid.Generic.Applications.Sigma.SetData.Small.png" border="1"><br>
**Node:** Orchid.Applications.Sigma.SetData<br>
_(System.Object,System.Collections.IList,System.Boolean,System.Collections.IList)_<br>
**Description:** Set Revit data in Sigma Estimate project<br>
<br>
**Input:** document --> Sigma Estimate document, default is the active Sigma project<br>
**Input:** branch --> RootBranch root where data should be written (or None)<br>
**Input:** clearing -->  --> Cleaning sub component(s)<br>
**Input:** component --> Data from (Sigma) Component node<br>
**Output:** watch --> Add a watch node to verify the data processing<br>
<br>
<img src="nodeImg/Orchid.Generic.Applications.Sigma.Clearing.Small.png" border="1" /><br>
**Node:** Orchid.Applications.Sigma.Clearing<br>
_(System.Object,System.Collections.IList)_<br>
**Description:** Clear a branch in Sigma Estimate for sub component<br>
<br>
**Input:** document --> Sigma Estimate document, default is the active Sigma project<br>
**Input:** branch --> Branch where sub component is going to be cleaned<br>
**Output:** watch --> Add a watch node to verify the data processing<br>
<br>
<img src="nodeImg/Orchid.Generic.Applications.Sigma.Delete.Small.png" border="1" /><br>
**Node:** Orchid.Applications.Sigma.Delete<br>
_(System.Object,System.Collections.IList)_<br>
**Description:** Delete a branch in Sigma Estimate<br>
<br>
**Input:** document --> Sigma Estimate document, default is the active Sigma project<br>
**Input:** branch --> Branch to be deleted<br>
**Output:** watch --> Add a watch node to verify the data processing<br>
<br>
<img src="nodeImg/Orchid.Revit.Applications.Sigma.Component.Small.png" border="1" /><br>
**Node:** Orchid.Applications.Sigma.Component<br>
_(System.Collections.IList,System.Collections.IList,System.String,System.String,System.String,System.Double,System.Boolean)_<br>
**Description:** Create Sigma Estimate component data<br>
<br>
**Input:** componentTree --> List containing the structure as strings {"number","text"}. At least one 'level' is needed!<br>
**Input:** element --> Element(s)<br>
**Input:** parameterName --> Property identity field for Sigma<br>
**Input:** revitUnit --> Element quantity (Pcs, Length, Area, Volume)<br>
**Input:** sigmaUnit --> Unit identifier for Sigma<br>
**Input:** sigmaRegulation --> Regulation for the Sigma Component<br>
**Input:** instance --> Component as instances or summarized/nTrue select Data to be Instances, False select Data to be summarized<br>
**Output:** component --> Component<br>
<br>
<img src="nodeImg/Orchid.Generic.Applications.Sigma.ComponentByQuantity.Small.png" border="1" /><br>
**Node:** Orchid.Applications.Sigma.ComponentByQuantity<br>
_(System.Collections.IList,System.Collections.IList,System.String,System.Double,System.String,System.Double,System.Boolean)_<br>
**Description:** Create Sigma Estimate component data by quantity<br>
<br>
**Input:** componentTree --> List containing the structure as strings {"number","text"}. At least one 'level' is needed!<br>
**Input:** element --> Element(s)<br>
**Input:** parameterName --> Property identity field for Sigma<br>
**Input:** quantity --> Quantity as numeric value<br>
**Input:** sigmaUnit --> Unit identifier for Sigma<br>
**Input:** sigmaRegulation --> Regulation for the Sigma Component<br>
**Input:** instance --> Component as instances or summarized/nTrue select Data to be Instances, False select Data to be summarized<br>
**Output:** component --> Component<br>
