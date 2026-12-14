Investigation title: Tailscale Authentication, Machine Sharing and QuikExpense Access Issues

Investigation type: Identity and Access Management (IAM) and Network Access Control

Objective: Investigate why a user authenticated with a personal Gmail account can access a shared Tailscale machine but cannot access the Omfeonix desktop as a normal network member or use QuikExpense.

Investigation status: Preliminary — technical verification required against the actual Omfeonix configuration.
1. Problem statement
An access-control issue has been identified within the Omfeonix testing environment.

The user accepted a Tailscale machine-sharing invitation using a personal Gmail account. The shared machine is visible, but the user does not have the same access as a normal member of the Omfeonix Tailscale network. QuikExpense also remains inaccessible.

The investigation aims to establish whether the issue relates to identity authentication, machine sharing, network membership, application permissions or a combination of these factors.

Important: Visibility of a shared machine does not automatically establish permission to access its desktop, internal services or applications.
2. Observations
Based on the information provided:
1. The Omfeonix email service is hosted by Zoho.
2. The Tailscale invitation was accepted using a personal Gmail account.
3. The Omfeonix machine is visible after accepting the sharing invitation.
4. The user's desktop is not appearing as a normal member device in the Omfeonix network.
5. QuikExpense remains inaccessible.
These are reported observations, not independently verified network test results.
3. How Tailscale authenticates users
Tailscale does not operate as a traditional username-and-password identity provider. It delegates user authentication to an external identity provider.

Supported providers include:
- Google
- Microsoft
- Apple
- GitHub
- Okta
- OneLogin
Tailscale uses OpenID Connect (OIDC) for user authentication. After successful authentication, it associates the user's identity with their device using cryptographic keys.

This allows Tailscale to identify both the user and the device attempting to connect. Access is then controlled through network policies. 
Tailscale Docs+1

4. Email provider versus identity provider
These two services have different responsibilities.
Email provider	Identity provider
Hosts email accounts	Verifies user identities
Sends and receives emails	Authenticates users
Manages mailboxes	Provides authentication tokens
Example: Zoho Mail	Example: Google or Microsoft

Application to Omfeonix:

Having an email address hosted by Zoho does not automatically mean that the address is a Google or Microsoft identity.

For example, an address such as employee@companydomain.com can receive emails through Zoho without having a corresponding Google Workspace or Microsoft Entra ID account.

The email domain and the authentication provider are separate matters.

Zoho can also participate in federated authentication arrangements, but this requires an appropriately configured identity service. 
Zoho Mail+2

5. OAuth 2.0, OpenID Connect and SAML
These are three important identity and access-management technologies.
Technology	Primary purpose	Explanation
OAuth 2.0	Authorization	Allows an application to obtain permitted access to protected resources.
OpenID Connect	Authentication	Allows an application to verify who a user is.
SAML 2.0	Authentication and SSO	Exchanges signed authentication information between an identity provider and an application.

Simple example:
- OAuth 2.0: An application receives permission to access an approved resource.
- OIDC: An application verifies that the person signing in is actually the claimed user.
- SAML: An employee signs in through an organization's identity system and gains access to an application.
An important distinction is that OIDC is built on OAuth 2.0, while SAML is a separate standard.

Microsoft's documentation confirms these distinctions. Tailscale's documented user authentication method is OIDC. 
Microsoft Learn+3

6. Why the Omfeonix Zoho email may not be recognised
The likely explanation is a distinction between email hosting and authentication identity.

For example:
- Zoho hosts the company's email.
- Google authenticates Google accounts.
- Microsoft authenticates Microsoft accounts and Entra ID users.
If Omfeonix has not configured its Zoho identity service to integrate with an authentication provider supported by Tailscale, the company email address may not be usable as the expected login identity.

However, this is a hypothesis until the company's identity configuration is inspected.

Important distinction: Tailscale supports Google identities, including personal Gmail accounts. Therefore, using the personal Gmail account to accept the invitation is consistent with its documented authentication arrangements. 
Tailscale Docs+1

7. Machine sharing versus full network membership
This is one of the most important findings.

Tailscale provides two different access arrangements.

Machine sharing
- Provides access to a specifically shared machine.
- Allows an external user to connect without becoming a full tailnet member.
- Does not automatically provide access to other company devices.
- Does not provide access to subnet-router resources.
- Remains subject to access-control policies.
Full network membership
- Adds the user to the company's tailnet.
- Allows access to permitted network devices and services.
- Allows administrators to assign a user role.
- Supports access to devices behind subnet routers, subject to the relevant policies.
Tailscale specifically recommends distinguishing between inviting a user and sharing an individual device. 
Tailscale Docs+1

8. Why the Omfeonix machine is visible but the desktop is not a normal member device
The likely explanation is that machine sharing and network membership have been confused.

The shared Omfeonix machine can appear in the recipient's Tailscale interface without the recipient's desktop becoming a member device of the Omfeonix network.

The shared machine is visible because it was explicitly shared.

The recipient's desktop remains associated with the recipient's own tailnet unless it is separately enrolled in the Omfeonix tailnet.

This is an important distinction between visibility, device ownership and network membership.

Tailscale Docs+2
9. Why QuikExpense remains inaccessible
Accepting a machine-sharing invitation does not automatically grant access to every application hosted within a company's environment.

Possible explanations include:
Hypothesis	Explanation
Network access restriction	The shared machine may not have permission to reach the QuikExpense service.
Application authentication	QuikExpense may require a separate company account.
Port or firewall restriction	The service may not accept connections from the shared device or user.
Network architecture	QuikExpense may be hosted behind a subnet router or on another machine that has not been shared.
Application permissions	The user may not have been assigned the required application role.

These are possible causes, not confirmed findings.

Important finding: Tailscale connectivity and application authentication are separate security layers. A successful Tailscale connection does not guarantee successful application access. 
Tailscale Docs+2


To establish the actual cause, the administrator would need to verify:
- Where QuikExpense is hosted.
- Whether it is accessible through the shared machine.
- Whether the required network permissions exist.
- Whether the user has an authorised QuikExpense account.
- Whether application logs record a denied or failed login.
10. Recommended solution
Recommended for current testing
Continue using the personal Gmail identity that accepted the Tailscale invitation, as authorised.

For the immediate testing environment, I recommend:
1. Retain the existing machine-sharing arrangement.
2. Do not change the current Tailscale configuration.
3. Have the Omfeonix administrator verify the required access policies.
4. Have the application administrator independently verify QuikExpense permissions.
5. If testing requires access to several company devices and services, consider a formally authorised Tailscale member invitation with a restricted Member role and least-privilege access policies.
If the requirement is only to access one specific machine, machine sharing may be sufficient.

If the requirement includes QuikExpense and other internal services, full network membership with carefully restricted permissions may be more appropriate.

Tailscale recommends using its access-control Grants system for defining permitted connections and application-level permissions. 
Tailscale Docs+2

11. Security risks identified
Risk	Security implication
Excessive permissions	A user may receive more network access than necessary.
Unverified identity	The wrong identity provider or account could be trusted.
Shared-device exposure	A shared machine may expose services that were not intended for external access.
Application access gaps	Network access might be mistaken for application authorisation.
Credential exposure	Sharing passwords or authentication tokens could compromise company resources.

The investigation should follow the principle of least privilege and maintain separation between authentication and authorisation.
12. Confirmed findings versus assumptions
Confirmed from official documentation
- Tailscale delegates user authentication to identity providers.
- Tailscale supports Google and Microsoft identities.
- Tailscale uses OIDC for user authentication.
- Machine sharing is different from full tailnet membership.
- Machine sharing does not automatically grant access to the entire company network.
- Network access does not automatically grant application permissions.
Not yet confirmed
- Whether Omfeonix has configured Zoho as an identity provider.
- Whether the Omfeonix Tailscale network has custom access policies.
- Whether the user's desktop has been enrolled in the company tailnet.
- Where QuikExpense is hosted.
- Which exact permission or authentication failure is preventing QuikExpense access.
13. Corrective actions
Action	Responsible party
Verify the configured Tailscale identity provider	Network administrator
Review the user's current membership status	Network administrator
Confirm the shared machine's access policies	Network administrator
Verify QuikExpense hosting and access requirements	Application administrator
Confirm application account permissions	Application administrator
Approve the appropriate testing access level	Omfeonix supervisor

No network configuration changes should be made until the administrator has reviewed and authorised them.
14. Conclusion
The investigation indicates that the issue is most likely related to the distinction between identity authentication, Tailscale network membership and application-level authorisation.

The fact that the Omfeonix machine is visible confirms that the sharing invitation was accepted, but it does not establish that the user has full network membership or permission to access QuikExpense.

The exact cause of the QuikExpense failure remains unverified and requires administrator investigation.

The safest immediate approach is to retain the authorised personal Gmail identity, preserve the existing configuration and request verification from the relevant administrators before making changes.

15. Official technical references
These are the primary sources used to verify the investigation:
1. Tailscale – Understanding Tailscale Identity.
2. Tailscale – Supported Identity Providers.
3. Tailscale – Inviting Users vs Sharing a Device.
4. Tailscale – Access Control.
5. Microsoft – Authentication vs Authorization.
6. Microsoft – OpenID Connect.
7. IETF – OAuth 2.0 Specification.
8. Zoho – SAML Authentication.
