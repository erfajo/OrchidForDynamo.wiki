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
<img src="nodeImg/Orchid.Revit.Core.File.FromPath.Small.png" border="1" /><br>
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
