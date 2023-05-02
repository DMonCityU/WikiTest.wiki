In the context of directory services, a distinguished name (DN) is a unique identifier for an object in a directory. It specifies the location of an object in the directory hierarchy and consists of a sequence of relative distinguished names (RDNs) separated by commas. The DN provides a hierarchical path to the object, starting from the root of the directory.

For example, in the Active Directory Domain Services, the DN for a user account might look like this:

CN=John Doe,OU=Employees,DC=example,DC=com

In this example, the DN consists of four RDNs:

CN (Common Name): The name of the object (in this case, "John Doe")
OU (Organizational Unit): The name of the organizational unit that contains the object (in this case, "Employees")
DC (Domain Component): The name of the domain that contains the object (in this case, "example.com")
The order of the RDNs in the DN is significant, as it reflects the hierarchical structure of the directory. The DN is used to uniquely identify the object in the directory and is used in many operations, such as authentication, access control, and directory searches.