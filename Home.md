# Orchid Dictionary

<html>
	<head>
		<title>Orchid Wiki</title>
		<meta http-equiv="content-type" content="text/html;charset=ISO-8859-1">
		<meta name="copyright" content="Erik Falck Jørgensen">
		<meta name="distribution" content="global">
		<meta name="revisit-after" content="30 days">
        <link href="orchid.css" rel="stylesheet" type="text/css" media="all">
    </head>

    <body><center>
    <table width="470" border="0" cellpadding="0" cellspacing="0"><tbody>
        <tr valign="top" align="left"><td><div class="bread">

            <h1>Orchid Dictionary</h1>
            <a href="#Core"><h2>Core</h2></a>
            <a href="#Elements"><h2>Elements</h2></a>
            <a href="#FamilyDocument"><h2>FamilyDocument</h2></a>
            <a href="#Applications"><h2>Applications</h2></a>
            <br>
            <br>
            <p id="Core"><h1>Core</h1></p>
                
            <h3>Hierarchy: Orchid.Core.Directory</h3>
            <b>Description:</b> Directory methods for core processes<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.Directory.Current.Small.png"><br>
            <b>Node:</b> Orchid.Core.Directory.Current<br>
            <b>Description:</b> Get current directory<br>
            <b>Output:</b> directory --> Directory<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.Directory.FromPath.Small.png"><br>
            <b>Node:</b> Orchid.Core.Directory.FromPath<br>
            <i>(System.String)</i><br>
            <b>Description:</b> Creates a directory object from a path, including system variables<br>
            <b>Input:</b> path --> Path to the directory<br>
            <b>Output:</b> directory --> Directory object<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.Directory.ContentsAll.Small.png"><br>
            <b>Node:</b> Orchid.Core.Directory.ContentsAll<br>
            <i>(System.String,System.String,System.Boolean)</i><br>
            <b>Description:</b> Get the files in a directory and its subdirectories. Does not<br>
            include hidden or readonly files (and thereby system files).<br>
            Use string for extension type or * for all filetypes!<br>
            <br>
            <b>Input:</b> directory --> Directory to get contents of<br>
            <b>Input:</b> searchString --> Search string used to filter results<br>
            <b>Input:</b> deepSearch --> Search option used to search in all subfolders<br>
            <b>Output:</b> file --> File<br>
            <br>
            <h3>Hierarchy: Orchid.Core.Document</h3>
            <b>Description:</b> Document methods<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.Document.Current.Small.png"><br>
            <b>Node:</b> Orchid.Core.Document.Current<br>
            <b>Description:</b> Get current document<br>
            <br>
            <b>Output:</b> Document --> Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.Document.Name.Small.png"><br>
            <b>Node:</b> Orchid.Core.Document.Name<br>
            <i>(Autodesk.DB.Document)</i><br>
            <b>Description:</b> Get the current document name<br>
            <br>
            <b>Input:</b> document --> The name of the document<br>
            <b>Output:</b> string --> string<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.Document.BackgroundOpen.Small.png"><br>
            <b>Node:</b> Orchid.Core.Document.BackgroundOpen<br>
            <i>(System.String)</i><br>
            <b>Description:</b> Open documents in background<br>
            <br>
            <b>Input:</b> file --> File (path) to open in the background<br>
            <b>Output:</b> Document --> Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.Document.Save.Small.png"><br>
            <b>Node:</b> Orchid.Core.Document.Save<br>
            <i>(Autodesk.DB.Document)</i><br>
            <b>Description:</b> Save document<br>
            <br>
            <b>Input:</b> document --> Autodesk.DB.Document<br>
            <b>Output:</b> Document --> Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.Document.SaveAs.Small.png"><br>
            <b>Node:</b> Orchid.Core.Document.SaveAs<br>
            <i>(Autodesk.DB.Document,System.String)</i><br>
            <b>Description:</b> SaveAs document<br>
            <br>
            <b>Input:</b> document --> Autodesk.DB.Document<br>
            <b>Input:</b> name --> Name for the document incl. path<br>
            <b>Output:</b> Document --> Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.Document.Close.Small.png"><br>
            <b>Node:</b> Orchid.Core.Document.Close<br>
            <i>(Autodesk.DB.Document,System.Boolean)</i><br>
            <b>Description:</b> Close document<br>
            <br>
            <b>Input:</b> document --> Autodesk.DB.Document<br>
            <b>Input:</b> save --> Save opened document?<br>
            <b>Output:</b> watch --> Add a watch node to verify the data processing<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.Document.ImportImage.Small.png"><br>
            <b>Node:</b> Orchid.Core.Document.ImportImage<br>
            <i>(System.String)</i><br>
            <b>Description:</b> Import Image into document<br>
            <br>
            <b>Input:</b> path --> Image path including file name and extension<br>
            <b>Output:</b> ImageType --> ImageType<br>
            <br>
            <h3>Hierarchy: Orchid.Core.File</h3>
            <b>Description:</b> File methods for core processes<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.File.FromPath.Small.png"><br>
            <b>Node:</b> Orchid.Core.File.FromPath
            <i>(System.String)</i><br>
            <b>Description:</b> Creates a file object from a path, including system variables<br>
            <br>
            <b>Input:</b> path --> Path to the file<br>
            <b>Output:</b> file --> File object<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.File.NewProject.Small.png"><br>
            <b>Node:</b> Orchid.Core.File.NewProject<br>
            <i>(System.Collections.IList{System.String},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Create new project by name<br>
            <br>
            <b>Input:</b> file --> File(s), must be new project file name(s) incl. path<br>
            <b>Input:</b> template --> Template(s) incl. path<br>
            <b>Output:</b> watch --> Add a watch node to verify the data processing<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.File.SaveFamily.Small.png"><br>
            <b>Node:</b> Orchid.Core.File.SaveFamily<br>
            <i>(System.String,System.Collections.IList{Revit.Elements.Family},System.Boolean,System.Boolean)</i><br>
            <b>Description:</b> Save family by name<br>
            <br>
            <b>Input:</b> path --> Path to save files(s)<br>
            <b>Input:</b> family --> Family to be saved<br>
            <b>Input:</b> subfolder --> Create subfolder by category?<br>
            <b>Input:</b> overwrite --> Overwrite existing families?<br>
            <b>Output:</b> watch --> Add a watch node to verify the data processing<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.File.LoadFamily.Small.png"><br>
            <b>Node:</b> Orchid.Core.File.LoadFamily<br>
            <i>(System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Load family by file name, same core process as FamilyDocument.LoadFamily<br>
            <br>
            <b>Input:</b> family --> Path to the family file(s)<br>
            <b>Output:</b> Family --> Family<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.File.LoadFamily.Small.png"><br>
            <b>Node:</b> Orchid.Core.File.LoadFamily<br>
            <i>(System.Collections.IList{System.String},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Open document and load family by path, existing families will be overwritten,<br>
            and families is upgraded if needed. Documents will be saved and closed.<br>
            <br>
            <b>Input:</b> document --> Path to the documents file(s)<br>
            <b>Input:</b> family --> Path to the family file(s)<br>
            <b>Output:</b> Family --> Family<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.File.Rename.Small.png"><br>
            <b>Node:</b> Orchid.Core.File.Rename<br>
            <i>(System.String,System.String,System.Collections.IList{System.String},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Rename file<br>
            <br>
            <b>Input:</b> directory --> The directory path as string<br>
            <b>Input:</b> extension --> The file extension<br>
            <b>Input:</b> source --> NameThe name of the source file<br>
            <b>Input:</b> targetName --> The name of the target file<br>
            <b>Output:</b> file --> File<br>
            <br>
            <h3>Hierarchy: Orchid.Core.List</h3>
            <b>Description:</b> List methods for core processes<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.List.Clean.Small.png"><br>
            <b>Node:</b> Orchid.Core.List.Clean<br>
            <i>(System.Collections.IList,System.Collections.IList)</i><br>
            <b>Description:</b> Clean nD list<br>
            <br>
            <b>Input:</b> list --> List<br>
            <b>Input:</b> searchFor --> Item(s) to search for<br>
            <b>Output:</b> list --> List<br>
            <img src="nodeImg/Orchid.Generic.Core.List.Replace.Small.png"><br>
            <b>Node:</b> Orchid.Core.List.Replace<br>
            <i>(System.Collections.IList,System.Collections.IList,System.Object)</i><br>
            <b>Description:</b> Replace item in nD list<br>
            <br>
            <b>Input:</b> list --> List<br>
            <b>Input:</b> searchFor --> Item(s) to search for<br>
            <b>Input:</b> replaceWith --> Replacement value<br>
            <b>Output:</b> list --> List<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.List.Sort.Small.png"><br>
            <b>Node:</b> Orchid.Core.List.Sort<br>
            <i>(System.Collections.IList,System.Boolean)</i><br>
            <b>Description:</b> Sort elements using the PC 'locale'. Sort elements recursively preserving elements types and elements structure.<br>
            <br>
            <b>Input:</b> list --> List of values<br>
            <b>Input:</b> descending --> Return the list in descending order?<br>
            <b>Output:</b> list --> List<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.List.SortNatural.Small.png"><br>
            <b>Node:</b> Orchid.Core.List.SortNatural<br>
            <i>(System.Collections.IList,System.Boolean)</i><br>
            <b>Description:</b> Sort elements using the PC 'locale'. Sort elements recursively<br>
            preserving elements types and elements structure.Sort elements in natural<br>
            sort order by splitting digits from string and add leading zeros.<br>
            http://en.wikipedia.org/wiki/Natural_sort_order<br>
            <br>
            <b>Input:</b> list --> List of values<br>
            <b>Input:</b> descending --> Return the list in descending order?<br>
            <b>Output:</b> list --> List<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.List.SortGroupByKey.Small.png"><br>
            <b>Node:</b> Orchid.Core.List.SortGroupByKey<br>
            <i>(System.Collections.IList,System.Collections.IList,System.Collections.IList)</i><br>
            <b>Description:</b> Sort and group items into sub-lists based on their like key values<br>
            <br>
            <b>Input:</b> list --> List of items to group as sublists<br>
            <b>Input:</b> keys --> Key values, one per item in the input list, used for grouping the items<br>
            <b>Input:</b> sortedKeys --> Sorted unique keys, used for grouping the items by their key<br>
            <b>Output:</b> groups --> List of sublists, with items grouped by like key values<br>
            <b>Output:</b> unique keys --> key value corresponding to each group<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.List.IndexOf.Small.png"><br>
            <b>Node:</b> Orchid.Core.List.IndexOf<br>
            <i>(System.Collections.IList,System.String)</i><br>
            <b>Description:</b> Returns the index (the full path) of the member in nD list<br>
            <br>
            <b>Input:</b> list --> List of values<br>
            <b>Input:</b> element --> Element<br>
            <b>Output:</b> int --> List of indicies<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.List.GetItemAtIndex.Small.png"><br>
            <b>Node:</b> Orchid.Core.List.GetItemAtIndex<br>
            <i>(System.Collections.IList,System.Collections.IList)</i><br>
            <b>Description:</b> Get an item from the given list that's located at the specified index (the full path) in nD list<br>
            <br>
            <b>Input:</b> list --> List to fetch an item from<br>
            <b>Input:</b> index --> Index of the item to be fetched<br>
            <b>Output:</b> item --> Item in the list at the given index<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.List.ReplaceItemAtIndex.Small.png"><br>
            <b>Node:</b> Orchid.Core.List.ReplaceItemAtIndex<br>
            <i>(System.Collections.IList,System.Collections.IList,System.Object)</i><br>
            <b>Description:</b> Replace an item from the given list that's located at the specified index (the full path) in nD list<br>
            <br>
            <b>Input:</b> list --> List to replace an item in<br>
            <b>Input:</b> index --> Index of the item to be replaced<br>
            <b>Input:</b> item --> The item to insert<br>
            <b>Output:</b> list --> List<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.List.FilterByKey.Small.png"><br>
            <b>Node:</b> Orchid.Core.List.FilterByKey<br>
            <i>(System.Collections.IList,System.Collections.IList,System.Collections.IList,System.Collections.IList)</i><br>
            <b>Description:</b> Filter two list items based on common key values<br>
            <br>
            <b>Input:</b> list1 --> Items from list 1<br>
            <b>Input:</b> key1 --> Keys from list 1<br>
            <b>Input:</b> list2 --> Items from list 2<br>
            <b>Input:</b> key2 --> Keys from list 2<br>
            <b>Output:</b> listA --> ListA<br>
            <b>Output:</b> listB --> ListB<br>
            <b>Output:</b> key --> Key<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.List.SummationByKey.Small.png"><br>
            <b>Node:</b> Orchid.Core.List.SummationByKey<br>
            <i>(System.Collections.IList,System.Collections.IList)</i><br>
            <b>Description:</b> Summarize items and group by key values<br>
            <br>
            <b>Input:</b> list --> List of items as int and double to group and summarize as sublists<br>
            <b>Input:</b> keys --> Key values, one per item in the input list, used for grouping the items<br>
            <b>Output:</b> summarized groups --> List of sublist, with items grouped and summarized by like key values<br>
            <b>Output:</b> unique keyskey value corresponding to each group<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.List.GroupByEqual.Small.png"><br>
            <b>Node:</b> Orchid.Core.List.GroupByEqual<br>
            <i>(System.Collections.IList)</i><br>
            <b>Description:</b> Group items into sub-lists based on being equal<br>
            <br>
            <b>Input:</b> list --> List of items to group as sublists<br>
            <b>Output:</b> groups --> List of sublist, with items grouped by like key values<br>
            <b>Output:</b> unique keys --> Key value corresponding to each group<br>
            <br>
            <h3>Hierarchy: Orchid.Core.Object</h3>
            <b>Description:</b> Objects methods for core processes<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.Object.Hashing.Small.png"><br>
            <b>Node:</b> Orchid.Core.Object.Hashing<br>
            <i>(System.Object)</i><br>
            <b>Description:</b> Input is transferred to output along with its hassing value.<br>
            <br>
            <b>Input:</b> element --> Element<br>
            <b>Output:</b> Element --> Element<br>
            <b>Output:</b> hashing --> Hashing value<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.Object.ToAutodeskElement.Small.png"><br>
            <b>Node:</b> Orchid.Core.Object.ToAutodeskElement<br>
            <i>(Revit.Elements.Element)</i><br>
            <b>Description:</b> Convert Dynamo elements to Autodesk Revit elements<br>
            <br>
            <b>Input:</b> element --> Revit.Elements.Element<br>
            <b>Output:</b> Element --> Autodesk.DB.Element<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Core.Object.ToDynamoElement.Small.png"><br>
            <b>Node:</b> Orchid.Core.Object.ToDynamoElement<br>
            <i>(Autodesk.DB.Element)</i><br>
            <b>Description:</b> Convert Autodesk Revit elements to Dynamo elements<br>
            <br>
            <b>Input:</b> element --> Autodesk.DB.Element<br>
            <b>Output:</b> Element --> Revit.Elements.Element<br>
            <br>
            <h3>Hierarchy: Orchid.Core.Scripting</h3>
            <b>Description:</b> Scripting methods for core processes<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.Scripting.DynamoPackagesPath.Small.png"><br>
            <b>Node:</b> Orchid.Core.Scripting.DynamoPackagesPath<br>
            <b>Description:</b> Get the path to the Dynamo package root folder.<br>
            <br>
            <b>Output:</b> string --> Path<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.Scripting.DynamoDefinitionsPath.Small.png"><br>
            <b>Node:</b> Orchid.Core.Scripting.DynamoDefinitionsPath<br>
            <b>Description:</b> Get the path to the Dynamo definition root folder.<br>
            <br>
            <b>Output:</b> string --> Path<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Core.Scripting.ScriptFileReader.Small.png"><br>
            <b>Node:</b> Orchid.Core.Scripting.ScriptFileReader<br>
            <i>(System.String,System.String,System.Boolean)</i><br>
            <b>Description:</b> Read 'script' file content, with refreshing option.<br>
            <br>
            <b>Input:</b> path --> Path to file. Note: do not send a list of files as input!<br>
            <b>Input:</b> file --> Filename including file extension<br>
            <b>Input:</b> refresh --> Toggle true/false for refreshing<br>
            <b>Output:</b> script --> Script<br>
            <br>
            <br>
            <p id="Elements"><h1>Elements</h1></p>
                
            <h3>Hierarchy: Orchid.Elements.Selection</h3>
            <b>Description:</b> Methods for selecting elements<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Selection.ElementHasMaterial.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Selection.ElementHasMaterial<br>
            <i>(System.Collections.IList{Autodesk.DB.Document})</i><br>
            <b>Description:</b> Get elements that has material quantities in document, return element grouped by category.<br>
            <br>
            <b>Input:</b> document --> Autodesk.DB.Document<br>
            <b>Output:</b> Element --> Element<br>
            <b>Output:</b> Category --> Category<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Selection.ElementByCategory.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Selection.ElementByCategory<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList)</i><br>
            <b>Description:</b> Get all elements by category in document, return element grouped by category.<br>
            <br>
            <b>Input:</b> document --> Autodesk.DB.Document<br>
            <b>Input:</b> category --> Category<br>
            <b>Output:</b> Element --> Element<br>
            <b>Output:</b> Category --> Category<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Selection.ElementByCategoryType.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Selection.ElementByCategoryType<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Get all elements by category in document, return element grouped by category and category type.<br>
            <br>
            <b>Input:</b> document --> Autodesk.DB.Document<br>
            <b>Input:</b> categoryType --> CategoryType<br>
            <b>Output:</b> Element --> Element<br>
            <b>Output:</b> Category --> Category<br>
            <b>Output:</b> CategoryType --> CategoryType<br>
            <br>
            <h3>Hierarchy: Orchid.Elements.Family</h3>
            <b>Description:</b> FamilyType methods for elements<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Family.GetFamilyDocument.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Family.GetFamilyDocument<br>
            <i>(System.Collections.IList)</i><br>
            <b>Description:</b> Open family document by family <br>
            <br>
            <b>Input:</b> family --> family<br>
            <b>Output:</b> Document --> Autodesk.DB.Document<br>
            <br>
            <h3>Hierarchy: Orchid.Elements.FamilyType</h3>
            <b>Description:</b> FamilyType methods for elements<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.FamilyType.GetFamilyDocument.Small.png"><br>
            <b>Node:</b> Orchid.Elements.FamilyType.GetFamilyDocument<br>
            <i>(System.Collections.IList)</i><br>
            <b>Description:</b> Open family document by family type<br>
            <br>
            <b>Input:</b> familyType --> family types<br>
            <b>Output:</b> Document --> Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.FamilyType.ByFamilyName.Small.png"><br>
            <b>Node:</b> Orchid.Elements.FamilyType.ByFamilyName<br>
            <i>(System.Collections.IList)</i><br>
            <b>Description:</b> Create family type by name <br>
            <br>
            <b>Input:</b> familyName --> The name of the family type<br>
            <b>Output:</b> FamilyType --> FamilyType<br>
            <br>
            <h3>Hierarchy: Orchid.Elements.Floor</h3>
            <b>Description:</b> Floor methods for elements<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Floor.SetAreaLoad.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Floor.SetAreaLoad<br>
            <i>(System.Collections.IList,System.Collections.IList,System.Collections.IList)</i><br>
            <b>Description:</b> Set (structural) floor area load<br>
            <br>
            <b>Input:</b> element --> Element(s)<br>
            <b>Input:</b> value --> Load value<br>
            <b>Input:</b> areaLoadType --> AreaLoadType<br>
            <b>Output:</b> value --> Load value<br>
            <br>
            <h3>Hierarchy: Orchid.Elements.Parameter</h3>
            <b>Description:</b> Methods for parameters<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Parameter.AddProjectParameter.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Parameter.AddProjectParameter<br>
            <i>(System.Collections.IList{System.String},System.String,System.String,System.Boolean,System.Collections.IList{Revit.Elements.Category})</i><br>
            <b>Description:</b> Add (create) project parameter by name. If the parameter exists in the project is the category binding being updated.<br>
            <br>
            <b>Input:</b> parameterName --> The name of the parameter to add<br>
            <b>Input:</b> type --> Parameter Type<br>
            <b>Input:</b> group --> Parameter Group<br>
            <b>Input:</b> instance --> Is instance parameter, otherwise it's a type parameter<br>
            <b>Input:</b> category --> Category(ies) the parameter applies to, If no category is supplied, all possible categories are selected<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Parameter.AddSharedParameter.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Parameter.AddSharedParameter<br>
            <i>(System.Collections.IList{System.String},System.String,System.String,System.String,System.Boolean,System.Collections.IList{Revit.Elements.Category})</i><br>
            <b>Description:</b> Add (create) shared parameter by name in the project. If the parameter exists in the project is the category binding being updated.<br>
            <br>
            <b>Input:</b> parameterName --> The name of the parameter to add<br>
            <b>Input:</b> groupName --> Group of the parameter for shared parameters<br>
            <b>Input:</b> type --> Parameter Type<br>
            <b>Input:</b> group --> Parameter Group<br>
            <b>Input:</b> instance --> Is instance parameter, otherwise it's a type parameter<br>
            <b>Input:</b> category --> Category(ies) the parameter applies to, If no category is supplied, all possible categories are selected<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Parameter.ChangeCategory.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Parameter.ChangeCategory<br>
            <i>(System.Collections.IList{System.String},System.Boolean,System.Collections.IList{Revit.Elements.Category})</i><br>
            <b>Description:</b> Change category binding for parameter by name in the project<br>
            <br>
            <b>Input:</b> parameterName --> The name of the parameter to delete<br>
            <b>Input:</b> instance --> Is instance parameter, otherwise it's a type parameter<br>
            <b>Input:</b> category --> Category(ies) to change the parameter binding to<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Parameter.DeleteParameter.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Parameter.DeleteParameter<br>
            <i>(System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Delete parameter by name in the project<br>
            <br>
            <b>Input:</b> parameterName --> The name of the parameter to delete<br>
            <br>
            <h3>Hierarchy: Orchid.Elements.SystemFamily</h3>
            <b>Description:</b> Methods for system families<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.SystemFamily.SetCompoundLayerMaterial.Small.png"><br>
            <b>Node:</b> Orchid.Elements.SystemFamily.SetCompoundLayerMaterial<br>
            <i>(System.Collections.IList,System.Collections.IList,System.Collections.IList)</i><br>
            <b>Description:</b> Sets the material by index at a specified compound layer in a system<br>
            family type that have a compound structure (walls, floors, roofs etc.).<br>
            <br>
            <b>Input:</b> elementType --> The name of the system family type<br>
            <b>Input:</b> material --> The material (dynamo type)</i><br>
            <b>Input:</b> index --> The index to set<br>
            <b>Output:</b> ElementType --> FamilyType<br>
            <br>
            <h3>Hierarchy: Orchid.Elements.Boolean</h3>
            <b>Description:</b> Boolean methods for elements<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Boolean.Flipped.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Boolean.Flipped<br>
            <i>(System.Collections.IList)</i><br>
            <b>Description:</b> Get the element flip condition, output as boolean<br>
            <br>
            <b>Input:</b> element --> List of elements<br>
            <b>Output:</b> bool --> List of booleans<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Boolean.HandFlipped.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Boolean.HandFlipped<br>
            <i>(System.Collections.IList)</i><br>
            <b>Description:</b> Get the element hand flip condition, output as boolean<br>
            <br>
            <b>Input:</b> element --> List of elements<br>
            <b>Output:</b> bool --> List of booleans<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Boolean.FaceFlipped.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Boolean.FaceFlipped<br>
            <i>(System.Collections.IList)</i><br>
            <b>Description:</b> Get the element face flip condition, output as boolean<br>
            <br>
            <b>Input:</b> element --> List of elements<br>
            <b>Output:</b> bool --> List of booleans<br>
            <br>
            <h3>Hierarchy: Orchid.Elements.Element</h3>
            <b>Description:</b> Methods for elements<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Element.Flipped.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Element.Flipped<br>
            <i>(System.Collections.IList)</i><br>
            <b>Description:</b> Get the element flip condition, output as element<br>
            <br>
            <b>Input:</b> element --> List of elements<br>
            <b>Output:</b> true --> List of flipped elements<br>
            <b>Output:</b> false --> List of not flipped elements<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Element.HandFlipped.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Element.HandFlipped<br>
            <i>(System.Collections.IList)</i><br>
            <b>Description:</b> Get the element hand flip condition, output as element<br>
            <br>
            <b>Input:</b> element --> List of elements<br>
            <b>Output:</b> true --> List of flipped elements<br>
            <b>Output:</b> false --> List of not flipped elements<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Element.FaceFlipped.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Element.FaceFlipped<br>
            <i>(System.Collections.IList)</i><br>
            <b>Description:</b> Get the element face flip condition, output as element<br>
            <br>
            <b>Input:</b> element --> List of elements<br>
            <b>Output:</b> true --> List of flipped elements<br>
            <b>Output:</b> false --> List of not flipped elements<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Element.Delete.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Element.Delete<br>
            <i>(System.Collections.IList)</i><br>
            <b>Description:</b> Delete elements<br>
            <br>
            <b>Input:</b> element --> List of elements<br>
            <b>Output:</b> watch --> Add a watch node to verify the data processing<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Element.MaterialDensity.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Element.MaterialDensity<br>
            <i>(System.Collections.IList)</i><br>
            <b>Description:</b> Get material density, return physical and thermal values in SI unit (kg/m3)</i><br>
            <br>
            <b>Input:</b> material --> List of materials<br>
            <b>Output:</b> physical --> Physical value<br>
            <b>Output:</b> thermal --> Thermal value<br>
            <b>Output:</b> name --> Name as string<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Elements.Element.SetAnalyticalLocation.Small.png"><br>
            <b>Node:</b> Orchid.Elements.Element.SetAnalyticalLocation<br>
            <i>(System.Collections.IList,System.String)</i><br>
            <b>Description:</b> Set (structural) element analytical location<br>
            <br>
            <b>Input:</b> element --> Element(s)<br>
            <b>Input:</b> location --> Element analytical location<br>
            <b>Output:</b> Element --> Analytical floor element<br>
            <br>
            <br>
            <p id="FamilyDocument"><h1>FamilyDocument</h1></p>
                
            <h3>Hierarchy: Orchid.FamilyDocument.Document</h3>
            <b>Description:</b> Families methods for family documents<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Document.LoadFamily.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Document.LoadFamily<br>
            <i>(System.Collections.IList{Autodesk.DB.Document})</i><br>
            <b>Description:</b> Load family by file name, same core process as File.LoadFamily<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Document.AddLookupTable.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Document.AddLookupTable<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.String)</i><br>
            <b>Description:</b> Load lookup file by name<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> file --> Lookup file (path) to load.<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Document.GetCategory.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Document.GetCategory<br>
            <i>(System.Collections.IList{Autodesk.DB.Document})</i><br>
            <b>Description:</b> Get the family document category.<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> Category --> Gategory<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Document.SetCategory.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Document.SetCategory<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList)</i><br>
            <b>Description:</b> Set the family document category.<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> category --> Gategory as string<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <h3>Hierarchy: Orchid.FamilyDocument.Family</h3>
            <b>Description:</b> Families methods for families<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Family.GetNested.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Family.GetNested<br>
            <i>(System.Collections.IList{Autodesk.DB.Document})</i><br>
            <b>Description:</b> Get nested family in the familyDocument<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> Family --> Autodesk.DB.Family<br>
            <br>
            <h3>Hierarchy: Orchid.FamilyDocument.FamilyType</h3>
            <b>Description:</b> Families methods for family types<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.Current.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.FamilyType.Current<br>
            <b>Description:</b> Get the current family type<br>
            <br>
            <b>Output:</b> FamilyType --> Autodesk.DB.FamilyType<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.Name.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.FamilyType.Name<br>
            <i>(Autodesk.DB.FamilyType)</i><br>
            <b>Description:</b> Get the family type name<br>
            <br>
            <b>Input:</b> familyType --> The name of the family type<br>
            <b>Output:</b> string --> string<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.All.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.FamilyType.All<br>
            <i>(System.Collections.IList{Autodesk.DB.Document})</i><br>
            <b>Description:</b> Get all family types<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> FamilyType --> List of family type<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.Create.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.FamilyType.Create<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Create family type by name. If no input to name is provided,<br>
            then a default family type will be created named as the familyDocument.<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> name --> The family type name<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.Rename.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.FamilyType.Rename<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Rename family type by name<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> sourceName --> The name of the source family type<br>
            <b>Input:</b> targetName --> The name of the target family type<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.Delete.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.FamilyType.Delete<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Delete family type by name<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> familyType --> The name of the family type to delete<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.FamilyType.GetNested.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.FamilyType.GetNested<br>
            <i>(System.Collections.IList{Autodesk.DB.Document})</i><br>
            <b>Description:</b> Get nested family in the familyDocument<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> FamilyType --> Autodesk.DB.FamilySymbol<br>
            <br>
            <h3>Hierarchy: Orchid.FamilyDocument.Formula</h3>
            <b>Description:</b> Families methods for formulas<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Formula.GetValue.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Formula.GetValue<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Get family formula value by parameter name<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> parameterName --> The name of the parameter to get<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> formula --> Formula as string<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Formula.SetValue.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Formula.SetValue<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.Object})</i><br>
            <b>Description:</b> Set family formula value by parameter name. Please notice a default type must exist!<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> parameterName --> The name of the parameter to set<br>
            <b>Input:</b> value --> The value<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Formula.Remove.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Formula.Remove<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Remove family formula value by name<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> parameterName --> The name of the parameter to remove formula<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <h3>Hierarchy: Orchid.FamilyDocument.Parameter</h3>
            <b>Description:</b> Families methods for parameters<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.Parameters.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Parameter.Parameters<br>
            <i>(System.Collections.IList{Autodesk.DB.Document})</i><br>
            <b>Description:</b> Obtain all of the Parameters from the family document, sorted by Name.<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> Parameter --> Parameter<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.AddParameter.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Parameter.AddParameter<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.String,System.String,System.String,System.Boolean,System.Boolean)</i><br>
            <b>Description:</b> Add (create) parameter by name<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> parameterName --> The name of the parameter to create<br>
            <b>Input:</b> type --> Parameter Type<br>
            <b>Input:</b> group --> Parameter Group<br>
            <b>Input:</b> tooltip --> Tooltip for the parameter<br>
            <b>Input:</b> instance --> Is instance parameter, otherwise it's a type parameter<br>
            <b>Input:</b> reporting --> Is reporting parameter. Is only available to Length and Angle parameters!<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.AddParameter.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Parameter.AddParameter<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},Revit.Elements.Category,System.String,System.String,System.Boolean,System.Boolean)</i><br>
            <b>Description:</b> Add (create) parameter by name<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> parameterName --> The name of the parameter to create<br>
            <b>Input:</b> category --> Category for Family Type as Parameter Type<br>
            <b>Input:</b> group --> Parameter Group<br>
            <b>Input:</b> tooltip --> Tooltip for the parameter<br>
            <b>Input:</b> instance --> Is instance parameter, otherwise it's a type parameter<br>
            <b>Input:</b> reporting --> Is reporting parameter. Is only available to Length and Angle parameters!<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.AddSharedParameter.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Parameter.AddSharedParameter<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.String,System.String,System.String,System.String,System.Boolean,System.Boolean)</i><br>
            <b>Description:</b> Add (create) shared parameter by name<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> parameterName --> The name of the parameter to add<br>
            <b>Input:</b> groupName --> Group of the parameter for the shared parameter<br>
            <b>Input:</b> type --> Parameter Type<br>
            <b>Input:</b> group --> Parameter Group<br>
            <b>Input:</b> tooltip --> Tooltip for the parameter<br>
            <b>Input:</b> instance --> Is instance parameter, otherwise it's a type parameter<br>
            <b>Input:</b> reporting --> Is reporting parameter. Is only available to Length and Angle parameters!<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.GetValue.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Parameter.GetValue<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Get family parameter value by parameter name<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> familyType --> The name of the family type<br>
            <b>Input:</b> parameterName --> The name of the parameter to get<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Output:</b> valueByType --> Value by familyType<br>
            <b>Output:</b> valueByParameter --> Value by parameterName<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.SetValue.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Parameter.SetValue<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.String},System.Collections.IList)</i><br>
            <b>Description:</b> Set family parameter value by parameter name. Please notice a default type must exist!<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> familyType --> The name of the family type<br>
            <b>Input:</b> parameterName --> The name of the parameter to set<br>
            <b>Input:</b> value --> The value to set<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.Rename.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Parameter.Rename<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Rename family parameter by parameter name<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> sourceName --> The name of the source parameter<br>
            <b>Input:</b> targetName --> The name of the target parameter<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.Delete.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Parameter.Delete<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Delete family parameter by parameter name<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> parameterName --> The name of the parameter to delete<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.IsReporting.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Parameter.IsReporting<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})</i><br>
            <b>Description:</b> Verify if parameter is a reporting parameter<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> parameterName --> The name of the parameter to verify<br>
            <b>Output:</b> bool --> List of booleans<br>
            <br>
            <img src="nodeImg/Orchid.Revit.FamilyDocument.Parameter.Associate.Small.png"><br>
            <b>Node:</b> Orchid.FamilyDocument.Parameter.Associate<br>
            <i>(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{Revit.Elements.Element},System.Collections.IList,System.Collections.IList)</i><br>
            <b>Description:</b> Associate document parameter with nested family parameter<br>
            <br>
            <b>Input:</b> familyDocument --> Family document (rfa) as Autodesk.DB.Document<br>
            <b>Input:</b> familyType --> Nested element (family type) in the familyDocument<br>
            <b>Input:</b> documentParameter --> The name of the familyDocument parameter to be associated<br>
            <b>Input:</b> familyParameter --> The name of the nested element parameter to be associated<br>
            <b>Output:</b> Document --> Family document (rfa) as Autodesk.DB.Document<br>
            <br>
            <br>
            <p id="Applications"><h1>Applications</h1></p>
                
            <h3>Hierarchy: Orchid.Applications.Sigma</h3>
            <b>Description:</b> Sigma methods<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Applications.Sigma.Document.Small.png"><br>
            <b>Node:</b> Orchid.Applications.Sigma.Document<br>
            <i>(System.String)</i><br>
            <b>Description:</b> Open Sigma Estimate project file or create a new empty Sigma document <br>
            <br>
            <b>Input:</b> file --> Path and Filename for Sigma Estimate document (file) including extension!, default will create a new empty Sigma document<br>
            <b>Output:</b> document --> Sigma Estimate document<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Applications.Sigma.SetData.Small.png"><br>
            <b>Node:</b> Orchid.Applications.Sigma.SetData<br>
            <i>(System.Object,System.Collections.IList,System.Boolean,System.Collections.IList)</i><br>
            <b>Description:</b> Set Revit data in Sigma Estimate project<br>
            <br>
            <b>Input:</b> document --> Sigma Estimate document, default is the active Sigma project<br>
            <b>Input:</b> branch --> RootBranch root where data should be written (or None)<br>
            <b>Input:</b> clearing -->  --> Cleaning sub component(s)<br>
            <b>Input:</b> component --> Data from (Sigma) Component node<br>
            <b>Output:</b> watch --> Add a watch node to verify the data processing<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Applications.Sigma.Clearing.Small.png"><br>
            <b>Node:</b> Orchid.Applications.Sigma.Clearing<br>
            <i>(System.Object,System.Collections.IList)</i><br>
            <b>Description:</b> Clear a branch in Sigma Estimate for sub component<br>
            <br>
            <b>Input:</b> document --> Sigma Estimate document, default is the active Sigma project<br>
            <b>Input:</b> branch --> Branch where sub component is going to be cleaned<br>
            <b>Output:</b> watch --> Add a watch node to verify the data processing<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Applications.Sigma.Delete.Small.png"><br>
            <b>Node:</b> Orchid.Applications.Sigma.Delete<br>
            <i>(System.Object,System.Collections.IList)</i><br>
            <b>Description:</b> Delete a branch in Sigma Estimate<br>
            <br>
            <b>Input:</b> document --> Sigma Estimate document, default is the active Sigma project<br>
            <b>Input:</b> branch --> Branch to be deleted<br>
            <b>Output:</b> watch --> Add a watch node to verify the data processing<br>
            <br>
            <img src="nodeImg/Orchid.Revit.Applications.Sigma.Component.Small.png"><br>
            <b>Node:</b> Orchid.Applications.Sigma.Component<br>
            <i>(System.Collections.IList,System.Collections.IList,System.String,System.String,System.String,System.Double,System.Boolean)</i><br>
            <b>Description:</b> Create Sigma Estimate component data<br>
            <br>
            <b>Input:</b> componentTree --> List containing the structure as strings {"number","text"}. At least one 'level' is needed!<br>
            <b>Input:</b> element --> Element(s)<br>
            <b>Input:</b> parameterName --> Property identity field for Sigma<br>
            <b>Input:</b> revitUnit --> Element quantity (Pcs, Length, Area, Volume)<br>
            <b>Input:</b> sigmaUnit --> Unit identifier for Sigma<br>
            <b>Input:</b> sigmaRegulation --> Regulation for the Sigma Component<br>
            <b>Input:</b> instance --> Component as instances or summarized/nTrue select Data to be Instances, False select Data to be summarized<br>
            <b>Output:</b> component --> Component<br>
            <br>
            <img src="nodeImg/Orchid.Generic.Applications.Sigma.ComponentByQuantity.Small.png"><br>
            <b>Node:</b> Orchid.Applications.Sigma.ComponentByQuantity<br>
            <i>(System.Collections.IList,System.Collections.IList,System.String,System.Double,System.String,System.Double,System.Boolean)</i><br>
            <b>Description:</b> Create Sigma Estimate component data by quantity<br>
            <br>
            <b>Input:</b> componentTree --> List containing the structure as strings {"number","text"}. At least one 'level' is needed!<br>
            <b>Input:</b> element --> Element(s)<br>
            <b>Input:</b> parameterName --> Property identity field for Sigma<br>
            <b>Input:</b> quantity --> Quantity as numeric value<br>
            <b>Input:</b> sigmaUnit --> Unit identifier for Sigma<br>
            <b>Input:</b> sigmaRegulation --> Regulation for the Sigma Component<br>
            <b>Input:</b> instance --> Component as instances or summarized/nTrue select Data to be Instances, False select Data to be summarized<br>
            <b>Output:</b> component --> Component<br>

        </td></tr>
    </tbody></table>
  </center></body>
</html>
