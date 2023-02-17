RADIUS (Remote Authentication Dial-In User Service) is a network protocol used to provide centralized authentication, authorization, and accounting (AAA) services for users who connect and use network resources.

RADIUS is commonly used to provide secure access to wireless networks, VPNs, and other remote access servers. When a user attempts to access a network resource, the RADIUS server is responsible for authenticating the user's credentials, determining whether the user is authorized to access the resource, and tracking usage for accounting purposes.

RADIUS uses a client/server model, where the client is typically a network access server (such as a wireless access point or VPN server) and the server is a RADIUS server. The RADIUS server can be configured to use various authentication methods, such as username/password combinations or digital certificates. Once a user is authenticated, the RADIUS server can also enforce access control policies, such as restricting access to certain resources based on user roles or other criteria.

RADIUS also provides a method for tracking usage and generating detailed reports on network activity. This can be useful for managing network resources and ensuring compliance with security policies and regulations.

Overall, RADIUS is a widely used protocol that helps organizations to secure and manage their network resources more effectively.

---

Does RADIUS support [RBAC](https://github.com/DMonCityU/WikiTest/wiki/RBAC) or [ABAC](https://github.com/DMonCityU/WikiTest/wiki/ABAC)?

RADIUS itself does not provide native support for RBAC (Role-Based Access Control) or ABAC (Attribute-Based Access Control). However, RADIUS can be integrated with other systems or applications that do support these access control models, such as identity and access management (IAM) solutions or network access control (NAC) systems.

In these scenarios, the RADIUS server acts as a component in a larger security architecture, providing authentication and possibly authorization services for users attempting to access network resources. The RBAC or ABAC policies are managed by the external systems, which may use information provided by RADIUS (such as user attributes) to make access control decisions.

For example, a RADIUS server might be used to authenticate wireless clients attempting to connect to a network, while a separate IAM system might provide RBAC functionality to manage user roles and permissions. The RADIUS server could pass user attributes (such as username or group membership) to the IAM system to help determine the appropriate access controls.

Overall, while RADIUS itself does not directly support RBAC or ABAC, it can be integrated with other systems to provide more granular access control capabilities.