---
{"title": "Introduction to Active Directory Replication and Topology Management Using Windows PowerShell (Level 100)", "url": "https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/powershell/introduction-to-active-directory-replication-and-topology-management-using-windows-powershell--level-100-", "retrieved": "2026-12-02", "license": "CC-BY-4.0"}
---

# Introduction to Active Directory Replication and Topology Management Using Windows PowerShell (Level 100)

-   Applies to: ✅ [Windows Server 2025](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info), ✅ [Windows Server 2022](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info), ✅ [Windows Server 2019](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info), ✅ [Windows Server 2016](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info)

Windows PowerShell for Active Directory includes the ability to manage replication, sites, domains and forests, domain controllers, and partitions. Users of prior management tools such as the Active Directory Sites and Services snap-in and repadmin.exe will notice that similar functionality is now available from within the Windows PowerShell for Active Directory context. In addition, the cmdlets are compatible with the existing Windows PowerShell for Active Directory cmdlets, thus creating a streamlined experience and allowing customers to easily create automation scripts.

Note

The Windows PowerShell for Active Directory replication and topology cmdlets are available in the following environments:

-   Windows Server 2012 domain controller
-   Windows Server 2012 with the Remote Server Administration Tools for AD DS and AD LDS installed.
-   Windows® 8 with the Remote Server Administration Tools for AD DS and AD LDS installed.

[](#installing-the-active-directory-module-for-windows-powershell)

## Installing the Active Directory Module for Windows PowerShell {#installing-the-active-directory-module-for-windows-powershell .heading-anchor}

The Active Directory Module for Windows PowerShell is installed by default when the AD DS server role is installed on a server that runs Windows Server 2012 . No additional steps are required other than adding the server role. You can also install the Active Directory Module on a server that runs Windows Server 2012 by installing the Remote Server Administration Tools, and you can install the Active Directory Module on a computer running Windows 8 by downloading and installing the [Remote Server Administrative Tools (RSAT)](https://www.microsoft.com/download/details.aspx?id=28972). See [Instructions](https://www.microsoft.com/download/details.aspx?id=28972)for installation steps.

[](#scenarios-for-testing-windows-powershell-for-active-directory-replication-and-topology-management-cmdlets)

## Scenarios for testing Windows PowerShell for Active Directory replication and topology management cmdlets {#scenarios-for-testing-windows-powershell-for-active-directory-replication-and-topology-management-cmdlets .heading-anchor}

The following scenarios are designed for administrators to familiarize themselves with the new management cmdlets:

-   Get a list of all domain controllers and their corresponding sites

-   Manage replication topology

-   View replication status and information

[](#lab-requirements)

## Lab Requirements {#lab-requirements .heading-anchor}

-   Two Windows Server 2012 domain controllers: **DC1** and **DC2** that are part of the contoso.com domain and reside in the CORPORATE site within that domain.

[](#view-domain-controllers-and-their-sites)

## View domain controllers and their sites {#view-domain-controllers-and-their-sites .heading-anchor}

In this step, you will use the Active Directory Module for Windows PowerShell to view the existing domain controllers and the replication topology for the domain.

To complete the steps in the following procedures, you must be a member of the Domain Admins group or have equivalent permissions.

[](#to-view-all-active-directory-sites)

#### To view all Active Directory sites {#to-view-all-active-directory-sites .heading-anchor}

1.  On **DC1**, click **Windows PowerShell** on the taskbar.

2.  Type the following command:

    `Get-ADReplicationSite -Filter *`

    This returns detailed information about each site. The `Filter` parameter is used throughout Active Directory PowerShell cmdlets to limit the list of objects returned. In this case, the asterisk (\*) indicates all site objects.

    Tip

    You can use the Tab key to auto-complete commands in Windows PowerShell.

    Example: Type `Get-ADRep` and press Tab multiple times to skip through the matching commands until you reach `Get-ADReplicationSite`. Auto-complete also works for parameter names such as `Filter`.

    To format the output from the `Get-ADReplicationSite` command as a table and limit the display to specific fields, you can pipe the output to the `Format-Table` command (or \"`ft`\" for short):

    `Get-ADReplicationSite -Filter * | ft Name`

    This returns a shorter version of the site list, including only the Name field.

[](#to-produce-a-table-of-all-domain-controllers)

#### To produce a table of all domain controllers {#to-produce-a-table-of-all-domain-controllers .heading-anchor}

-   Type the following command at the **Active Directory module for Windows PowerShell** prompt:

    `Get-ADDomainController -Filter * | ft Hostname,Site`

    This command returns the domain controllers host name as well as their site associations.

[](#manage-replication-topology)

## Manage replication topology {#manage-replication-topology .heading-anchor}

In the previous step, after running the command, `Get-ADDomainController -Filter * | ft Hostname,Site`, **DC2** was listed as part of the **CORPORATE** site. In the procedures below, you will create a new branch office site, **BRANCH1**, create a new site link, set the site link cost and replication frequency and then move **DC2** to **BRANCH1**.

To complete the steps in the following procedures, you must be a member of the Domain Admins group or have equivalent permissions.

[](#to-create-a-new-site)

#### To create a new site {#to-create-a-new-site .heading-anchor}

-   Type the following command at the **Active Directory module for Windows PowerShell** prompt:

    `New-ADReplicationSite BRANCH1`

    This command creates the new branch office site, branch1.

[](#to-create-a-new-site-link)

#### To create a new site link {#to-create-a-new-site-link .heading-anchor}

-   Type the following command at the **Active Directory module for Windows PowerShell** prompt:

    `New-ADReplicationSiteLink 'CORPORATE-BRANCH1' -SitesIncluded CORPORATE,BRANCH1 -OtherAttributes @{'options'=1}`

    This command created the site link to **BRANCH1** and turned on the change notification process.

    Tip

    Use Tab to auto-complete parameter names such as `-SitesIncluded` and `-OtherAttributes` rather than typing them out manually.

[](#to-set-the-site-link-cost-and-replication-frequency)

#### To set the site link cost and replication frequency {#to-set-the-site-link-cost-and-replication-frequency .heading-anchor}

-   Type the following command at the **Active Directory module for Windows PowerShell** prompt:

    `Set-ADReplicationSiteLink CORPORATE-BRANCH1 -Cost 100 -ReplicationFrequencyInMinutes 15`

    This command sets the site link cost to **BRANCH1** at **100** and set the replication frequency with the site to **15 minutes**.

[](#to-move-a-domain-controller-to-a-different-site)

#### To move a domain controller to a different site {#to-move-a-domain-controller-to-a-different-site .heading-anchor}

-   Type the following command at the **Active Directory module for Windows PowerShell** prompt:

    `Get-ADDomainController DC2 | Move-ADDirectoryServer -Site BRANCH1`

    This command moves the domain controller, **DC2** to the **BRANCH1** site.

[](#verification)

### Verification {#verification .heading-anchor}

[](#to-verify-site-creation-new-site-link-and-cost-and-replication-frequency)

##### To verify site creation, new site link, and cost and replication frequency {#to-verify-site-creation-new-site-link-and-cost-and-replication-frequency .heading-anchor}

-   Click **Server Manager**, click **Tools** and then click **Active Directory Sites and Services** and verify the following:

    Verify that the **BRANCH1** site contains all of the correct values from the Windows PowerShell commands.

    Verify the **CORPORATE-BRANCH1** site link is created and connects the **BRANCH1** and **CORPORATE** sites.

    Verify **DC2** is now in the **BRANCH1** site. Alternatively, you can open the **Active Directory Module for Windows PowerShell** and type the following command to verify **DC2** is now in the **BRANCH1** site: `Get-ADDomainController -Filter * | ft Hostname,Site`.

[](#view-replication-status-information)

## View replication status information {#view-replication-status-information .heading-anchor}

In the following procedures, you will use one of the Windows PowerShell for Active Directory replication and management cmdlets, `Get-ADReplicationUpToDatenessVectorTable DC1`, to produce a simple replication report using the up-to-dateness vector table maintained by each domain controller. This up-to-dateness vector table keeps track of the highest originating write USN seen from each domain controller in the forest.

To complete the steps in the following procedures, you must be a member of the Domain Admins group or have equivalent permissions.

[](#to-view-the-up-to-dateness-vector-table-for-a-single-domain-controller)

#### To view the up-to-dateness vector table for a single domain controller {#to-view-the-up-to-dateness-vector-table-for-a-single-domain-controller .heading-anchor}

1.  Type the following command at the **Active Directory module for Windows PowerShell** prompt:

    `Get-ADReplicationUpToDatenessVectorTable DC1`

    This shows a list of the highest USNs seen by **DC1** for every domain controller in the forest. The **Server** value refers to the server maintaining the table, in this case **DC1**. The **Partner** value refers to the replication partner (direct or indirect) on which changes were made. The UsnFilter value is the highest USN seen by **DC1** from Partner. If a new domain controller is added to the forest, it will not appear in **DC1**\'s table until **DC1** receives a change that originated from the new domain.

[](#to-view-the-up-to-dateness-vector-table-for-all-domain-controllers-in-a-domain)

#### To view the up-to-dateness vector table for all domain controllers in a domain {#to-view-the-up-to-dateness-vector-table-for-all-domain-controllers-in-a-domain .heading-anchor}

1.  Type the following command at the Active Directory module for Windows PowerShell prompt:

    `Get-ADReplicationUpToDatenessVectorTable * | sort Partner,Server | ft Partner,Server,UsnFilter`

    This command replaces **DC1** with `*`, thus collecting the up-to-dateness vector table data from all domain controllers. The data is sorted by **Partner** and **Server** and then displayed in a table.

    The sorting allows you to easily compare the last USN seen by each domain controller for a given replication partner. This is a quick way to check that replication is occurring across your environment. If replication is working correctly, the UsnFilter values reported for a given replication partner should be fairly similar across all domain controllers.

[](#see-also)

## See Also {#see-also .heading-anchor}

[Advanced Active Directory Replication and Topology Management Using Windows PowerShell (Level 200)](advanced-active-directory-replication-and-topology-management-using-windows-powershell--level-200-)

Reading mode disabled

------------------------------------------------------------------------

## Feedback {#ms--feedback .title .is-3}

Was this page helpful?

No

Need help with this topic?

Want to try using Ask Learn to clarify or guide you through this topic?

------------------------------------------------------------------------

## Additional resources {#ms--additional-resources-mobile-heading .title .is-3}

Documentation

-   [Advanced Active Directory Replication and Topology Management Using Windows PowerShell (Level 200)](/en-us/windows-server/identity/ad-ds/manage/powershell/advanced-active-directory-replication-and-topology-management-using-windows-powershell--level-200-?source=recommendations)

    Learn more about: Advanced Active Directory Replication and Topology Management Using Windows PowerShell (Level 200)

-   [Active Directory Replication Concepts](/en-us/windows-server/identity/ad-ds/get-started/replication/active-directory-replication-concepts?source=recommendations)

    Learn more about: Active Directory Replication Concepts

-   [Active Directory Domain Services Replication Priority Boost](/en-us/windows-server/identity/ad-ds/manage/replication-priority-boost?source=recommendations)

    Learn about what the Active Directory Domain Services Replication Priority Boost feature is and how to manage it.

-   [Locating Active Directory Domain Controllers in Windows and Windows Server](/en-us/windows-server/identity/ad-ds/manage/dc-locator?source=recommendations)

    Learn how domain controllers are located in Windows and Windows Server using the DC locator algorithm.

-   [Troubleshooting Active Directory Replication Problems](/en-us/windows-server/identity/ad-ds/manage/troubleshoot/troubleshooting-active-directory-replication-problems?source=recommendations)

    Learn more about: Troubleshooting Active Directory Replication Problems

-   [Diagnose AD replication failures - Windows Server](/en-us/troubleshoot/windows-server/active-directory/diagnose-replication-failures?source=recommendations)

    Describes how to diagnose Active Directory replication failures.

Training

Module

[Troubleshoot Active Directory - Training](/en-us/training/modules/troubleshoot-active-directory/?source=recommendations)

Learn how to troubleshoot Active Directory including recovering deleted objects with AD Recycle Bin, managing the AD DS database with NtdsUtil, restoring SYSVOL, troubleshooting replication, and diagnosing hybrid authentication with Microsoft Entra Connect.

Certification

[Microsoft Certified: Windows Server Administrator Associate - Certifications](/en-us/credentials/certifications/windows-server-hybrid-administrator/?source=recommendations)

As a Windows Server administrator, you integrate Windows Server environments with Azure services and manage Windows Server in on-premises networks.

------------------------------------------------------------------------

-    Last updated on 05/12/2025
