# Orchid Dictionary

  
Orchid.Applications.Sigma  
Description: Sigma methods  
  
  
Node: Orchid.Applications.Sigma.Document  
(System.String)  
Description: Open Sigma Estimate project file or create a new empty Sigma document   
  
Input: filePath and Filename for Sigma Estimate document (file) including extension!, default will create a new empty Sigma document  
Output: documentSigma Estimate document  
  
Node: Orchid.Applications.Sigma.SetData  
(System.Object,System.Collections.IList,System.Boolean,System.Collections.IList)  
Description: Set Revit data in Sigma Estimate project  
  
Input: documentSigma Estimate document, default is the active Sigma project  
Input: branchRootBranch root where data should be written (or None)  
Input: clearingCleaning sub component(s)  
Input: componentData from (Sigma) Component node  
Output: watchAdd a watch node to verify the data processing  
  
Node: Orchid.Applications.Sigma.Clearing  
(System.Object,System.Collections.IList)  
Description: Clear a branch in Sigma Estimate for sub component  
  
Input: documentSigma Estimate document, default is the active Sigma project  
Input: branchBranch where sub component is going to be cleaned  
Output: watchAdd a watch node to verify the data processing  
  
Node: Orchid.Applications.Sigma.Delete  
(System.Object,System.Collections.IList)  
Description: Delete a branch in Sigma Estimate  
  
Input: documentSigma Estimate document, default is the active Sigma project  
Input: branchBranch to be deleted  
Output: watchAdd a watch node to verify the data processing  
  
Node: Orchid.Applications.Sigma.ComponentByQuantity  
(System.Collections.IList,System.Collections.IList,System.String,System.Double,System.String,System.Double,System.Boolean)  
Description: Create Sigma Estimate component data by quantity  
  
Input: componentTreeList containing the structure as strings {"number","text"}\nAt least one 'level' is needed!  
Input: elementElement(s)  
Input: parameterNameProperty identity field for Sigma  
Input: quantityQuantity as numeric value  
Input: sigmaUnitUnit identifier for Sigma  
Input: sigmaRegulationRegulation for the Sigma Component  
Input: instanceComponent as instances or summarized/nTrue select Data to be Instances, False select Data to be summarized  
Output: componentComponent  
  
  
Hierarchy: Orchid.Core.File  
Description: File methods for core processes  
  
  
Node: Orchid.Core.File.Rename  
(System.String,System.String,System.Collections.IList{System.String},System.Collections.IList{System.String})  
Description: Rename file  
  
Input: directoryThe directory path as string  
Input: extensionThe file extension  
Input: sourceNameThe name of the source file  
Input: targetNameThe name of the target file  
Output: fileFile  
  
  
Hierarchy: Orchid.Core.List  
Description: List methods for core processes  
  
  
Node: Orchid.Core.List.Clean  
(System.Collections.IList,System.Collections.IList)  
Description: Clean nD list  
  
Input: listList  
Input: searchForItem(s) to search for  
Output: listList  
  
Node: Orchid.Core.List.Replace  
(System.Collections.IList,System.Collections.IList,System.Object)  
Description: Replace item in nD list  
  
Input: listList  
Input: searchForItem(s) to search for  
Input: replaceWithReplacement value  
Output: listList  
  
Node: Orchid.Core.List.Sort  
(System.Collections.IList,System.Boolean)  
Description: Sort elements using the PC 'locale'. Sort elements recursively  
preserving elements types and elements structure.  
  
Input: listList of values  
Input: descendingReturn the list in descending order?  
Output: listList  
  
Node: Orchid.Core.List.SortNatural  
(System.Collections.IList,System.Boolean)  
Description: Sort elements using the PC 'locale'. Sort elements recursively  
preserving elements types and elements structure.Sort elements in natural  
sort order by splitting digits from string and add leading zeros.  
http://en.wikipedia.org/wiki/Natural_sort_order  
  
Input: listlist of values  
Input: descendingReturn the list in descending order?  
Output: listList  
  
Node: Orchid.Core.List.SortGroupByKey  
(System.Collections.IList,System.Collections.IList,System.Collections.IList)  
Description: Sort and group items into sub-lists based on their like key values  
  
Input: listList of items to group as sublists  
Input: keysKey values, one per item in the input list, used for grouping the items  
Input: sortedKeysSorted unique keys, used for grouping the items by their key  
Output: groupslist of sublists, with items grouped by like key values  
Output: unique keyskey value corresponding to each group  
<search>list;sort;group;sortbykey;groupbykey;</search>  
  
Node: Orchid.Core.List.IndexOf  
(System.Collections.IList,System.String)  
Description: Returns the index (the full path) of the member in nD list  
  
Input: listlist of values  
Input: elementElement  
Output: intList of indicies  
  
Node: Orchid.Core.List.GetItemAtIndex  
(System.Collections.IList,System.Collections.IList)  
Description: Get an item from the given list that's located at the specified index (the full path) in nD list  
  
Input: listlist to fetch an item from  
Input: indexindex of the item to be fetched  
Output: itemitem in the list at the given index  
  
Node: Orchid.Core.List.ReplaceItemAtIndex  
(System.Collections.IList,System.Collections.IList,System.Object)  
Description: Replace an item from the given list that's located at the specified index (the full path) in nD list  
  
Input: listlist to replace an item in  
Input: indexindex of the item to be replaced  
Input: itemthe item to insert  
Output: listList  
  
Node: Orchid.Core.List.FilterByKey  
(System.Collections.IList,System.Collections.IList,System.Collections.IList,System.Collections.IList)  
Description: Filter two list items based on common key values  
  
Input: list1Items from list 1  
Input: key1Keys from list 1  
Input: list2Items from list 2  
Input: key2Keys from list 2  
Output: listAListA  
Output: listBListB  
Output: keyKey  
  
Node: Orchid.Core.List.SummationByKey  
(System.Collections.IList,System.Collections.IList)  
Description: Summarize items and group by key values  
  
Input: listList of items as int and double to group and summarize as sublists  
Input: keysKey values, one per item in the input list, used for grouping the items  
Output: summarized groupslist of sublist, with items grouped and summarized by like key values  
Output: unique keyskey value corresponding to each group  
<search>list;group;summarize;summationbykey;</search>  
  
Node: Orchid.Core.List.GroupByEqual  
(System.Collections.IList)  
Description: Group items into sub-lists based on being equal  
  
Input: listList of items to group as sublists  
Output: groupslist of sublist, with items grouped by like key values  
Output: unique keyskey value corresponding to each group  
<search>list;group;equal;groupbyequal;</search>  
  
  
Hierarchy: Orchid.Core.Object  
Description: Objects methods for core processes  
  
  
Node: Orchid.Core.Object.Hashing  
(System.Object)  
Description: Input is transferred to output along with its hassing value.  
  
Input: elementelement  
Output: ElementElement  
Output: hashingHashing value  
  
  
Hierarchy: Orchid.Core.Scripting  
Description: Scripting methods for core processes  
  
  
Node: Orchid.Core.Scripting.DynamoPackagesPath  
Description: Get the path to the Dynamo package root folder.  
  
Output: stringPath  
  
Node: Orchid.Core.Scripting.DynamoDefinitionsPath  
Description: Get the path to the Dynamo definition root folder.  
  
Output: stringPath  
  
Node: Orchid.Core.Scripting.ScriptFileReader  
(System.String,System.String,System.Boolean)  
Description: Read 'script' file content, with refreshing option.  
  
Input: pathPath to file. Note: do not send a list of files as input!  
Input: fileFilename including file extension  
Input: refreshToggle true/false for refreshing  
Output: scriptScript  
  
  
Hierarchy: Orchid.Core.Directory  
Description: Directory methods for core processes  
  
  
Node: Orchid.Core.Directory.ContentsAll  
(System.String,System.String,System.Boolean)  
Description: Get the files in a directory and its subdirectories. Does not  
include hidden or readonly files (and thereby system files).  
Use string for extension type or * for all filetypes!  
  
Input: directoryDirectory to get contents of  
Input: searchStringSearch string used to filter results  
Input: deepSearchSearch option used to search in all subfolders  
Output: fileFile  


Hierarchy: Orchid.Applications.Sigma  
Description: Sigma methods (that needs RevitAPI)  
  
  
Node: Orchid.Applications.Sigma.Component  
(System.Collections.IList,System.Collections.IList,System.String,System.String,System.String,System.Double,System.Boolean)  
Description: Create Sigma Estimate component data  
  
Input: componentTree --> List containing the structure as strings {"number","text"}\nAt least one 'level' is needed!  
Input: element --> Element(s)  
Input: parameterName --> Property identity field for Sigma  
Input: revitUnit --> Element quantity (Pcs, Length, Area, Volume)  
Input: sigmaUnit --> Unit identifier for Sigma  
Input: sigmaRegulation --> Regulation for the Sigma Component  
Input: instance --> Component as instances or summarized/nTrue select Data to be Instances, False select Data to be summarized  
Output: component --> Component  
  
  
Hierarchy: Orchid.Core.Document  
Description: Document methods  
  
  
Node: Orchid.Core.Document.Current  
Description: Get current document  
  
Output: Document --> Autodesk.DB.Document  
  
Node: Orchid.Core.Document.Name  
(Autodesk.DB.Document)  
Description: Get the current document name  
  
Input: document --> The name of the document  
Output: string --> string  
  
Node: Orchid.Core.Document.BackgroundOpen  
(System.String)  
Description: Open documents in background  
  
Input: file --> File (path) to open in the background  
Output: Document --> Autodesk.DB.Document  
  
Node: Orchid.Core.Document.Save  
(Autodesk.DB.Document)  
Description: Save document  
  
Input: document --> Autodesk.DB.Document  
Output: Document --> Autodesk.DB.Document  
  
Node: Orchid.Core.Document.SaveAs  
(Autodesk.DB.Document,System.String)  
Description: SaveAs document  
  
Input: document --> Autodesk.DB.Document  
Input: name --> Name for the document incl. path  
Output: Document --> Autodesk.DB.Document  
  
Node: Orchid.Core.Document.Close  
(Autodesk.DB.Document,System.Boolean)  
Description: Close document  
  
Input: document --> Autodesk.DB.Document  
Input: save --> Save opened document?  
Output: watch --> Add a watch node to verify the data processing  
  
Node: Orchid.Core.Document.ImportImage  
(System.String)  
Description: Import Image into document  
  
Input: path --> Image path including file name and extension  
Output: ImageType --> ImageType  
  
  
Hierarchy: Orchid.Core.File  
Description: File methods for core processes  
  
  
Node: Orchid.Core.File.NewProject  
(System.Collections.IList{System.String},System.Collections.IList{System.String})  
Description: Create new project by name  
  
Input: file --> File(s), must be new project file name(s) incl. path  
Input: template --> Template(s) incl. path  
Output: watch --> Add a watch node to verify the data processing  
  
Node: Orchid.Core.File.SaveFamily  
(System.String,System.Collections.IList{Revit.Elements.Family},System.Boolean,System.Boolean)  
Description: Save family by name  
  
Input: path --> Path to save files(s)  
Input: family --> Family to be saved  
Input: subfolder --> Create subfolder by category?  
Input: overwrite --> Overwrite existing families?  
Output: watch --> Add a watch node to verify the data processing  
  
Node: Orchid.Core.File.LoadFamily  
(System.Collections.IList{System.String})  
Description: Load family by file name, same core process as FamilyDocument.LoadFamily  
  
Input: family --> Path to the family file(s)  
Output: Family --> Family  
  
Node: Orchid.Core.File.LoadFamily  
(System.Collections.IList{System.String},System.Collections.IList{System.String})  
Description: Open document and load family by path, existing families will be overwritten,  
and families is upgraded if needed. Documents will be saved and closed.  
  
Input: document --> Path to the documents file(s)  
Input: family --> Path to the family file(s)  
Output: Family --> Family  
  
  
Hierarchy: Orchid.Core.Object  
Description: Object methods  
  
  
Node: Orchid.Core.Object.ToAutodeskElement  
(Revit.Elements.Element)  
Description: Convert Dynamo elements to Autodesk Revit elements  
  
Input: element --> Revit.Elements.Element  
Output: Element --> Autodesk.DB.Element  
  
Node: Orchid.Core.Object.ToDynamoElement  
(Autodesk.DB.Element)  
Description: Convert Autodesk Revit elements to Dynamo elements  
  
Input: element --> Autodesk.DB.Element  
Output: Element --> Revit.Elements.Element  
  
  
Hierarchy: Orchid.Elements.Selection  
Description: Methods for selecting elements  
  
  
Node: Orchid.Elements.Selection.ElementHasMaterial  
(System.Collections.IList{Autodesk.DB.Document})  
Description: Get elements that has material quantities in document, return element grouped by category.  
  
Input: document --> Autodesk.DB.Document  
Output: Element --> Element  
Output: Category --> Category  
  
Node: Orchid.Elements.Selection.ElementByCategory  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList)  
Description:  Get all elements by category in document, return element grouped by category.  
  
Input: document --> Autodesk.DB.Document  
Input: category --> Category  
Output: Element --> Element  
Output: Category --> Category  
  
Node: Orchid.Elements.Selection.ElementByCategoryType  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})  
Description: Get all elements by category in document, return element grouped by category and category type.  
  
Input: document --> Autodesk.DB.Document  
Input: categoryType --> CategoryType  
Output: Element --> Element  
Output: Category --> Category  
Output: CategoryType --> CategoryType  
  
  
Hierarchy: Orchid.Elements.Family  
Description: FamilyType methods for elements  
  
  
Node: Orchid.Elements.Family.GetFamilyDocument  
(System.Collections.IList)  
Description: Open family document by family   
  
Input: family --> family  
Output: Document --> Autodesk.DB.Document  
  
  
Hierarchy: Orchid.Elements.FamilyType  
Description: FamilyType methods for elements  
  
  
Node: Orchid.Elements.FamilyType.GetFamilyDocument  
(System.Collections.IList)  
Description: Open family document by family type  
  
Input: familyType --> family types  
Output: Document --> Autodesk.DB.Document  
  
Node: Orchid.Elements.FamilyType.ByFamilyName  
(System.Collections.IList)  
Description: Create family type by name   
  
Input: familyName --> The name of the family type  
Output: FamilyType --> FamilyType  
  
  
Hierarchy: Orchid.Elements.Floor  
Description: Floor methods for elements  
  
  
Node: Orchid.Elements.Floor.SetAreaLoad  
(System.Collections.IList,System.Collections.IList,System.Collections.IList)  
Description: Set (structural) floor area load  
  
Input: element --> Element(s)  
Input: value --> Load value  
Input: areaLoadType --> AreaLoadType  
Output: value --> Load value  
  
  
Hierarchy: Orchid.Elements.Parameter  
Description: Methods for parameters  
  
  
Node: Orchid.Elements.Parameter.AddProjectParameter  
(System.Collections.IList{System.String},System.String,System.String,System.Boolean,System.Collections.IList{Revit.Elements.Category})  
Description: Add (create) project parameter by name. If the parameter exists in the project is the category binding being updated.  
  
Input: parameterName --> The name of the parameter to add  
Input: type --> Parameter Type  
Input: group --> Parameter Group  
Input: instance --> Is instance parameter, otherwise it's a type parameter  
Input: category --> Category(ies) the parameter applies to, If no category is supplied, all possible categories are selected  
  
Node: Orchid.Elements.Parameter.AddSharedParameter  
(System.Collections.IList{System.String},System.String,System.String,System.String,System.Boolean,System.Collections.IList{Revit.Elements.Category})  
Description: Add (create) shared parameter by name in the project. If the parameter exists in the project is the category binding being updated.  
  
Input: parameterName --> The name of the parameter to add  
Input: groupName --> Group of the parameter for shared parameters  
Input: type --> Parameter Type  
Input: group --> Parameter Group  
Input: instance --> Is instance parameter, otherwise it's a type parameter  
Input: category --> Category(ies) the parameter applies to, If no category is supplied, all possible categories are selected  
  
Node: Orchid.Elements.Parameter.ChangeCategory  
(System.Collections.IList{System.String},System.Boolean,System.Collections.IList{Revit.Elements.Category})  
Description: Change category binding for parameter by name in the project  
  
Input: parameterName --> The name of the parameter to delete  
Input: instance --> Is instance parameter, otherwise it's a type parameter  
Input: category --> Category(ies) to change the parameter binding to  
  
Node: Orchid.Elements.Parameter.DeleteParameter  
(System.Collections.IList{System.String})  
Description: Delete parameter by name in the project  
  
Input: parameterName --> The name of the parameter to delete  
  
  
Hierarchy: Orchid.Elements.SystemFamily  
Description: Methods for system families  
  
  
Node: Orchid.Elements.SystemFamily.SetCompoundLayerMaterial  
(System.Collections.IList,System.Collections.IList,System.Collections.IList)  
Description: Sets the material by index at a specified compound layer in a system  
family type that have a compound structure (walls, floors, roofs etc.).  
  
Input: elementType --> The name of the system family type  
Input: material --> The material (dynamo type)  
Input: index --> The index to set  
Output: ElementType --> FamilyType  
  
  
Hierarchy: Orchid.Elements.Boolean  
Description: Boolean methods for elements  
  
  
Node: Orchid.Elements.Boolean.Flipped  
(System.Collections.IList)  
Description: Get the element flip condition, output as boolean  
  
Input: element --> List of elements  
Output: bool --> List of booleans  
  
Node: Orchid.Elements.Boolean.HandFlipped  
(System.Collections.IList)  
Description: Get the element hand flip condition, output as boolean  
  
Input: element --> List of elements  
Output: bool --> List of booleans  
  
Node: Orchid.Elements.Boolean.FaceFlipped  
(System.Collections.IList)  
Description: Get the element face flip condition, output as boolean  
  
Input: element --> List of elements  
Output: bool --> List of booleans  
  
  
Hierarchy: Orchid.Elements.Element  
Description: Methods for elements  
  
  
Node: Orchid.Elements.Element.Flipped  
(System.Collections.IList)  
Description: Get the element flip condition, output as element  
  
Input: element --> List of elements  
Output: true --> List of flipped elements  
Output: false --> List of not flipped elements  
  
Node: Orchid.Elements.Element.HandFlipped  
(System.Collections.IList)  
Description: Get the element hand flip condition, output as element  
  
Input: element --> List of elements  
Output: true --> List of flipped elements  
Output: false --> List of not flipped elements  
  
Node: Orchid.Elements.Element.FaceFlipped  
(System.Collections.IList)  
Description: Get the element face flip condition, output as element  
  
Input: element --> List of elements  
Output: true --> List of flipped elements  
Output: false --> List of not flipped elements  
  
Node: Orchid.Elements.Element.Delete  
(System.Collections.IList)  
Description: Delete elements  
  
Input: element -->   
Output: watch --> Add a watch node to verify the data processing  
  
Node: Orchid.Elements.Element.MaterialDensity  
(System.Collections.IList)  
Description: Get material density, return physical and thermal values in SI unit (kg/m3)  
  
Input: material -->   
Output: physical --> Physical value  
Output: thermal --> Thermal value  
Output: name --> Name as string  
  
Node: Orchid.Elements.Element.SetAnalyticalLocation  
(System.Collections.IList,System.String)  
Description: Set (structural) element analytical location  
  
Input: element --> Element(s)  
Input: location --> Element analytical location  
Output: Element --> Analytical floor element  
  
  
Hierarchy: Orchid.FamilyDocument.Document  
Description: Families methods for family documents  
  
  
Node: Orchid.FamilyDocument.Document.LoadFamily  
(System.Collections.IList{Autodesk.DB.Document})  
Description: Load family by file name, same core process as File.LoadFamily  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
Node: Orchid.FamilyDocument.Document.AddLookupTable  
(System.Collections.IList{Autodesk.DB.Document},System.String)  
Description: Load lookup file by name  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: file --> Lookup file (path) to load.  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
Node: Orchid.FamilyDocument.Document.GetCategory  
(System.Collections.IList{Autodesk.DB.Document})  
Description: Get the family document category.  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
Output: Category --> Gategory  
  
Node: Orchid.FamilyDocument.Document.SetCategory  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList)  
Description: Set the family document category.  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: category --> Gategory as string  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
  
Hierarchy: Orchid.FamilyDocument.Family  
Description: Families methods for families  
  
  
Node: Orchid.FamilyDocument.Family.GetNested  
(System.Collections.IList{Autodesk.DB.Document})  
Description: Get nested family in the familyDocument  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
Output: Family --> Autodesk.DB.Family  
  
  
Hierarchy: Orchid.FamilyDocument.FamilyType  
Description: Families methods for family types  
  
  
Node: Orchid.FamilyDocument.FamilyType.Current  
Description: Get the current family type  
  
Output: FamilyType --> Autodesk.DB.FamilyType  
  
Node: Orchid.FamilyDocument.FamilyType.Name  
(Autodesk.DB.FamilyType)  
Description: Get the family type name  
  
Input: familyType --> The name of the family type  
Output: string --> string  
  
Node: Orchid.FamilyDocument.FamilyType.All  
(System.Collections.IList{Autodesk.DB.Document})  
Description: Get all family types  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
Output: FamilyType --> List of family type  
  
Node: Orchid.FamilyDocument.FamilyType.Create  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})  
Description: Create family type by name. If no input to name is provided,  
then a default family type will be created named as the familyDocument.  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: name --> The family type name  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
Node: Orchid.FamilyDocument.FamilyType.Rename  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.String})  
Description: Rename family type by name  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: sourceName --> The name of the source family type  
Input: targetName --> The name of the target family type  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
Node: Orchid.FamilyDocument.FamilyType.Delete  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})  
Description: Delete family type by name  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: familyType --> The name of the family type to delete  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
Node: Orchid.FamilyDocument.FamilyType.GetNested  
(System.Collections.IList{Autodesk.DB.Document})  
Description: Get nested family in the familyDocument  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
Output: FamilyType --> Autodesk.DB.FamilySymbol  
  
  
Hierarchy: Orchid.FamilyDocument.Formula  
Description: Families methods for formulas  
  
  
Node: Orchid.FamilyDocument.Formula.GetValue  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})  
Description: Get family formula value by parameter name  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: parameterName --> The name of the parameter to get  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
Output: formula --> Formula as string  
  
Node: Orchid.FamilyDocument.Formula.SetValue  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.Object})  
Description: Set family formula value by parameter name. Please notice a default type must exist!  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: parameterName --> The name of the parameter to set  
Input: value --> The value  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
Node: Orchid.FamilyDocument.Formula.Remove  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})  
Description: Remove family formula value by name  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: parameterName --> The name of the parameter to remove formula  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
  
Hierarchy: Orchid.FamilyDocument.Parameter  
Description: Families methods for parameters  
  
  
Node: Orchid.FamilyDocument.Parameter.Parameters  
(System.Collections.IList{Autodesk.DB.Document})  
Description: Obtain all of the Parameters from the family document, sorted by Name.  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
Output: Parameter --> Parameter  
  
Node: Orchid.FamilyDocument.Parameter.AddParameter  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.String,System.String,System.String,System.Boolean,System.Boolean)  
Description: Add (create) parameter by name  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: parameterName --> The name of the parameter to create  
Input: type --> Parameter Type  
Input: group --> Parameter Group  
Input: tooltip --> Tooltip for the parameter  
Input: instance --> Is instance parameter, otherwise it's a type parameter  
Input: reporting --> Is reporting parameter. Is only available to Length and Angle parameters!  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
Node: Orchid.FamilyDocument.Parameter.AddParameter  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},Revit.Elements.Category,System.String,System.String,System.Boolean,System.Boolean)  
Description: Add (create) parameter by name  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: parameterName --> The name of the parameter to create  
Input: category --> Category for Family Type as Parameter Type  
Input: group --> Parameter Group  
Input: tooltip --> Tooltip for the parameter  
Input: instance --> Is instance parameter, otherwise it's a type parameter  
Input: reporting --> Is reporting parameter. Is only available to Length and Angle parameters!  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
Node: Orchid.FamilyDocument.Parameter.AddSharedParameter  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.String,System.String,System.String,System.String,System.Boolean,System.Boolean)  
Description: Add (create) shared parameter by name  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: parameterName --> The name of the parameter to add  
Input: groupName --> Group of the parameter for the shared parameter  
Input: type --> Parameter Type  
Input: group --> Parameter Group  
Input: tooltip --> Tooltip for the parameter  
Input: instance --> Is instance parameter, otherwise it's a type parameter  
Input: reporting --> Is reporting parameter. Is only available to Length and Angle parameters!  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
Node: Orchid.FamilyDocument.Parameter.GetValue  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.String})  
Description: Get family parameter value by parameter name  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: familyType --> The name of the family type  
Input: parameterName --> The name of the parameter to get  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
Output: valueByType --> Value by familyType  
Output: valueByParameter --> Value by parameterName  
  
Node: Orchid.FamilyDocument.Parameter.SetValue  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.String},System.Collections.IList)  
Description: Set family parameter value by parameter name. Please notice a default type must exist!  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: familyType --> The name of the family type  
Input: parameterName --> The name of the parameter to set  
Input: value --> The value to set  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
Node: Orchid.FamilyDocument.Parameter.Rename  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String},System.Collections.IList{System.String})  
Description: Rename family parameter by parameter name  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: sourceName --> The name of the source parameter  
Input: targetName --> The name of the target parameter  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
Node: Orchid.FamilyDocument.Parameter.Delete  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})  
Description: Delete family parameter by parameter name  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: parameterName --> The name of the parameter to delete  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
  
Node: Orchid.FamilyDocument.Parameter.IsReporting  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{System.String})  
Description: Verify if parameter is a reporting parameter  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: parameterName --> The name of the parameter to verify  
Output: bool --> List of booleans  
  
Node: Orchid.FamilyDocument.Parameter.Associate  
(System.Collections.IList{Autodesk.DB.Document},System.Collections.IList{Revit.Elements.Element},System.Collections.IList,System.Collections.IList)  
Description: Associate document parameter with nested family parameter  
  
Input: familyDocument --> Family document (rfa) as Autodesk.DB.Document  
Input: familyType --> Nested element (family type) in the familyDocument  
Input: documentParameter --> The name of the familyDocument parameter to be associated  
Input: familyParameter --> The name of the nested element parameter to be associated  
Output: Document --> Family document (rfa) as Autodesk.DB.Document  
