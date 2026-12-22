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