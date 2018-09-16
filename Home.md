 # Orchid Dictionary  
  
### Hierarchy: Orchid.Applications.Sigma  
Description: Sigma methods  
  
  
<img src="nodeImg/Orchid.Generic.Applications.Sigma.Document.Small.png" />   
Node: Orchid.Applications.Sigma.Document  
(System.String)  
Description: Open Sigma Estimate project file or create a new empty Sigma document   
  
Input: filePath and Filename for Sigma Estimate document (file) including extension!, default will create a new empty Sigma document  
Output: documentSigma Estimate document  
  
<img src="nodeImg/Orchid.Generic.Applications.Sigma.SetData.Small.png" />   
Node: Orchid.Applications.Sigma.SetData  
(System.Object,System.Collections.IList,System.Boolean,System.Collections.IList)  
Description: Set Revit data in Sigma Estimate project  
  
Input: documentSigma Estimate document, default is the active Sigma project  
Input: branchRootBranch root where data should be written (or None)  
Input: clearingCleaning sub component(s)  
Input: componentData from (Sigma) Component node  
Output: watchAdd a watch node to verify the data processing  
  
<img src="nodeImg/Orchid.Generic.Applications.Sigma.Clearing.Small.png" />   
Node: Orchid.Applications.Sigma.Clearing  
(System.Object,System.Collections.IList)  
Description: Clear a branch in Sigma Estimate for sub component  
  
Input: documentSigma Estimate document, default is the active Sigma project  
Input: branchBranch where sub component is going to be cleaned  
Output: watchAdd a watch node to verify the data processing  
  
<img src="nodeImg/Orchid.Generic.Applications.Sigma.Delete.Small.png" />   
Node: Orchid.Applications.Sigma.Delete  
(System.Object,System.Collections.IList)  
Description: Delete a branch in Sigma Estimate  
  
Input: documentSigma Estimate document, default is the active Sigma project  
Input: branchBranch to be deleted  
Output: watchAdd a watch node to verify the data processing  
  
<img src="nodeImg/Orchid.Generic.Applications.Sigma.ComponentByQuantity.Small.png" />   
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
  
  
### Hierarchy: Orchid.Core.File  
Description: File methods for core processes  
  
  
<img src="nodeImg/Orchid.Generic.Core.File.Rename.Small.png" />   
Node: Orchid.Core.File.Rename  
(System.String,System.String,System.Collections.IList{System.String},System.Collections.IList{System.String})  
Description: Rename file  
  
Input: directoryThe directory path as string  
Input: extensionThe file extension  
Input: sourceNameThe name of the source file  
Input: targetNameThe name of the target file  
Output: fileFile  
  
  
### Hierarchy: Orchid.Core.List  
Description: List methods for core processes  
  
  
<img src="nodeImg/Orchid.Generic.Core.List.Clean.Small.png" />   
Node: Orchid.Core.List.Clean  
(System.Collections.IList,System.Collections.IList)  
Description: Clean nD list  
  
Input: listList  
Input: searchForItem(s) to search for  
Output: listList  
  
<img src="nodeImg/Orchid.Generic.Core.List.Replace.Small.png" />   
Node: Orchid.Core.List.Replace  
(System.Collections.IList,System.Collections.IList,System.Object)  
Description: Replace item in nD list  
  
Input: listList  
Input: searchForItem(s) to search for  
Input: replaceWithReplacement value  
Output: listList  
  
<img src="nodeImg/Orchid.Generic.Core.List.Sort.Small.png" />   
Node: Orchid.Core.List.Sort  
(System.Collections.IList,System.Boolean)  
Description: Sort elements using the PC 'locale'. Sort elements recursively preserving elements types and elements structure.  
  
Input: listList of values  
Input: descendingReturn the list in descending order?  
Output: listList  
  
<img src="nodeImg/Orchid.Generic.Core.List.SortNatural.Small.png" />   
Node: Orchid.Core.List.SortNatural  
(System.Collections.IList,System.Boolean)  
Description: Sort elements using the PC 'locale'. Sort elements recursively  
preserving elements types and elements structure.Sort elements in natural  
sort order by splitting digits from string and add leading zeros.  
http://en.wikipedia.org/wiki/Natural_sort_order  
  
Input: listlist of values  
Input: descendingReturn the list in descending order?  
Output: listList  
  
<img src="nodeImg/Orchid.Generic.Core.List.SortGroupByKey.Small.png" />   
Node: Orchid.Core.List.SortGroupByKey  
(System.Collections.IList,System.Collections.IList,System.Collections.IList)  
Description: Sort and group items into sub-lists based on their like key values  
  
Input: listList of items to group as sublists  
Input: keysKey values, one per item in the input list, used for grouping the items  
Input: sortedKeysSorted unique keys, used for grouping the items by their key  
Output: groupslist of sublists, with items grouped by like key values  
Output: unique keyskey value corresponding to each group  
<search>list;sort;group;sortbykey;groupbykey;</search>  
  
<img src="nodeImg/Orchid.Generic.Core.List.IndexOf.Small.png" />   
Node: Orchid.Core.List.IndexOf  
(System.Collections.IList,System.String)  
Description: Returns the index (the full path) of the member in nD list  
  
Input: listlist of values  
Input: elementElement  
Output: intList of indicies  
  
<img src="nodeImg/Orchid.Generic.Core.List.GetItemAtIndex.Small.png" />   
Node: Orchid.Core.List.GetItemAtIndex  
(System.Collections.IList,System.Collections.IList)  
Description: Get an item from the given list that's located at the specified index (the full path) in nD list  
  
Input: listlist to fetch an item from  
Input: indexindex of the item to be fetched  
Output: itemitem in the list at the given index  
  
<img src="nodeImg/Orchid.Generic.Core.List.ReplaceItemAtIndex.Small.png" />   
Node: Orchid.Core.List.ReplaceItemAtIndex  
(System.Collections.IList,System.Collections.IList,System.Object)  
Description: Replace an item from the given list that's located at the specified index (the full path) in nD list  
  
Input: listlist to replace an item in  
Input: indexindex of the item to be replaced  
Input: itemthe item to insert  
Output: listList  
  
<img src="nodeImg/Orchid.Generic.Core.List.FilterByKey.Small.png" />   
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
  
<img src="nodeImg/Orchid.Generic.Core.List.SummationByKey.Small.png" />   
Node: Orchid.Core.List.SummationByKey  
(System.Collections.IList,System.Collections.IList)  
Description: Summarize items and group by key values  
  
Input: listList of items as int and double to group and summarize as sublists  
Input: keysKey values, one per item in the input list, used for grouping the items  
Output: summarized groupslist of sublist, with items grouped and summarized by like key values  
Output: unique keyskey value corresponding to each group  
<search>list;group;summarize;summationbykey;</search>  
  
<img src="nodeImg/Orchid.Generic.Core.List.GroupByEqual.Small.png" />   
Node: Orchid.Core.List.GroupByEqual  
(System.Collections.IList)  
Description: Group items into sub-lists based on being equal  
  
Input: listList of items to group as sublists  
Output: groupslist of sublist, with items grouped by like key values  
Output: unique keyskey value corresponding to each group  
<search>list;group;equal;groupbyequal;</search>  
  
  
### Hierarchy: Orchid.Core.Object  
Description: Objects methods for core processes  
  
  
<img src="nodeImg/Orchid.Generic.Core.Object.Hashing.Small.png" />   
Node: Orchid.Core.Object.Hashing  
(System.Object)  
Description: Input is transferred to output along with its hassing value.  
  
Input: elementelement  
Output: ElementElement  
Output: hashingHashing value  
  
  
### Hierarchy: Orchid.Core.Scripting  
Description: Scripting methods for core processes  
  
  
<img src="nodeImg/Orchid.Generic.Core.Scripting.DynamoPackagesPath.Small.png" />   
Node: Orchid.Core.Scripting.DynamoPackagesPath  
Description: Get the path to the Dynamo package root folder.  
  
Output: stringPath  
  
<img src="nodeImg/Orchid.Generic.Core.Scripting.DynamoDefinitionsPath.Small.png" />   
Node: Orchid.Core.Scripting.DynamoDefinitionsPath  
Description: Get the path to the Dynamo definition root folder.  
  
Output: stringPath  
  
<img src="nodeImg/Orchid.Generic.Core.Scripting.ScriptFileReader.Small.png" />   
Node: Orchid.Core.Scripting.ScriptFileReader  
(System.String,System.String,System.Boolean)  
Description: Read 'script' file content, with refreshing option.  
  
Input: pathPath to file. Note: do not send a list of files as input!  
Input: fileFilename including file extension  
Input: refreshToggle true/false for refreshing  
Output: scriptScript  
  
  
### Hierarchy: Orchid.Core.Directory  
Description: Directory methods for core processes  
  
  
<img src="nodeImg/Orchid.Generic.Core.Directory.ContentsAll.Small.png" />   
Node: Orchid.Core.Directory.ContentsAll  
(System.String,System.String,System.Boolean)  
Description: Get the files in a directory and its subdirectories. Does not  
include hidden or readonly files (and thereby system files).  
Use string for extension type or * for all filetypes!  
  
Input: directoryDirectory to get contents of  
Input: searchStringSearch string used to filter results  
Input: deepSearchSearch option used to search in all subfolders  
Output: fileFile  
  
  