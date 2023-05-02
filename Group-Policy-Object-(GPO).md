Group Policy Object (GPO) is a collection of policy settings in [Active Directory](https://github.com/DMonCityU/WikiTest/wiki/Active-Directory) that defines how a computer or user account should be configured. A GPO can contain settings for various aspects of the computer or user, such as security settings, software installation settings, logon/logoff scripts, folder redirection, and more.

A GPO is linked to one or more Active Directory containers such as sites, domains, or organizational units (OUs), and the settings in the GPO are applied to any computer or user account that is within the scope of the container. When a computer or user account is in the scope of multiple GPOs, the settings are combined into a final result known as the "Group Policy Object Editor" for the computer or user.

You can use the Group Policy Management Console (GPMC) or PowerShell cmdlets to manage GPOs, link them to containers, and configure the policy settings they contain.

[Group Policy](https://github.com/DMonCityU/WikiTest/wiki/Group-Policy)