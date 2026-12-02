---
{"title": "What's New in Active Directory Domain Services Installation and Removal", "url": "https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/what-s-new-in-active-directory-domain-services-installation-and-removal", "retrieved": "2026-12-02", "license": "CC-BY-4.0"}
---

# What\'s New in Active Directory Domain Services Installation and Removal

-   Applies to: ✅ [Windows Server 2025](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info), ✅ [Windows Server 2022](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info), ✅ [Windows Server 2019](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info), ✅ [Windows Server 2016](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info)

Active Directory Domain Services (AD DS) deployment in Windows Server 2012 is simpler and faster than previous versions of Windows Server. The AD DS installation process is now built on Windows PowerShell and is integrated with Server Manager. The number of steps required to introduce domain controllers into an existing Active Directory environment is reduced. This makes the process for creating a new Active Directory environment simpler and more efficient. The new AD DS deployment process minimizes the chances of errors that would have otherwise blocked installation.

In addition, you can install the AD DS server role binaries (that is the AD DS server role) on multiple servers at the same time. You can also run the AD DS installation wizard remotely on an individual server. These improvements provide more flexibility for deploying domain controllers that run Windows Server, especially for large-scale, global deployments where many domain controllers need to be deployed to offices in different regions.

AD DS installation includes the following features:

-   **Adprep.exe integration into the AD DS installation process.** The cumbersome steps required to prepare an existing Active Directory, such as the need to use a variety of different credentials, copy the Adprep.exe files, or log on to specific domain controllers, are all simplified or occur automatically. This reduces the time required to install AD DS and reduces the chances for errors that might otherwise block domain controller promotion. For environments where it\'s preferable to run adprep.exe commands in advance of a new domain controller installation, you can still execute adprep.exe commands separately from the AD DS installation.

-   **The new AD DS installation is built on Windows PowerShell and can be invoked remotely.** The new AD DS installation is integrated with Server Manager, so you can use the same interface to install AD DS that you use when installing other server roles. For Windows PowerShell users, the AD DS deployment cmdlets provide greater functionality and flexibility. There\'s functional parity between command-line and GUI installation options.

-   **The new AD DS installation includes prerequisite validation.** Any potential errors are identified before the installation begins. You can correct the error conditions before they occur without the concerns resulting from a partially complete upgrade. For example, if adprep /domainprep needs to be run, the installation wizard verifies that the user has sufficient rights to execute the operation.

-   **Configuration pages are grouped in a sequence that mirrors the requirements of the most common promotion options with related options grouped in fewer wizard pages.** This provides better context for making installation choices.

-   **You can export a Windows PowerShell script that contains all the options that were specified during the graphical installation.** At the end of an installation or removal, you can export the settings to a Windows PowerShell script for use with automating the same operation.

-   **Only critical replication occurs before reboot.** New switch to allow replication of noncritical data before reboot. For more information, see [ADDSDeployment PowerShell cmdlet](/en-us/powershell/module/addsdeployment).

[](#the-active-directory-domain-services-configuration-wizard)

## The Active Directory Domain Services Configuration Wizard {#the-active-directory-domain-services-configuration-wizard .heading-anchor}

Beginning with Windows Server 2012, the Active Directory Domain Services Configuration Wizard replaces the legacy Active Directory Domain Services Installation Wizard as the user interface (UI) option to specify settings when you install a domain controller. The Active Directory Domain Services Configuration Wizard begins after Add Roles Wizard is finished.

In [Install Active Directory Domain Services](install-active-directory-domain-services--level-100-), the UI procedures show how to start the Add Roles Wizard to install the AD DS server role binaries and then run the Active Directory Domain Services Configuration Wizard to complete the domain controller installation. The Windows PowerShell examples show how to complete both steps using an AD DS deployment cmdlet.

[](#adprepexe-integration)

## Adprep.exe integration {#adprepexe-integration .heading-anchor}

Adprep commands are run automatically as needed when you install a domain controller that runs Windows Server to an existing Active Directory domain or forest.

Although adprep operations are run automatically, you can run Adprep.exe separately. For example, if the user who installs AD DS isn\'t a member of the Enterprise Admins group, which is required in order to run Adprep /forestprep, then you might need to run the command separately. But, you only have to run adprep.exe if you\'re planning to in-place upgrade your first Windows Server domain controller (in other words, you plan to in-place upgrade the operating system of a domain controller that runs Windows Server 2012).

Adprep.exe is located in the \\support\\adprep folder of the Windows Server installation disc. Adprep is capable of executing remotely.

For information about resolving other errors returned by Adprep.exe, see [Known issues](what-s-new-in-active-directory-domain-services-installation-and-removal).

[](#syntax-for-adprep-in-windows-server-2012)

### Syntax for Adprep in Windows Server 2012 {#syntax-for-adprep-in-windows-server-2012 .heading-anchor}

Use the following syntax to run adprep separately from an AD DS installation:

PowerShell

``` {.inner-focus role="group" aria-label="Horizontally scrollable code" tabindex="0" data-language="powershell"}
Adprep.exe /forestprep /forest <forest name> /userdomain <user domain name> /user <user name> /password *
```

Use /logdsid in the command in order to generate more detailed logging. The adprep.log is located in %windir%\\System32\\Debug\\Adprep\\Logs.

[](#running-adprep-using-smartcard)

### Running adprep using smartcard {#running-adprep-using-smartcard .heading-anchor}

The Windows Server version of adprep.exe works using smartcard as credentials, but there\'s no easy way to specify the smart card credential through the command line. One way to do it\'s to obtain the smart card credential through PowerShell cmdlet Get-Credential. Then use the user name of the returned PSCredential object, which appears as `@@...`. The password is the PIN of the smart card.

Adprep.exe requires /userdomain if /user is specified. For smartcard credentials, the /userdomain should be the domain of the underlying user account represented by the smartcard.

[](#adprep-domainprep-gpprep-command-isnt-run-automatically)

### Adprep /domainprep /gpprep command isn\'t run automatically {#adprep-domainprep-gpprep-command-isnt-run-automatically .heading-anchor}

The adprep /domainprep /gpprep command isn\'t run as part of AD DS installation. This command sets permissions that are required for Resultant Set of Policy (RSOP) planning mode functionality. For more information about this command, see [Microsoft Knowledge Base article 324392](/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc731728(v=ws.11)). If the command needs to be run in your Active Directory domain, you can run it separately from the AD DS installation. If the command has already been run in preparation of deploying domain controllers that run Windows Server 2003 SP1 or later, the command doesn\'t need to be run again.

You can safely add domain controllers that run Windows Server to an existing domain without running adprep /domainprep /gpprep, but RSOP planning mode won\'t function properly.

[](#ad-ds-installation-prerequisite-validation)

## AD DS installation prerequisite validation {#ad-ds-installation-prerequisite-validation .heading-anchor}

The AD DS installation wizard checks that the following prerequisites are met before the installation begins. This provides you with a chance to correct issues that can potentially block installation.

For example, Adprep-related prerequisites include:

-   Adprep credential verification: If adprep needs to be run, the installation wizard verifies that the user has sufficient rights to execute the required Adprep operations.
-   Schema master availability check: If the installation wizard determines that adprep /forestprep needs to be run, it verifies that the schema master is online and fails otherwise.
-   Infrastructure master availability check: If the installation wizard determines that adprep /domainprep needs to be run, it verifies that the infrastructure master is online and fails otherwise.

Other prerequisite checks that are carried forward from the legacy Active Directory Installation Wizard (dcpromo.exe) include:

-   Forest name verification: Ensures that the forest name is valid and doesn\'t currently exist.
-   NetBIOS name verification: Checks that provided NetBIOS name is valid and doesn\'t conflict with existing names.
-   Component path verification: Verifies that paths for the Active Directory database, logs, and SYSVOL are valid and that there\'s enough disk space available for them.
-   Child domain name verification: Ensures that the parent and new child domain names are valid and that they don\'t conflict with existing domains.
-   Tree domain name verification: Ensures that the specified tree name is valid and that it doesn\'t currently exist.

[](#known-issues)

## Known issues {#known-issues .heading-anchor}

This section lists some of the known issues that affect AD DS installation in Windows Server 2012. For additional known issues, see [Troubleshooting Domain Controller Deployment](troubleshooting-domain-controller-deployment).

-   If WMI access to the schema master is blocked by Windows Firewall when you remotely run adprep /forestprep, the following error is logged in the adprep log at %systemroot%\\system32\\debug\\adprep:

    Output

    ``` {.inner-focus data-language="output"}
    Adprep encountered a Win32 error.
    Error code: 0x6ba Error message: The RPC server is unavailable.
    ```

    In this case, you can work around the error by either running adprep /forestprep directly on the schema master, or you can run one of the following commands to allow WMI traffic through Windows Firewall.

    PowerShell

    ``` {.inner-focus role="group" aria-label="Horizontally scrollable code" tabindex="0" data-language="powershell"}
    netsh advfirewall firewall set rule group="windows management instrumentation (wmi)" new enable=yes
    ```

-   You can type Ctrl + C to cancel the Install-ADDSForest cmdlet. The cancellation stops the installation and any changes that were made to the state of the server are reverted. But after the cancellation command is issued, control isn\'t returned to Windows PowerShell, and the cmdlet can hang indefinitely.

-   **Installation of an additional domain controller using smart card credentials fails if the target server is not joined to the domain before installation.**

    The error message returned in this case is:

    Unable to connect to the replication source domain controller *source-domain-controller-name*. (Exception: Logonfailure: unknown user name or bad password)

    If you join the target server to the domain and then perform the installation using a smart card, the installation succeeds.

-   **The ADDSDeployment module does not run under 32-bit processes.** If you\'re automating deployment and configuration of Windows Server 2012 using a script that includes an ADDSDeployment cmdlet and any other cmdlet that doesn\'t support native 64-bit processes, the script can fail with an error that indicates the ADDSDeployment cmdlet can\'t be found.

    In this case, you need to run the ADDSDeployment cmdlet separately from the cmdlet that doesn\'t support native 64-bit processes.

-   There\'s a new file system in Windows Server 2012 named Resilient File System. Don\'t store the Active Directory database, log files, or SYSVOL on a data volume formatted with Resilient File System (ReFS). For more information about ReFS, see [Building the next generation file system for Windows: ReFS](/en-us/archive/blogs/b8/building-the-next-generation-file-system-for-windows-refs).

-   In Server Manager, servers that run AD DS or other server roles on a Server Core installation and have been upgraded, the server role can appear with red status, even though events and status are collected as expected. Servers that run a Server Core installation of a preliminary release Windows Server can also be impacted.

[](#active-directory-domain-services-installation-hangs-if-an-error-prevents-critical-replication)

### Active Directory Domain Services installation hangs if an error prevents critical replication {#active-directory-domain-services-installation-hangs-if-an-error-prevents-critical-replication .heading-anchor}

If the AD DS installation encounters an error during the critical replication phase, the installation can hang indefinitely. For example, if networking errors prevent critical replication from completing, the installation won\'t proceed.

If you\'re installing using Server Manager, you may see the installation progress page remain open, but there\'s no error reported on screen, and the progress may not change for about 15 minutes. If you\'re using Windows PowerShell, the progress shown in the Windows PowerShell window won\'t change for more than 15 minutes.

If you experience this problem, check the dcpromo.log file in the %systemroot%\\debug folder on the target server. The log file will typically indicate repeated failures to replicate. Some known causes for this problem are:

-   Networking problems prevent critical replication between the target server being promoted and the replication source domain controller.

    For example, the dcpromo.log shows:

    Output

    ``` {.inner-focus role="group" aria-label="Horizontally scrollable code" tabindex="0" data-language="output"}
    05/02/2012 14:16:46 [INFO] EVENTLOG (Error): NTDS Replication / DS RPC Client : 1963
    Internal event: The following local directory service received an exception from a remote procedure call (RPC) connection. Extensive RPC information was requested. This is intermediate information and might not contain a possible cause.
    Process ID:
    500
    Reported error information:
    Error value:
    Could not find the domain controller for this domain. (1908)
    directory service:
    <domain>.com
    Extensive error information:
    Error value:
    A security package specific error occurred. 1825
    directory service:
    <DC Name>
    ```

    Because the installation process retries critical replication indefinitely, the domain controller installation proceeds if the underlying network problems are resolved. Investigate the networking problem using tools such as ipconfig, nslookup, and netmon as needed. Ensure connectivity exists between the domain controller you\'re promoting and the replication partner selected during the AD DS installation. Also make sure name resolution is working.

    AD DS installation requirements for network connectivity and name resolution are validated during the prerequisite check before the installation begins. But some error conditions can arise in the time after prerequisite validation occurs and before the installation completes, such as if the replication partner becomes unavailable during installation.

-   During replica domain controller installation, the local Administrator account of the target server is specified for the installation credentials and the password of the local Administrator account matches the password of a Domain Admin account. In this case, you can complete the installation wizard and begin the installation before you encounter the \"Access is denied\" failure.

    For example, the dcpromo.log shows:

    Output

    ``` {.inner-focus role="group" aria-label="Horizontally scrollable code" tabindex="0" data-language="output"}
    03/30/2012 11:36:51 [INFO] Creating the NTDS Settings object for this Active Directory Domain Controller on the remote AD DC DC2.contoso.com...
    03/30/2012 11:36:51 [INFO] EVENTLOG (Error): NTDS Replication / DS RPC Client : 1963Internal event: The following local directory service received an exception from a remote procedure call (RPC) connection. Extensive RPC information was requested. This is intermediate information and might not contain a possible cause.
    Process ID:
    508
    Reported error information:
    Error value:
    Access is denied. (5)
    directory service:
    DC2.contoso.com
    ```

    If the error is caused by specifying a local Administrator account and password, in order to recover you need to reinstall the operating system, [perform metadata cleanup](/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc816907(v=ws.10)) of the account for the domain controller that failed to complete installation, and then retry the AD DS installation using Domain Admin credentials. Restarting the server won\'t correct this error condition because the server will indicate that AD DS is installed even though the installation didn\'t finish successfully.

[](#active-directory-domain-services-configuration-wizard-warns-when-a-non-normalized-dns-name-is-specified)

### Active Directory Domain Services Configuration Wizard warns when a non-normalized DNS name is specified {#active-directory-domain-services-configuration-wizard-warns-when-a-non-normalized-dns-name-is-specified .heading-anchor}

If you create a new domain or forest and you specify a DNS domain name that includes internationalized characters that aren\'t normalized, then the Active Directory Domain Services Configuration Wizard displays a warning that DNS queries for the name can fail. Although the DNS domain name is specified in the Deployment Configuration page, the warning appears on the Prerequisites Check page later in the wizard.

If a DNS domain name is specified using an unnormalized name like füßball.com or \'ΣΤ\'.com (the normalized versions are: füssball.com and βστα.com), client applications that try to access it with WinHTTP will normalize the name before calling name resolution APIs. If the user types \"\'ΣΤ\'.com\" on some dialog, the DNS query will be sent as \"βστα.com\" and no DNS server will match it with a resource record for \"\'ΣΤ\'.com\". The user will be unable to resolve name.

The following example explains one of the issues that can happen when using an IDN name that isn\'t normalized:

1.  The domain using a non-normalized name is created and registered on dns server: füßball.com
2.  Machine \"nps\" is joined to the domain and gets its name registered: nps.füßball.com
3.  A client application tries to connect to the server nps.füßball.com
4.  The client application tries to resolve the name nps.füßball.com calling name resolution APIs.
5.  Due to normalization, the name gets converted to nps.füssball.com and is queried over the wire as nps.füßball.com
6.  The client application is unable to resolve the name since the registered name is nps.füßball.com

If the warning appears in the Prerequisites Check page in the Active Directory Domain Services Configuration Wizard, return to the Deployment Configuration page and specify a normalized DNS domain name. If you\'re installing a new domain using Windows PowerShell, specify a normalized DNS name for the -DomainName option.

For more information about IDNs, see [Handling Internationalized Domain Names (IDNs)](/en-us/windows/win32/intl/handling-internationalized-domain-names--idns).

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

-   [AD DS Deployment](/en-us/windows-server/identity/ad-ds/deploy/ad-ds-deployment?source=recommendations)

    Learn more about: AD DS Deployment

-   [AD DS Simplified Administration](/en-us/windows-server/identity/ad-ds/manage/ad-ds-simplified-administration?source=recommendations)

    Learn more about: AD DS Simplified Administration

-   [Install a New Windows Server 2012 Active Directory Forest (Level 200)](/en-us/windows-server/identity/ad-ds/deploy/install-a-new-windows-server-2012-active-directory-forest--level-200-?source=recommendations)

    Learn more about: Install a New Windows Server 2012 Active Directory Forest (Level 200)

-   [Install a New Windows Server 2012 Active Directory Child or Tree Domain (Level 200)](/en-us/windows-server/identity/ad-ds/deploy/install-a-new-windows-server-2012-active-directory-child-or-tree-domain--level-200-?source=recommendations)

    Learn more about: Install a New Windows Server 2012 Active Directory Child or Tree Domain (Level 200)

-   [Install a Replica Windows Server 2012 Domain Controller in an Existing Domain (Level 200)](/en-us/windows-server/identity/ad-ds/deploy/install-a-replica-windows-server-2012-domain-controller-in-an-existing-domain--level-200-?source=recommendations)

    Learn more about: Install a Replica Windows Server 2012 Domain Controller in an Existing Domain (Level 200)

-   [Install Active Directory Domain Services on Windows Server](/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-?source=recommendations)

    Learn more about how to install Active Directory Domain Services in Windows Server using PowerShell, or Server Manager.

-   [Safely virtualizing Active Directory Domain Services (AD DS)](/en-us/windows-server/identity/ad-ds/introduction-to-active-directory-domain-services-ad-ds-virtualization-level-100?source=recommendations)

    USN Rollback and safe virtualization of Active Directory

-   [Evaluating AD DS Deployment Strategy Examples](/en-us/windows-server/identity/ad-ds/plan/evaluating-ad-ds-deployment-strategy-examples?source=recommendations)

    Learn more about: Evaluating AD DS Deployment Strategy Examples

Training

Module

[Active Directory Domain Services migration - Training](/en-us/training/modules/active-directory-domain-services-migration/?source=recommendations)

Determine the best approach to moving domain controllers to Windows Server 2025.

Certification

[Microsoft Certified: Windows Server Administrator Associate - Certifications](/en-us/credentials/certifications/windows-server-hybrid-administrator/?source=recommendations)

As a Windows Server administrator, you integrate Windows Server environments with Azure services and manage Windows Server in on-premises networks.

------------------------------------------------------------------------

-    Last updated on 05/12/2025
