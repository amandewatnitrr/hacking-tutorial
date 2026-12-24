# Application & Data Security

![](../imgs/242390524-0c7eb6ed-663b-4ce4-bfbd-18239a38ba1b.gif)

---

- [Application \& Data Security](#application--data-security)
  - [Authentication](#authentication)
    - [Why is authentication important?](#why-is-authentication-important)
    - [Authentication System Design](#authentication-system-design)
    - [Authentication System Design Considerations](#authentication-system-design-considerations)
    - [Software Component](#software-component)
      - [User Identity Token](#user-identity-token)
      - [Authentication Protocols](#authentication-protocols)
    - [OAuth 2.0](#oauth-20)
      - [JWT (JSON Web Token)](#jwt-json-web-token)
  - [Authorization](#authorization)
    - [Principle of Least Privilege (PoLP)](#principle-of-least-privilege-polp)
    - [RBAC(Role-Based Access Control)](#rbacrole-based-access-control)
  - [Secure Communication](#secure-communication)
    - [SSL (Secure Sockets Layer)](#ssl-secure-sockets-layer)
    - [TLS (Transport Layer Security)](#tls-transport-layer-security)

---

- It's the duty of the Architect to ensure that applications and data are secured against potential threats and vulnerabilities. If security problems are found in the network or within the applications, they must be addressed promptly to prevent unauthorized access, data breaches, and other security incidents.

![](../imgs/data-platform-security.gif)

## Authentication

![](../imgs/auth-club-4k.gif)

- Authentication is defined as the process of verifying the identity of a user, device, or system before granting access to resources. It ensures that only authorized individuals or entities can access sensitive data and applications.

>[!NOTE]
>Authentication and Authorization are two distinct but closely related concepts in security. Authentication verifies the identity of a user, device, or system, while Authorization determines what resources and actions the authenticated entity is allowed to access.

### Why is authentication important?

- Identifies who the user, device, or system is, ensuring that only legitimate entities can access the application or data.
- What the user, device, or system is allowed to do, ensuring that access is granted only to authorized actions and resources i.e. allow/deny based on permissions.
- Log all actions performed by the user, device, or system to maintain an audit trail for security monitoring and incident response.
- Prevent data breaches and unauthorized access by ensuring that only authenticated and authorized entities can interact with sensitive resources.

### Authentication System Design

- Authentication system design include mainly 3 components:

  - User Store
  - Authentication Engine
  - Software Component

- A general design for authentication systems:

```mermaid
flowchart TD
    U[User / Device / System] -->|1\. Submit credentials| SC[Software Component<br/>Login UI / API Client]
    SC -->|2\. Forward auth request| AE[Authentication Engine]

    AE -->|3\. Verify credentials| US[(User Store<br/>Credentials, Roles, MFA secrets)]
    US -->|4\. Return user record| AE

    AE -->|5a\. Invalid credentials| FAIL[Deny Access<br/>Log failed attempt]
    AE -->|5b\. Valid credentials| MFA{MFA required?}

    MFA -->|Yes| OTP[Request OTP / Token]
    OTP -->|Verify| AE
    MFA -->|No| TOKEN[Issue Session Token / JWT]

    AE --> TOKEN
    TOKEN -->|6\. Return token| SC
    SC -->|7\. Access granted| APP[Protected Application / Resource]

    AE -.->|Audit log| LOG[(Audit & Monitoring)]
    FAIL -.-> LOG

    style US fill:#1f6feb,color:#fff
    style LOG fill:#6e7681,color:#fff
    style FAIL fill:#da3633,color:#fff
    style TOKEN fill:#2ea043,color:#fff
```

![](../imgs/auth-machine-4k.gif)

- There are 2 main types of authentication flow:

  - In the first kind

    - When user wants to access the system, it goes to the authentication engine, and enters it's authentication data(username, password, etc.).
    - The authntication engine than goes to the user store, that a user with the credentials provided really exists on the database.
    - If the credentials are valid, the authentication engine approves the authentication request and proceeds with any additional verification steps if required, and sends the details to the software component.

    ```mermaid
    flowchart TD
        U[User / Device / System] -->|1\. Enter auth data<br/>username, password, etc.| AE[Authentication Engine]
        AE -->|2\. Check credentials| US[(User Store)]
        US -->|3\. User record exists?| AE
        AE -->|4\. Valid - approve + additional<br/>verification if required| SC[Software Component]

        style US fill:#1f6feb,color:#fff
        style AE fill:#2ea043,color:#fff
    ```

- In the second kind of authentication flow:

  - The user first goes to the application itself, and enters its authentication details.

  - The Software Component then forwards the authentication request to the Authentication Engine for verification.

  - Than Authentication Engine sends this to the User store and, verifies the user actually exists in the database.

  - If, it doesn't the Authentication Engine sends the details to the software component indicating the authentication failure.

    ```mermaid
    flowchart TD
        U[User / Device / System] -->|1\. Enter auth details| SC[Software Component]
        SC -->|2\. Forward auth request| AE[Authentication Engine]
        AE -->|3\. Verify user exists| US[(User Store)]
        US -->|4\. User record found?| AE
        AE -->|5\. Not found - auth failure| SC

        style US fill:#1f6feb,color:#fff
        style AE fill:#2ea043,color:#fff
        style SC fill:#da3633,color:#fff
    ```

- The difference b/w both the flows is there starting point, where for one Authentication initiates at the Authentication Engine directly, and for the other it starts at the Software Component.

- Most of the Software in real-world scenarios follows the second kind of authentication flow, where the authentication process is initiated at the Software Component rather than directly at the Authentication Engine.

>[!NOTE]
> There are more flows and variations in authentication mechanisms like:
>
> - <strong>Self-authenticating component:</strong> A component that can authenticate itself without relying on an external authentication engine, often using cryptographic keys or certificates. It is not a recommended approach for all scenarios due to potential security risks.
> - <strong>Authentication engine using another authentication engine or Authentication-as-a-Service (AaaS) or Hybrid Identity Mechanism:</strong> This happens if the user store and the authentication enginer working with it, are located in another environment, and we donot want to expose the user store to the new more public environment.

### Authentication System Design Considerations

![](../imgs/user-store.gif)

- When trying to design the authentication system, it is important to consider the following factors:

  - User Store:
    - Where??
    - Is it part of authentication engine or a separate component?
    - Who is responsible??
      - Who adds new users
      - Removes unused users
        - Is it dev team, or team responsible for the application, or is it a separate team?

  - Authentication Engine:
    - Which Engine to use??
      - Open-source or commercial?
      - Is it a part of the application or a separate component?
    - Authentication Type

  - Software Component:
    - How user's details recieved??
    - Is it a part of the application or a separate component?
    - How does it interact with the authentication engine ?

- Let's start with each of the components in detail:

  - User Store:

    - Where is the User Store located?

      - For this we have 3 potential answers:

        - **Option 1 — Auth-Owned User Store:** It is part of the Authentication Engine, and is located in the same environment as the Authentication Engine. And, the software itself has no access to it. With this approach authentication engine has all it needs to perform authentication, since it has the user data.

          ```mermaid
          flowchart LR
              U([User]) -->|credentials| AE

              subgraph AE_ENV ["Authentication Engine Environment"]
                  AE["Authentication Engine"]
                  US[("User Store\n(auth data only)")]
                  AE <-->|read/verify| US
              end

              AE -->|auth result| SC["Software Component"]
              SC -.->|no access| US
          ```

        - **Option 2 — Software-Owned User Store:** It is part of the software component, this means when the authentication engine needs to check the user authentication data, it goes to the software component, and asks it for the data.

          ```mermaid
          flowchart LR
              U([User]) -->|credentials| AE["Authentication Engine"]

              subgraph SC_ENV ["Software Component Environment"]
                  SC["Software Component"]
                  US[("User Store\n(auth + profile data)")]
                  SC <-->|read/write| US
              end

              AE -->|"query: does user exist?"| SC
              SC -->|"response: auth data"| AE
              AE -->|auth result| SC
          ```

        - **Option 3 — Hybrid User Store:** Here there are 2 user stores, one is part of the authentication engine, and the other is part of the software component. The authentication engine first checks its own user store, and if it doesn't find the user there, it goes to the software component to check its user store.

          The difference with hybrid is that the Authentication Data store only has authentication related data, while the Software Component User Store has more data about the user, like profile data, preferences, etc. So, if the authentication engine doesn't find the user in its own store, it goes to the software component to check if the user exists there. The Software Component User Store is usually used for Components needs.

          ```mermaid
          flowchart LR
              U([User]) -->|credentials| AE

              subgraph AE_ENV ["Authentication Engine Environment"]
                  AE["Authentication Engine"]
                  AUS[("Auth User Store\n(auth data only)")]
                  AE <-->|"1. check here first"| AUS
              end

              subgraph SC_ENV ["Software Component Environment"]
                  SC["Software Component"]
                  SUS[("Software User Store\n(profile, preferences,\napp-specific data)")]
                  SC <-->|read/write| SUS
              end

              AE -->|"2. not found? query SC"| SC
              SC -->|"3. fallback auth data"| AE
              AE -->|auth result| SC
          ```

    - The Hybrid approach has the advantage of sepration of concern, well-defined boundaries, and better security, since the authentication engine only has access to the authentication data, while the software component has access to the user profile and other data. However, it also adds complexity to the system, since there are now 2 user stores to manage and maintain. This is the reason why it's a preffered one.

  - Authentication Engine:

    - Here, we have 2 main options:

      - **Option 1 — Self Developed Authentication Engine:** This is when the authentication engine is developed in-house, and is part of the software component. This approach gives more control over the authentication process, but also requires more effort to develop and maintain.

      - **Option 2 — Third-Party Authentication Engine:** This is when the authentication engine is a third-party service, and is not part of the software component. This approach reduces the effort required to develop and maintain the authentication process, but also reduces control over the authentication process.

    - Using 3rd party engine is the preferred approach. And, why we prefer them, they are robust, and designed to work with huge number of authentication methods, and have built in redundancy mechanism. Secondly, it's flexible, this flexibility is in terms of authentication methods they offer.

    These engines sometimes, come with a built in user store, so you don't have to worry about it. It's heavily monitored so if they have any problem, you will be alertd immediately. They can be easily managed using easy to use management console, or even a convinient API. Some provide great SSO capablity, with stands for `Single Sign-On`. and preserve identity for subsequent logins into other systems, thus eliminating the need to log into each and every sytem seprately. And, these engines are usually standard based, and are compatible with the latest technologies in use.

- Most of these 3rd party engines include:

  - `Azure Active Directory (AD)`: A cloud-based identity and access management service provided by Microsoft. It offers features like single sign-on, multi-factor authentication, and integration with various applications and services.

  - `okta`: A cloud-based identity and access management service that provides features like single sign-on, multi-factor authentication, and user lifecycle management. It supports integration with various applications and services.

  - `Auth0`: A cloud-based identity and access management service that provides features like single sign-on, multi-factor authentication, and user management. It supports integration with various applications and services.

  - `AWS IAM (Identity and Access Management)`: A service provided by Amazon Web Services that allows you to manage access to AWS resources. It provides features like user and group management, role-based access control, and integration with various applications and services.

  - `Centrify`: A cloud-based identity and access management service that provides features like single sign-on, multi-factor authentication, and privileged access management. It supports integration with various applications and services.

  - `RSA SecurID`: A hardware and software-based authentication solution that provides features like two-factor authentication, single sign-on, and integration with various applications and services.

- Authentication is divided into 3 factors:

  - **Something you know:** This is something that the user knows, like a password, PIN, or security question. This is the most common form of authentication.

  - **Something you have:** This is something that the user has, like a smart card, token, or mobile device. This form of authentication is often used in conjunction with something you know for two-factor authentication.

  - **Something you are:** This is something that the user is, like a fingerprint, facial recognition, voice recognition or biometric data. This form of authentication is often used in conjunction with something you know or something you have for multi-factor authentication.

- When designing an authentication system, it is important to consider the right authentication factors for the system. And, there are some considerations that need to be taken into account. 

- Selecting Authentication Type: When designing an authentication system, it is important to consider the right authentication factors for the system. And, there are some considerations that need to be taken into account.

  - **Feasibility**: The feasibility of implementing a particular authentication factor should be considered. For example, if the system is designed for mobile devices, then biometric authentication may be more feasible than something you have.

  - **Ease of Use**: The ease of use of a particular authentication factor should be considered. For example, if the system is designed for a wide range of users, then something you know may be more user-friendly than something you are. Imagine a user who owns a smartphone but is not tech-savvy, and is not familiar with biometric authentication. In this case, something you know may be more user-friendly than something you are, in this case you would use something like pin or password.

  - **Sensitivity of Data**: The sensitivity of the data being protected should be considered. For example, if the system is designed to protect sensitive financial data, then multi-factor authentication may be more appropriate than single-factor authentication.

- For extremely sensitive data, it is recommended to use multi-factor authentication (MFA), which combines two or more authentication factors to provide an additional layer of security. For example, a user may be required to enter a password (something they know) and provide a fingerprint scan (something they are) to access the system.

- When choosing Authentication Engine, make sure it supports MFA, and is compatible with the latest technologies in use. It should also be flexible enough to support various authentication methods, and should be easy to manage and monitor. You don't want to find yourself in a situation where you have to change the authentication engine because it doesn't support the latest technologies or when authentication requirements change. So, make sure you choose an authentication engine that is flexible and can adapt to changing requirements.

- This should all come from out of the box, and you should not have to do any custom development for it. If you have to do custom development for it, then it's a sign that the authentication engine is not flexible enough to support your requirements.

### Software Component

- The Software Component must know who it is working with whether it's human, computer, other software etc.

- The Software Component should never allow annonymous access to the application or data. It should always require authentication and authorization before granting access to any resources.



- Now, let's take the scenario of Auth Owned User Store Authentication Engine, where the Authentication Engine interact directly with the User Store, and the User details are passed to the Software Component after successful authentication. So, is there criteria for how User details should be passed to the Software Component? Yes, there are some criteria that need to be considered when passing user details from the Authentication Engine to the Software Component, and that's User Token also known as Session Token or JWT (JSON Web Token) or User Identity Token.

    ```mermaid
    flowchart LR
        U([User]) -->|1. User Authenticates| AE

        subgraph AE_ENV ["Authentication Engine Environment"]
            AE["Authentication Engine"]
            US[("User Store\n(auth data only)")]
            AE <-->|2. User details verified| US
        end

        AE -->|3. User passed to component| SC["Software Component"]
        SC -.->|Access granted| US
    ```

#### User Identity Token

- The User Token is a secure way to pass user details from the Authentication Engine to the Software Component, and it contains information about the authenticated user, such as their username, roles, and permissions.

- It contains the data generated from the Authentication Engine. And, it's most important attribute of this token is that it must be secure. If it's not secure, then it can be tampered with, and the Software Component will not be able to trust the user details passed to it. So, it's important to ensure that the User Token is secure, and cannot be tampered with.

- These User tokens must be standard based so that it is compatible with the latest technologies in use, and can be easily integrated with other systems. Some of the popular standards for User Tokens are JWT (JSON Web Token), SAML (Security Assertion Markup Language), and OAuth (Open Authorization).

 The Authentication protocols exist for this very reason.

#### Authentication Protocols

- Authentication protocols basically defines 3 things:

  - Participants in the Authentication process
  - Flow of the Authentication process
  - Format of the data passed

- Authentication protocols in use today include:

  - NTLM (NT LAN Manager): An older authentication protocol used in Windows environments. It is considered less secure than modern protocols and is being phased out in favor of more secure alternatives.
  - Kerberos: A network authentication protocol that uses tickets to allow nodes to prove their identity securely. It is widely used in enterprise environments and provides strong security features.
  - OAuth 2.0: An open standard for access delegation commonly used for token-based authentication and authorization on the internet. It allows users to grant third-party applications limited access to their resources without sharing their credentials.

### OAuth 2.0

>[!IMPORTANT]
> OAuth 2.0 is a open standard for access delegation commonly used for token-based authentication and authorization on the internet. It allows users to grant third-party applications limited access to their resources without sharing their credentials.

- Standard protocol for authnetication and authorization. It is mainly used in web-based applications. OAuth 2.0 has many moving problems and is quite complicated to implement.

- Let's go through the components of OAuth 2.0:

  <table>
    <thead>
      <tr>
        <th>Component</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>User</td>
        <td>The component who wants to access protected resources in the API. Can be a Software or actual human user</td>
      </tr>
      <tr>
        <td>Client Application</td>
        <td>The Client Application is Application accessing the API, so the user is using the client app in order to access the API on the server</td>
      </tr>
      <tr>
        <td>Authorization Server</td>
        <td>Authorizes the user for the Client Application</td>
      </tr>
      <tr>
        <td>Resource Server</td>
        <td>The API being accessed.</td>
      </tr>
    </tbody>
  </table>

- Here's a diagram showing the flow of OAuth 2.0:

  ```mermaid
  sequenceDiagram
      autonumber
      actor U as User
      participant C as Client Application
      participant AS as Authorization Server
      participant RS as Resource Server (API)

      U->>C: Wants to access protected resource
      C->>AS: Redirect user to /authorize<br/>(client_id, redirect_uri, scope, state)
      AS->>U: Show login & consent screen
      U->>AS: Authenticate & grant consent
      AS->>C: Redirect back with Authorization Code
      C->>AS: Exchange code for token<br/>(code, client_id, client_secret)
      AS->>AS: Validate code & client credentials
      AS->>C: Access Token (+ optional Refresh Token)
      C->>RS: API request with<br/>Authorization: Bearer access_token
      RS->>RS: Validate token (signature, expiry, scope)
      RS->>C: Protected resource
      C->>U: Display data

      Note over C,AS: When Access Token expires
      C->>AS: Refresh Token
      AS->>C: New Access Token
  ```

  ![](../imgs/oauth-flow-1080p.gif)

>[!NOTE]
>- In order for OAuth 2.0 to work, the Client Application/Resource Server must be registered with the Authorization Server or Authorization Server must be familiar with resource server.
>- The Process is called `App Registration`. The Resource Server comes to authorization server and registers itself.
>- The Access Token is a short-lived token that is used to access the protected resource provided by the Authorization Server to access the Resource Server.

#### JWT (JSON Web Token)

![](../imgs/jwt-train-4k.gif)

- The access token is usually a JWT (JSON Web Token), which contains the data the server needs in order to authenticate the user.

- JWT is a compact, URL-safe means of representing claims to be transferred between two parties. The claims in a JWT are encoded as a JSON object that is used as the payload of a JSON Web Signature (JWS) structure or as the plaintext of a JSON Web Encryption (JWE) structure, enabling the claims to be digitally signed or integrity protected with a Message Authentication Code (MAC) and/or encrypted.

- The JWT consists of three parts:

  - Header: The header typically consists of two parts: the type of the token (JWT) and the signing algorithm being used, such as HMAC SHA256 or RSA.

    ```json
    {
      "alg": "HS256",
      "typ": "JWT"
    }
    ```

  - Payload: The payload contains the claims. Claims are statements about an entity (typically, the user) and additional data. In simple words data about the user. There are three types of claims: registered, public, and private claims.

    ```json
    {
      "sub": "1234567890",
      "name": "John Doe",
      "iat": 1516239022
    }
    ```

  - Signature: To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.

    ```json
    HMACSHA256(
      base64UrlEncode(header) + "." +
      base64UrlEncode(payload),
      secret)
    ```

- The 3 parts of JWT are encoded using Base64 Encoding Algorithm, and concatenated with a dot (.) separator. The resulting string is the JWT, which can be used for authentication and authorization purposes. It looks like this:

  ```json
  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
  ```

- You might be thinking what the REST API has to do with JWT. Well, REST APIs are stateless, and they don't maintain any session state on the server side. So, when a client makes a request to a REST API, it needs to provide some form of authentication to prove its identity. This is where JWT comes in.

- JWT is sent with `Authorization: bearer <token>` header in the HTTP request to the REST API. The REST API can then verify the JWT and extract the user information from it, allowing it to authenticate and authorize the request. It can also be sent in body or request parameter but is not recommended as it can be logged in server logs or browser history, and can be intercepted by attackers. So, it's recommended to send JWT in the Authorization header.

## Authorization

![](../imgs/1758555913113.gif)

>[!IMPORTANT]
> Authorization is the process of determining what resources and actions an authenticated user, device, or system is allowed to access. It ensures that only authorized entities can perform specific actions or access sensitive data.

- With authorization, we mainly aim to protect against Disclosure and Alteration of data. It is important to ensure that only authorized entities can access sensitive data and perform specific actions, and that they are granted the appropriate level of access based on their roles and permissions.

### Principle of Least Privilege (PoLP)

![](../imgs/least-privilege-4k.gif)

>[!NOTE]
> Authorization is based on the Principle of Least Privilege (PoLP), which states that users, devices, or systems should be granted the minimum level of access necessary to perform their tasks. This helps to reduce the risk of unauthorized access and potential security breaches.

- There are 2 types of authorization:

  - **Action Authorization:** Determines what actions an authenticated user, device, or system is allowed to perform on specific resources. For example, a user may be authorized to read data from a database but not to modify or delete it.

  - **Data Authorization:** Determines what data an authenticated user, device, or system is allowed to access. For example, a user may be authorized to access only their own records in a database but not the records of other users.

### RBAC(Role-Based Access Control)

![](../imgs/rbac-hotel-4k.gif)

- With RBAC, we have 3 main elements:

  - **Users:** The individuals or entities that require access to resources. Users can be assigned to one or more roles based on their responsibilities and job functions.

  - **Roles:** A collection of permissions that define what actions a user can perform and what resources they can access. Roles are typically based on job functions or responsibilities within an organization.

  - **Authorizations**: The process of granting or denying access to resources based on the user's assigned roles and permissions. When a user attempts to access a resource, the system checks their assigned roles and determines whether they have the necessary permissions to perform the requested action.

- Let's understand this with an example:

  - Consider a **Hotel Management System (HMS)** used by hotel staff and by guests through the hotel's website/app. Every person logs in first (authentication), and then the HMS decides what each one can see and do (authorization).

    **Step 1: Separate the 3 RBAC elements**

    | Element | What it is in the hotel | How often it changes | Example |
    | --- | --- | --- | --- |
    | **User** | A real person with a login account | Often (staff join/leave, new guests every day) | Bob (employee ID `E-102`), Frank (guest ID `G-5531`) |
    | **Role** | A job function or responsibility | Rarely (only when the hotel restructures) | `Receptionist`, `Housekeeping`, `Guest` |
    | **Authorization (Permission)** | One allowed action on one resource, written as `resource:action` | When business rules change | `booking:update`, `room_status:update`, `refund:approve` |

    >[!TIP]
    > Users are **never** given permissions directly. Users get **roles**, and roles carry **permissions**. When Bob resigns, the admin removes one user→role link. When a new receptionist joins, the admin assigns one role, and they get every receptionist permission at once.

    **Step 2: Map users to roles, and roles to permissions**

    ```mermaid
    flowchart LR
        subgraph USERS["USERS (who)"]
            direction TB
            alice["Alice"]
            bob["Bob"]
            grace["Grace"]
            carol["Carol"]
            erin["Erin"]
            frank["Frank<br/>(hotel guest)"]
        end

        subgraph ROLES["ROLES (job function)"]
            direction TB
            MGR["Hotel Manager"]
            REC["Receptionist"]
            HK["Housekeeping"]
            ACC["Accountant"]
            GST["Guest"]
        end

        subgraph PERMS["PERMISSIONS (what is allowed)"]
            direction TB
            P1["booking: create / read / update / delete<br/>(all bookings)"]
            P2["booking: create / read / cancel<br/>(own bookings only)"]
            P3["guest_profile: read / update"]
            P4["room_status: read / update"]
            P5["invoice: create / read<br/>payment: collect<br/>refund: request"]
            P6["invoice: update<br/>refund: approve<br/>report: read"]
            P7["room_rate: update<br/>staff: manage<br/>audit_log: read"]
        end

        alice --> MGR
        bob --> REC
        grace --> REC
        grace --> ACC
        carol --> HK
        erin --> ACC
        frank --> GST

        MGR --> P1
        MGR --> P6
        MGR --> P7
        REC --> P1
        REC --> P3
        REC --> P5
        HK --> P4
        ACC --> P6
        GST --> P2

        classDef user fill:#1e293b,stroke:#38bdf8,color:#e2e8f0
        classDef role fill:#3b0764,stroke:#c084fc,color:#f5f3ff
        classDef perm fill:#064e3b,stroke:#34d399,color:#ecfdf5
        class alice,bob,grace,carol,erin,frank user
        class MGR,REC,HK,ACC,GST role
        class P1,P2,P3,P4,P5,P6,P7 perm
    ```

    - Notice the relationships are **many-to-many**:
      - One role, many users: Bob **and** Grace are both `Receptionist`.
      - One user, many roles: Grace works the front desk in the morning and does the accounts in the evening, so she has `Receptionist` **and** `Accountant`. Her effective permissions are the **union** of both roles.

    **Step 3: The permission matrix (who can do what)**

    > `C` = Create, `R` = Read, `U` = Update, `D` = Delete/Cancel, `—` = No access, **(own)** = only records that belong to that user.

    | Resource | Hotel Manager | Receptionist | Housekeeping | Accountant | Guest |
    | --- | :---: | :---: | :---: | :---: | :---: |
    | Room availability | R | R | R | — | R |
    | Bookings | C R U D | C R U D | — | R | C R D **(own)** |
    | Guest profile (name, phone, ID proof) | R | R U | — | — | R U **(own)** |
    | Room status (clean / dirty / maintenance) | R U | R | R U | — | — |
    | Invoices | R | C R | — | R U | R **(own)** |
    | Payments | R | C (collect at desk) | — | R | C (pay own bill) |
    | Refunds | Approve | Request | — | Approve | — |
    | Room rates & discounts | R U | R | — | R | R (public rates) |
    | Staff records | C R U D | — | — | R (payroll) | — |
    | Financial reports | R | — | — | C R | — |
    | Audit logs | R | — | — | R | — |

    - How the **Principle of Least Privilege** shows up in this matrix:
      - **Housekeeping** only needs to know which room is dirty and which is clean. They see `Room 305: Dirty`, **not** the guest's name, phone number or passport scan.
      - **Receptionist** can *request* a refund but cannot *approve* it. **Accountant** approves it. Splitting one task between two people like this is called **Separation of Duties** (also called the *maker-checker* rule), and it stops a single insider from refunding money to themselves.
      - **Accountant** can read bookings to match them against payments, but cannot change them.
      - **Guest** gets the same kind of actions as the receptionist on bookings, but only on their **own** data.
      - **Audit logs** cannot be updated or deleted by anyone, not even the Manager. They are append-only, so nobody can cover their tracks.

    **Step 4: How the HMS makes the decision**

    - Every request goes through the same checks. This is where the 2 types of authorization from above come in: first **Action Authorization** (*is this role allowed to do this action at all?*), then **Data Authorization** (*is this user allowed to do it on this specific record?*).

    ```mermaid
    flowchart TD
        A["Request arrives<br/>PATCH /api/bookings/BK-1042<br/>Authorization: Bearer JWT"] --> B{"Is the token valid?<br/>signature + expiry"}
        B -- No --> X1["401 Unauthorized<br/>(authentication failed)"]
        B -- Yes --> C["Read user ID and roles<br/>from the token claims"]
        C --> D{"ACTION AUTHORIZATION<br/>Does any of the user's roles<br/>grant booking:update?"}
        D -- No --> X2["403 Forbidden"]
        D -- Yes --> E{"DATA AUTHORIZATION<br/>Is BK-1042 inside the<br/>user's data scope?"}
        E -- No --> X3["403 Forbidden<br/>(or 404 to hide that it exists)"]
        E -- Yes --> F["Allowed: update booking"]
        F --> G[("Audit log")]
        X2 --> G
        X3 --> G

        classDef deny fill:#7f1d1d,stroke:#f87171,color:#fef2f2
        classDef allow fill:#064e3b,stroke:#34d399,color:#ecfdf5
        classDef check fill:#1e293b,stroke:#38bdf8,color:#e2e8f0
        class X1,X2,X3 deny
        class F allow
        class B,D,E check
    ```

    - Denied requests are logged too. A housekeeping account that suddenly makes 200 requests to `/api/guests` is a strong sign of a stolen account or a curious insider.

    **Step 5: Walk through real requests**

    | # | User (Role) | What they try to do | Action check | Data check | Result |
    | --- | --- | --- | --- | --- | --- |
    | 1 | Bob (Receptionist) | Extend checkout of booking `BK-1042` by one night | `booking:update` ✅ | All bookings ✅ | ✅ **Allowed** |
    | 2 | Carol (Housekeeping) | Mark Room 305 as `Clean` | `room_status:update` ✅ | Not needed | ✅ **Allowed** |
    | 3 | Carol (Housekeeping) | View the phone number of the guest in Room 305 | `guest_profile:read` ❌ | Not reached | ❌ **403 Forbidden** |
    | 4 | Frank (Guest) | View his own booking `BK-1042` | `booking:read` (own) ✅ | Owner is Frank ✅ | ✅ **Allowed** |
    | 5 | Frank (Guest) | Change the URL to `/api/bookings/BK-1043` (another guest's booking) | `booking:read` (own) ✅ | Owner is **not** Frank ❌ | ❌ **403 / 404** |
    | 6 | Bob (Receptionist) | Approve a ₹8,000 refund | `refund:approve` ❌ (he can only request) | Not reached | ❌ **403**, sent to an Accountant |
    | 7 | Grace (Receptionist + Accountant) | Approve the refund **she herself** requested | `refund:approve` ✅ (from Accountant role) | Separation of Duties rule: requester must not be approver ❌ | ❌ **Denied** |
    | 8 | Erin (Accountant) | Lower the weekend room rate | `room_rate:update` ❌ | Not reached | ❌ **403 Forbidden** |
    | 9 | Alice (Hotel Manager) | Lower the weekend room rate | `room_rate:update` ✅ | Not needed | ✅ **Allowed** |

    - Request 5 is the most important one for us as security people. Frank passes the action check, because guests *are* allowed to read bookings. If the developer forgets the **data** check, Frank can read every guest's booking by changing the ID in the URL. This bug is called **IDOR (Insecure Direct Object Reference)**, and it is part of **Broken Access Control**, the #1 risk in the OWASP Top 10.

    ```mermaid
    sequenceDiagram
        autonumber
        actor F as Frank (Guest)
        participant API as HMS API
        participant PE as Policy Engine
        participant DB as Bookings DB

        F->>API: GET /api/bookings/BK-1042<br/>Bearer JWT (sub=G-5531, roles=[guest])
        API->>DB: Fetch BK-1042
        DB-->>API: owner_id = G-5531
        API->>PE: Can G-5531 [guest] do booking:read on BK-1042?
        PE-->>API: ALLOW (role grants booking:read:own, owner matches)
        API-->>F: 200 OK + booking details

        F->>API: GET /api/bookings/BK-1043<br/>(same token, ID changed by hand)
        API->>DB: Fetch BK-1043
        DB-->>API: owner_id = G-7810
        API->>PE: Can G-5531 [guest] do booking:read on BK-1043?
        PE-->>API: DENY (role allows own bookings only, owner does not match)
        API-->>F: 404 Not Found
        Note over API,PE: Without the owner check,<br/>this would return another guest's name, dates and phone number (IDOR)
    ```

    **Step 6: The same rules in code**

    ```python
    # Roles -> permissions. Users are never listed here.
    ROLE_PERMISSIONS = {
        "manager": {
            "room:read", "booking:create", "booking:read", "booking:update", "booking:delete",
            "guest_profile:read", "room_status:read", "room_status:update",
            "invoice:read", "payment:read", "refund:approve", "room_rate:read", "room_rate:update",
            "staff:create", "staff:read", "staff:update", "staff:delete",
            "report:read", "audit_log:read",
        },
        "receptionist": {
            "room:read", "booking:create", "booking:read", "booking:update", "booking:delete",
            "guest_profile:read", "guest_profile:update", "room_status:read",
            "invoice:create", "invoice:read", "payment:create", "refund:request", "room_rate:read",
        },
        "housekeeping": {"room:read", "room_status:read", "room_status:update"},
        "accountant": {
            "booking:read", "invoice:read", "invoice:update", "payment:read",
            "refund:approve", "room_rate:read", "staff:read",
            "report:create", "report:read", "audit_log:read",
        },
        "guest": {
            "room:read", "room_rate:read",
            "booking:create:own", "booking:read:own", "booking:delete:own",
            "guest_profile:read:own", "guest_profile:update:own",
            "invoice:read:own", "payment:create:own",
        },
    }

    # Users -> roles. This is the only part that changes when staff join or leave.
    USER_ROLES = {
        "alice": ["manager"],
        "bob":   ["receptionist"],
        "grace": ["receptionist", "accountant"],
        "carol": ["housekeeping"],
        "erin":  ["accountant"],
        "G-5531": ["guest"],  # Frank
    }


    def is_authorized(user_id, permission, record=None):
        # Effective permissions = union of all the user's roles
        granted = set()
        for role in USER_ROLES.get(user_id, []):
            granted |= ROLE_PERMISSIONS[role]

        # 1. Action authorization, unrestricted: e.g. a receptionist reads ANY booking
        if permission in granted:
            return True

        # 2. Action + data authorization: e.g. a guest reads only THEIR booking
        if f"{permission}:own" in granted and record is not None:
            return record["owner_id"] == user_id

        # 3. Anything not explicitly granted is denied (deny by default)
        return False


    def can_approve_refund(user_id, refund):
        # Separation of Duties sits on top of RBAC
        return is_authorized(user_id, "refund:approve") and refund["requested_by"] != user_id


    is_authorized("bob", "booking:update")                              # True
    is_authorized("carol", "guest_profile:read")                        # False
    is_authorized("G-5531", "booking:read", {"owner_id": "G-5531"})     # True
    is_authorized("G-5531", "booking:read", {"owner_id": "G-7810"})     # False, IDOR blocked
    can_approve_refund("grace", {"requested_by": "grace"})              # False
    ```

>[!IMPORTANT]
>- **Deny by default:** if a permission is not explicitly granted to one of the user's roles, the answer is **no**.
>- **Check on the server, on every request:** hiding the "Approve Refund" button from a receptionist in the UI is not authorization. An attacker can send the API request directly with Burp Suite or `curl`.
>- **Check both the action and the data:** `booking:read` alone is not enough. The server must also confirm that the booking belongs to the user, or IDOR follows.
>- **Watch for role explosion:** RBAC works well while there are a few clear job functions. If the hotel starts needing rules like "receptionists of the Goa branch, only during their shift", plain roles stop scaling. That is where **ABAC (Attribute-Based Access Control)** comes in, which decides using attributes such as branch, time and shift.

- So, the questions that might arise in your mind is where are the roles managed?? Well, this can happen in one of the 2 places.

  - In Authentication Engine: In this case, the Authentication Engine manages the roles and permissions, and the Software Component queries the Authentication Engine for the roles and permissions of the authenticated user. This approach has the advantage of centralizing the management of roles and permissions, but it also adds complexity to the system, since the Software Component needs to query the Authentication Engine for every request. Basically, User Groups in Active Directory are used to manage roles and permissions.

    The only thing that must not be forgotten in this is case is the user token must contain the roles and permissions of the authenticated user, so that the Software Component can make authorization decisions without having to query the Authentication Engine for every request.

  - In Software Component: In this case, the Software Component manages the roles and permissions, and the Authentication Engine only authenticates the user. This approach has the advantage of simplicity, since the Software Component does not need to query the Authentication Engine for every request, but it also has the disadvantage of decentralizing the management of roles and permissions, since each Software Component needs to manage its own roles and permissions. This approach is not preferred.

    The Roles in this case are retrived after reciving the user token from the authentication engine.

- From a Architect's perspective:

  - Decide on Role Management, whether it would be in Authentication Engine or Software Component. If it's in Authentication Engine, then make sure the user token contains the roles and permissions of the authenticated user, so that the Software Component can make authorization decisions without having to query the Authentication Engine for every request. Or, if it's in Software Component, then make sure the Software Component manages the roles and permissions, and the Authentication Engine only authenticates the user.

  - If the roles is part of Software Component, then make sure the Software Component manages the roles and permissions, and the Authentication Engine only authenticates the user. This approach has the advantage of simplicity, since the Software Component does not need to query the Authentication Engine for every request, but it also has the disadvantage of decentralizing the management of roles and permissions, since each Software Component needs to manage its own roles and permissions. The Architect has to design the roles tables, data access etc.

  - Design Authorization Implementation:

    - Recommend libraries and frameworks for action authorization.
    - Decide and Design Data Authorization Implementation.
      - Utilize the built-in features of the database management system (DBMS) to enforce data authorization rules. For example, use row-level security (RLS) or access control lists (ACLs) to restrict access to specific rows or columns in a table based on the user's roles and permissions.
      - Self Develop a custom authorization layer in the application code that checks the user's roles and permissions against the requested data before allowing access. This can be done by implementing middleware or interceptors that perform authorization checks before executing the requested action.

## Secure Communication

- Secure communication means data in transit is protected from eavesdropping, tampering, and impersonation. It ensures that the data exchanged between clients and servers remains confidential and maintains its integrity.

- When you work in cybersecurity, you will come across the term, `Data in Transit` and `Data at Rest`. Data in Transit refers to data that is being transmitted over a network, while Data at Rest refers to data that is stored on a device or server. Both types of data need to be protected, but the methods of protection may differ.

- For example, we make a REST API call let's say /profile/<USER_ID> to get the profile of a user, the data is fetched from the database, and returns it to the client. Now, here we have to protect the data in transit which is the data of the user profile being transmitted over the network.

- He, we have to ensure:

  - Confidentiality
  - Data Consistency/Integrity

- We need this to make sure that, sensisitive data is not leaked to unauthorized parties, and to prevent MITM (Man-in-the-Middle) attacks, where an attacker intercepts and modifies the data being transmitted between the client and server.

- To avoid this, there are mainly 3 protcols that are used to secure communication:

  - **HTTPS (Hypertext Transfer Protocol Secure)**: HTTPS is an extension of HTTP that uses SSL/TLS to encrypt the data transmitted between the client and server. It ensures that the data remains confidential and cannot be intercepted or modified by unauthorized parties. HTTPS is widely used for secure communication on the web, and it is recommended to use HTTPS for all web applications.

  - **SSL (Secure Sockets Layer)**: SSL is a cryptographic protocol that provides secure communication over a network. It encrypts the data transmitted between the client and server, ensuring that it remains confidential and cannot be intercepted or modified by unauthorized parties. SSL is commonly used for secure communication on the web, but it has been largely replaced by TLS.

  - **TLS (Transport Layer Security)**: TLS is the successor to SSL and provides enhanced security features. It encrypts the data transmitted between the client and server, ensuring that it remains confidential and cannot be intercepted or modified by unauthorized parties. TLS is widely used for secure communication on the web and is recommended for all web applications.

### SSL (Secure Sockets Layer)

- It was developed by Netscape in 1994 to secure communication over the internet. SSL uses a combination of symmetric and asymmetric encryption to provide confidentiality, integrity, and authenticity of data transmitted between clients and servers.

- It has 3 versions: SSL 1.0, SSL 2.0, and SSL 3.0. SSL 1.0 was never released to the public due to security flaws, while SSL 2.0 and SSL 3.0 were widely used but are now considered insecure and deprecated.

- It is not in use anymore, and has been replaced by TLS (Transport Layer Security) which is a more secure and efficient protocol for secure communication over the internet.

### TLS (Transport Layer Security)

- TLS is the successor to SSL and provides enhanced security features. It encrypts the data transmitted between the client and server, ensuring that it remains confidential and cannot be intercepted or modified by unauthorized parties. TLS is widely used for secure communication on the web and is recommended for all web applications.

- It's first version was TLS 1.0, which was released in 1999 as an upgrade to SSL 3.0. Since then, several versions of TLS have been released, with the latest version being TLS 1.3, which was released in 2018.

- TLS uses symmetric cryptography to encrypt the data transmitted between the client and server, ensuring that it remains confidential and cannot be intercepted or modified by unauthorized parties. It also uses asymmetric encryption to establish a secure connection between the client and server, ensuring that the data is transmitted securely.

- Unique keys are generated for each session, which ensures that even if an attacker intercepts the data, they will not be able to decrypt it without the session key. This provides an additional layer of security and protects against eavesdropping and tampering.

- It uses shared keys to encrypt the data transmitted between the client and server, ensuring that it remains confidential and cannot be intercepted or modified by unauthorized parties. The shared keys are generated during the TLS handshake process, which establishes a secure connection between the client and server.

- Parties are authenticated using Public Key Infrastructure (PKI) and digital certificates, which ensures that the data is transmitted securely and cannot be intercepted or modified by unauthorized parties. The digital certificates are issued by trusted Certificate Authorities (CAs) and contain information about the identity of the parties involved in the communication.

- Also, the messages transmitted includes a Message Authentication Code (MAC), which ensures that the data has not been tampered with during transmission. The MAC is generated using a cryptographic hash function and is included in the message, allowing the recipient to verify the integrity of the data.

- Secure communication is out of the scope of this architecture course, but it is important to understand the basics of secure communication and the protocols used to secure data in transit. In the next lesson, we will discuss about Secure Communication in detail, and how to implement it in your applications.

- As a cybersecurity architect, secure communication must not affect the architecutre. It should have negligible affect on the performance and the availability of the system. It should be implemented in such a way that it does not introduce any new vulnerabilities or attack vectors. It should be implemented in a way that it is easy to maintain and update, and it should be compatible with existing systems and protocols. Make sure the secure protocols are in place.