A security context is a set of information that defines the security attributes for a subject (such as a user or a process) in a computer system. The security context contains information about the identity of the subject, as well as the set of permissions and privileges assigned to the subject. It is used by the operating system to determine the level of access that a subject has to resources such as files, directories, and system objects. The security context is typically established when a user logs on to the system, and it is stored in the operating system's memory until the user logs off or the session is terminated.

---

What effect does elevation have on the security context?

Elevation has an effect on the security context by changing the privileges and permissions assigned to a process or user. Elevation refers to the process of granting additional privileges to a user or process, usually through the use of an administrative account or by using the "Run as administrator" option. When a process or user is elevated, it has access to a wider range of system resources and has the ability to perform tasks that would otherwise be restricted. The security context of an elevated process or user includes the security identifier (SID) of the administrative account, the privileges assigned to that account, and any additional access rights that are required to perform elevated tasks.

---

Does this mean there are two SIDs associated with an elevated command?

When a process is elevated, the security context associated with it contains both the user's security identifier (SID) and the SID of the system account. The system account has elevated privileges and is used to perform administrative tasks. So, in this sense, there are two SIDs associated with an elevated command, one for the user and one for the system account.

---

And all of this security context is represented in LSASS?

Yes, the security context for a Windows system [repetition omitted]