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
