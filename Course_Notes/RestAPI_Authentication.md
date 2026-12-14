# 61a. REST API Authentication

## <ins> REST API Authentication </ins>

<ins>Authentication</ins> is the process of validating the identity of the user or system to ensure legitimate access to resources.

- In the case of an API, the resource is the application and its data.

Without authentication, unauthorized users can send API requests, potentially accessing sensitive data or modifying the application.

- Implementing a reliable authentication method is essential in protecting applications and data.

Many APIs track usage for analytics and billing purposes.

- eg: charging customers according to how much they use the API.

<img width="624" height="237" alt="image" src="https://github.com/user-attachments/assets/8382ea30-d307-44ff-8933-4daeeb4773e9" />

---

### <ins>Types of REST API Authentication</ins>

REST APIs use various types of authentication to verify client identity and secure access to resources.

- These are also called <ins>methods</ins> or <ins>schemes.</ins>

There are <ins>four types</ins>:

1. <ins>Basic Authentication</ins>:
    - Sends a username and password in every request, encoded in Base64.
2. <ins>Bearer authentication</ins>:
    - Uses a token (bearer token) as an HTTP header in each the request to verify the client’s identity.
3. <ins>API Key Authentication</ins>:
    - Requires a unique key, typically included as an HTTP header, to authenticate API requests.
4. <ins>OAuth2.0</ins>:
    - A secure framework that grants access via access tokens, commonly used for delegated access and third-party authentication.

---

### <ins>Basic Authentication</ins>

<ins>Basic Authentication</ins> includes a username and password in the HTTP Headers of each API request for authentication.

<img width="790" height="263" alt="image" src="https://github.com/user-attachments/assets/d5c80c97-3c4f-4c7f-9513-020230b740f0" />

These credentials are <ins>encoded</ins> in Base64 format but NOT <ins>encrypted</ins>.

- <ins>Base64</ins> is an encoding scheme, which is simply a way of representing data.
- Unlike encryption, it is not secure and can easily be decoded.
- Always use HTTPS (TLS) for security.

The username/password are sent in the format `*username : password*`, encoded in Base64.

- For example, `*jeremy:ccna`* would be sent as `amVyZW150mNjbmE=`
- You can encode/decode Base64 at https://www.base64decode.org/

<ins>Advantages</ins>:

- Simple and easy to implement.

<ins>Disadvantages</ins>:

- Since credentials are sent in every request, attackers could steal them if the connection is not properly secured.
- Even if using HTTPS for encryption, relying solely on a username/password combination isn’t particularly secure.

<img width="660" height="132" alt="image" src="https://github.com/user-attachments/assets/5d7b58e2-a845-4caa-a2f4-92fa06b42258" />

---

### <ins>Bearer Authentication</ins>

<ins>Bearer authentication</ins> (a form of token-based authentication) uses a token instead of username/password.

- The client first obtains a token by authenticating with an authorization server.
    - This can be done using <ins>Basic Authentication</ins> or another method.
- For each API call, the client includes the token in the HTTP Authorization header.
    - Eg: `Authorization: Bearer ya29.a0ARrdaM8`

The term <ins>bearer</ins> means that anyone who possesses the token can use it.

- If an attacker steals the token, they can make API calls as if they were the legitimate user.
- To mitigate against this, <ins>tokens expire</ins> after a set period of time.

<ins>Advantages</ins>:

- More secure than Basic Authentication (no need to transmit the same username/password for every API call).
- Tokens expire, so a stolen token will only be temporarily valid.

<ins>Disadvantages</ins>:

- If a token is stolen, the attacker can access the API until it expires.
- Tokens need to be refreshed periodically, adding extra complexity to implement.
- Should only be used with HTTPS.

<img width="534" height="181" alt="image" src="https://github.com/user-attachments/assets/814ff619-8909-487a-85cd-1bb981323bfc" />

---

### <ins>API Key Authentication</ins>

<ins>API Key Authentication</ins> uses a static key issued by the API provider.

- The client uses this key in each API call for authentication.
- Unlike <ins>bearer tokens</ins>, the <ins>API key</ins> is static and remains valid until revoked.

API Keys can be sent in:

- The HTTP Authorization header (recommended).
- The URL (eg: add `?api_key=abcd1234` to the end of the URL)
    - Not recommended! URLs are often logged by web servers, proxies, browsers, etc.
- A cookie (sometimes used for browser-based APIs).

<ins>Advantages</ins>:

- Easier to implement than Bearer Authentication (no need to refresh tokens).
- Good for tracking API usage. Often used by cloud services and third-party APIs.

<ins>Disadvantages</ins>:

- If stolen, the key grants full access until revoked.
- API Keys must be rotated manually to maintain security, whereas tokens expire automatically.

<img width="598" height="133" alt="image" src="https://github.com/user-attachments/assets/b859b2d6-ebfb-48d3-a04e-f3691af03163" />

---

### <ins>OAuth 2.0</ins>

<ins>OAuth2.0</ins> is a secure authentication framework that is widely used in modern web applications.

- It provides access delegation, granting third-party applications limited access to resources on behalf on the resource’s owner.
    - There is no need to share the resource owner’s credentials with the third party.

Examples of OAuth 2.0:

- <ins>Logging in with Google</ins>:
    - Many websites and apps offer the option to log in using your Google account.
- <ins>Connecting apps to social media accounts</ins>:
    - Many apps can be connected to accounts on social media platforms like Instagram, Facebook, LinkedIn, etc.
- <ins>Calendar integration</ins>:
    - A third-party tool can be given access to your Google Calendar to check availability and schedule meetings.

The OAuth 2.0 authentication/authorization process consists of six steps:

1. The <ins>Client App</ins> requests authorization from the resource owner (you) to access the resource (your Google Calendar data).
2. The <ins>Resource Owner</ins> grants authorization by logging into their account (eg: Google account) and giving permission.
3. The <ins>Client App</ins> exchanges the authorization grant for an access token from the Auth Server.
4. The <ins>Auth Server</ins> provides an access token to the client app.
5. The <ins>Client App</ins> sends the access token to the resource server (eg: Google’s server hosting calendar data) to request the resource.
6. The <ins>Resource Server</ins> validates the access token and provides the requested resource (calendar data) to the client app.

<img width="895" height="264" alt="image" src="https://github.com/user-attachments/assets/1854afea-9e4a-4231-8542-3ccf27d081f2" />

The <ins>access token</ins> granted in Step 4. functions just like the token used in <ins>bearer authentication</ins>

- It grants access to the specific resource within the appropriate scope of access (eg: read-only access)
- Access tokens expire after a short period, but OAuth 2.0 uses <ins>refresh tokens</ins> (granted by the Auth Server) to obtain new access tokens without requiring the user to log in every time.

The OAuth 2.0 Authentication Framework is covered in RFC 6749 (https://datatracker.ietf.org/doc/html/rfc6749)

---

### <ins>SUMMARY</ins>

REST API Authentication ensures only authorized users or systems can access an API.

- Without authentication, unauthorized users could access or modify data.

<ins>Four types</ins> (methods/schemes) of REST API authentication:

1. <ins>Basic Authentication</ins>
    - Uses a username / password encoded in Base64, but not encrypted.
    - Requires HTTPS (TLS) for security since cleartext credentials are sent with each request.
2. <ins>Bearer Authentication</ins>
    - Uses a <ins>bearer token</ins>, granted by an Auth server, instead of a username / password for authentication.
    - Tokens <ins>expire</ins> after a short time but can be stolen, if not protected.
    <ins></ins>
3. <ins>API Key Authentication</ins>
    - Uses a <ins>static key</ins> issued by the API provider for authentication.
    - Good for tracking API usage.
    - Easier to implement but <ins>less secure</ins> since stolen keys remain valid until revoked.
    <ins></ins>
4. <ins>OAuth 2.0</ins>
    - Provides <ins>access delegation</ins>, allowing third-party apps <ins>limited access</ins> to resources.
    - Uses access tokens that expire and can be refreshed (with a refresh token) without user reauthentication.
    - Four main parties involved:
        1. Resource Owner
        2. Client App
        3. Auth Server
        4. Resource Server
