---
{"title": "Delegating Administration by Using OU Objects", "url": "https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/delegating-administration-by-using-ou-objects", "retrieved": "2026-12-02", "license": "CC-BY-4.0"}
---

# Delegating Administration by Using OU Objects

-   Applies to: ✅ [Windows Server 2025](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info), ✅ [Windows Server 2022](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info), ✅ [Windows Server 2019](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info), ✅ [Windows Server 2016](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info)

You can use organizational units (OUs) to delegate the administration of objects, such as users or computers, within the OU to a designated individual or group. To delegate administration by using an OU, place the individual or group to which you are delegating administrative rights into a group, place the set of objects to be controlled into an OU, and then delegate administrative tasks for the OU to that group.

Active Directory Domain Services (AD DS) enables you to control the administrative tasks that can be delegated at a very detailed level. For example, you can assign one group to have full control of all objects in an OU; assign another group the rights only to create, delete, and manage user accounts in the OU; and then assign a third group the right only to reset user account passwords. You can make these permissions inheritable so that they apply to any OUs that are placed in subtrees of the original OU.

Default OUs and containers are created during the installation of AD DS and are controlled by service administrators. It is best if service administrators continue to control these containers. If you need to delegate control over objects in the directory, create additional OUs and place the objects in these OUs. Delegate control over these OUs to the appropriate data administrators. This makes it possible to delegate control over objects in the directory without changing the default control given to the service administrators.

The forest owner determines the level of authority that is delegated to an OU owner. This can range from the ability to create and manipulate objects within the OU to only being allowed to control a single attribute of a single type of object in the OU. Granting a user the ability to create an object in the OU implicitly grants that user the ability to manipulate any attribute of any object that the user creates. In addition, if the object that is created is a container, the user implicitly has the ability to create and manipulate any objects that are placed in the container.

[](#in-this-section)

## In this section {#in-this-section .heading-anchor}

-   [Delegating Administration of Default Containers and OUs](delegating-administration-of-default-containers-and-ous)

-   [Delegating Administration of Account OUs and Resource OUs](delegating-administration-of-account-ous-and-resource-ous)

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

-   [Delegation of Control in AD DS on Windows Server](/en-us/windows-server/identity/ad-ds/manage/delegation-control-wizard?source=recommendations)

    Learn how to delegate administrative control in Active Directory Domain Services on Windows Server.

-   [Delegating Administration of Default Containers and OUs](/en-us/windows-server/identity/ad-ds/plan/delegating-administration-of-default-containers-and-ous?source=recommendations)

    Learn more about: Delegating Administration of Default Containers and OUs

-   [Delegating Administration of Account OUs and Resource OUs](/en-us/windows-server/identity/ad-ds/plan/delegating-administration-of-account-ous-and-resource-ous?source=recommendations)

    Learn more about: Delegating Administration of Account OUs and Resource OUs

-   [Active Directory Security Groups](/en-us/windows-server/identity/ad-ds/manage/understand-security-groups?source=recommendations)

    Become familiar with Windows Server Active Directory security groups, group scope, and group functions. See information on groups, such as members and rights.

-   [Reviewing OU Design Concepts](/en-us/windows-server/identity/ad-ds/plan/reviewing-ou-design-concepts?source=recommendations)

    Learn more about: Reviewing OU Design Concepts

-   [Back Up and Restore Group Policy in Windows](/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-backup-restore?source=recommendations)

    Learn how to back up, restore, migrate, and copy Group Policy Objects by using the Group Policy Management Console in Windows.

-   [Creating an Organizational Unit Design](/en-us/windows-server/identity/ad-ds/plan/creating-an-organizational-unit-design?source=recommendations)

    Learn more about: Creating an Organizational Unit Design

-   [Active Directory domain join permissions in Windows Server](/en-us/windows-server/identity/ad-ds/manage/active-directory-domain-join-permissions?source=recommendations)

    This article describes the permissions required in Active Directory to successfully join computers to a Windows Server domain using a new computer account or an existing account.

Training

Module

[Introduction to AD DS - Training](/en-us/training/modules/introduction-to-ad-ds/?source=recommendations)

Introduction to AD DS

------------------------------------------------------------------------

-    Last updated on 05/12/2025
