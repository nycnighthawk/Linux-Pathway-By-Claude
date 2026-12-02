---
{"title": "Reviewing OU Design Concepts", "url": "https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/reviewing-ou-design-concepts", "retrieved": "2026-12-02", "license": "CC-BY-4.0"}
---

# Reviewing OU Design Concepts

-   Applies to: ✅ [Windows Server 2025](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info), ✅ [Windows Server 2022](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info), ✅ [Windows Server 2019](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info), ✅ [Windows Server 2016](https://learn.microsoft.com/windows-server/get-started/windows-server-release-info)

The organizational unit (OU) structure for a domain includes the following:

-   A diagram of the OU hierarchy

-   A list of OUs

-   For each OU:

    -   The purpose for the OU

    -   A list of users or groups that have control over the OU or the objects in the OU

    -   The type of control that users and groups have over the objects in the OU

The OU hierarchy does not need to reflect the departmental hierarchy of the organization or group. OUs are created for a specific purpose, such as the delegation of administration, the application of Group Policy, or to limit the visibility of objects.

You can design your OU structure to delegate administration to individuals or groups within your organization that require the autonomy to manage their own resources and data. OUs represent administrative boundaries and enable you to control the scope of authority of data administrators.

For example, you can create an OU called ResourceOU and use it to store all the computer accounts that belong to the file and print servers managed by a group. Then, you can configure security on the OU so that only data administrators in the group have access to the OU. This prevents data administrators in other groups from tampering with the file and print server accounts.

You can further refine your OU structure by creating subtrees of OUs for specific purposes, such as the application of Group Policy or to limit the visibility of protected objects so that only certain users can see them. For example, if you need to apply Group Policy to a select group of users or resources, you can add those users or resources to an OU, and then apply Group Policy to that OU. You can also use the OU hierarchy to enable further delegation of administrative control.

While there is no technical limit to the number of levels in your OU structure, for manageability we recommend that you limit your OU structure to a depth of no more than 10 levels. There is no technical limit to the number of OUs on each level. Note that Active Directory Domain Services (AD DS)-enabled applications might have restrictions on the number of characters used in the distinguished name (that is, the full Lightweight Directory Access Protocol (LDAP) path to the object in the directory) or on the OU depth within the hierarchy.

The OU structure in AD DS is not intended to be visible to end users. The OU structure is an administrative tool for service administrators and for data administrators, and it is easy to change. Continue to review and update your OU structure design to reflect changes in your administrative structure and to support policy-based administration.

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

-   [Creating an Organizational Unit Design](/en-us/windows-server/identity/ad-ds/plan/creating-an-organizational-unit-design?source=recommendations)

    Learn more about: Creating an Organizational Unit Design

-   [Finding Additional Resources for Logical Structure Design](/en-us/windows-server/identity/ad-ds/plan/finding-additional-resources-for-logical-structure-design?source=recommendations)

    Learn more about: Finding Additional Resources for Logical Structure Design

-   [Understanding the Active Directory Logical Model](/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model?source=recommendations)

    Learn more about: Understanding the Active Directory Logical Model

-   [Appendix A - Reviewing Key AD DS Terms](/en-us/windows-server/identity/ad-ds/plan/appendix-a--reviewing-key-ad-ds-terms?source=recommendations)

    Learn more about: Appendix A: Reviewing Key AD DS Terms

-   [Using the Organizational Domain Forest Model](/en-us/windows-server/identity/ad-ds/plan/using-the-organizational-domain-forest-model?source=recommendations)

    Learn more about: Using the Organizational Domain Forest Model

-   [Delegating Administration by Using OU Objects](/en-us/windows-server/identity/ad-ds/plan/delegating-administration-by-using-ou-objects?source=recommendations)

    Learn more about: Delegating Administration by Using OU Objects

-   [Delegating Administration of Default Containers and OUs](/en-us/windows-server/identity/ad-ds/plan/delegating-administration-of-default-containers-and-ous?source=recommendations)

    Learn more about: Delegating Administration of Default Containers and OUs

-   [Evaluating AD DS Deployment Strategy Examples](/en-us/windows-server/identity/ad-ds/plan/evaluating-ad-ds-deployment-strategy-examples?source=recommendations)

    Learn more about: Evaluating AD DS Deployment Strategy Examples

Training

Module

[Introduction to AD DS - Training](/en-us/training/modules/introduction-to-ad-ds/?source=recommendations)

Introduction to AD DS

Certification

[Microsoft Certified: Identity and Access Administrator Associate - Certifications](/en-us/credentials/certifications/identity-and-access-administrator/?source=recommendations)

Demonstrate the features of Microsoft Entra ID to modernize identity solutions, implement hybrid solutions, and implement identity governance.

------------------------------------------------------------------------

-    Last updated on 05/12/2025
