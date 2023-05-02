

The Resultant Set of Policy (RSOP) is a feature in Windows that allows administrators to view the effective Group Policy settings that are applied to a user or computer in a domain environment. The RSOP shows the combined effect of all applicable GPOs that are applied to the user or computer, taking into account the inheritance, enforcement, and block policy settings.

The RSOP can be accessed through the Group Policy Management Console (GPMC) or through the command-line tool called gpresult. When you run the RSOP, it generates a report that shows the settings and policies that are applied to the user or computer, along with the source GPOs and the winning GPOs that determine the final policy setting.

The RSOP report includes several sections, such as:

User Configuration: Shows the Group Policy settings that are applied to the user account, such as folder redirection, logon scripts, and security policies.
Computer Configuration: Shows the Group Policy settings that are applied to the computer, such as startup and shutdown scripts, Windows Firewall settings, and security policies.
Group Policy Objects: Shows the source GPOs that contain the policy settings that are applied to the user or computer.
Summary: Provides a summary of the RSOP report, including the winning GPOs and the final policy settings that are applied.
The RSOP is a useful tool for troubleshooting Group Policy issues, verifying the expected policy settings, and identifying conflicts or unexpected results. In PowerShell, you can use the GroupPolicy module to generate the RSOP report programmatically, using the Get-GPResultantSetOfPolicy cmdlet.