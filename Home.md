This claims provider for SharePoint 2013 leverages [Azure AD Graph Client Library](http://www.nuget.org/packages/Microsoft.Azure.ActiveDirectory.GraphClient/) to query Azure Active Directory from the people picker. It also gets the groups of Azure users to augment their SAML token, so that permission can be granted on Azure groups.

![People picker with AzureCP](https://cloud.githubusercontent.com/assets/8788631/9786028/28938be0-57b7-11e5-8119-ea759f5c508e.png)

# Features
It is highly customizable through administration pages added in Central administration/Security:
- Connect to multiple Azure AD tenants in parallel (multi-threaded queries). 
- Customize display of permissions. 
- Populate properties of users when they are added from the people picker. 
- Customize list of claim types, and their mapping with Azure AD users or groups. 
- Augment Azure AD users with their group membership. 
- Set a keyword to bypass Azure AD lookup. E.g. input "extuser:partner@contoso.com" directly creates permission "partner@contoso.com" on claim type set for this. 
- Supports rehydration for provider hosted apps. 

# Important - Limitations
Due to limitations of SharePoint API, do not associate AzureCP with more than 1 SPTrustedIdentityTokenIssuer.

If a SharePoint server does not have SharePoint service "Microsoft SharePoint Foundation Web Application" started, AzureCP.dll assembly and its dependent assemblies will not be deployed in its GAC. In that case, you must manually add them (assemblies can be extracted from wsp file by changing its extension to .cab). In SharePoint 2013 (.NET 4.5), the GAC is located in C:\Windows\Microsoft.NET\assembly.

# How to install AzureCP
Install and deploy the solution (that will automatically activate the "AzureCP" farm feature):

	Add-SPSolution "PATH TO WSP FILE"
	Install-SPSolution -Identity "AzureCP.wsp" -GACDeployment

At this point AzureCP is inactive and it must be associated to a SPTrustedIdentityTokenIssuer:

	$trust = Get-SPTrustedIdentityTokenIssuer "SPTRUST NAME"
	$trust.ClaimProviderName = "AzureCP"
	$trust.Update()

Finally, AzureCP must be registered as an application in Azure Active Directory to be able to query it, with permission "Read directory data".  
[This article](https://github.com/AzureADSamples/ConsoleApp-GraphAPI-DotNet) explains how to register the app (start from Step 3).

Once the app is created in Azure AD, information can be entered in Central Administration > Security > AzureCP Glogal configuration > "New Azure tenant" section.

# Claims supported
Azure AD binds the property UserPrincipalName (which identifies the user) to claim type "_http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name_". Unfortunately this claim type is reserved by SharePoint and cannot be used.

So the STS (which can be ACS, ADFS or any other 3rd party STS) must transform this claim type into another one.  
By default, AzureCP assumes it will be transformed to either "_http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress_" or "_http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn_", but this is entirely configurable in administration pages.

Default mapping between claim type and user/role properties is the following:
- http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress: **UserPrincipalName**
- http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn: **UserPrincipalName**
- http://schemas.microsoft.com/ws/2008/06/identity/claims/role: **DisplayName** (of Group object) 
- Following properties are also queried: **DisplayName, GivenName, Surname**
- Following properties are used as metadata for the permission created: **Mail, Mobile**

AzureCP can augment Azure AD users with their group membership. This is configurable and enabled by default. Groups are stored in claim type "_http://schemas.microsoft.com/ws/2008/06/identity/claims/role_", but this can be changed. However there can be only 1 claim type used for the roles, otherwise augmentation will be disabled.

# How to update AzureCP
Run Update-SPSolution cmdlet to start a timer job that that will deploy the update. You can monitor the progression in farm solutions page in central administration.

	Update-SPSolution -GACDeployment -Identity "AzureCP.wsp" -LiteralPath "PATH TO WSP FILE"

Then run iisreset on each server. This is mandatory to ensure that all w3wp processes, including SecurityTokenServiceApplicationPool, get restarted (this one is not restarted by solution update process).

# How to remove AzureCP
For an unknown reason, randomly SharePoint 2013 doesn’t uninstall correctly the solution because it removes assembly from the GAC before calling the feature receiver... When this happens, the claims provider is not removed and that causes issues when you re-install it.  
To uninstall safely, deactivate the farm feature before retracting the solution:

	Disable-SPFeature -identity "AzureCP"
	Uninstall-SPSolution -Identity "AzureCP.wsp"
	Remove-SPSolution -Identity "AzureCP.wsp"

