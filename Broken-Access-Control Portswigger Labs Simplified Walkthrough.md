# Broken Access Control – PortSwigger Solutions & Testing Reference

## 1. Where to Test

Broken Access Control occurs when an application fails to properly check what an authenticated user is allowed to access or modify.

### Common Parameters to Test

| Parameter | Example |
|---|---|
| `id` | `?id=123` |
| `userId` | `?userId=456` |
| `username` | `?username=carlos` |
| `account` | `?account=administrator` |
| `role` | `role=user` |
| `roleId` | `roleId=2` |
| `admin` | `admin=false` |
| `filename` | `?filename=report.txt` |
| `documentId` | `?documentId=10` |
| `orderId` | `?orderId=100` |

### Common Places to Inspect

1. My Account pages.
2. Admin panels.
3. User profile pages.
4. Password and email update functionality.
5. File downloads.
6. Blog posts and comments.
7. API endpoints.
8. JSON request bodies.
9. Cookies and session-related values.
10. URL parameters containing user identifiers.

**Burp Suite Tip:** Compare requests made by different user roles. Pay attention to cookies, parameters, HTTP methods, and JSON properties.

---

## 2. Apprentice – PortSwigger Solutions

### Lab 1: Unprotected Admin Functionality

**Technique:** Exposed administrative functionality.

**Location:**
```text
/robots.txt
```

**Steps:**
1. Open `/robots.txt`.
2. Inspect the listed paths.
3. Look for an administrative directory.
4. Visit the discovered path.
5. Check whether administrative functionality is accessible without authorization.

**Explanation:**
- `robots.txt` tells search engine crawlers which paths they should avoid.
- It is publicly accessible.
- Administrators sometimes mistakenly expose sensitive paths in this file.

**Key takeaway:** `robots.txt` is not an access control mechanism.

### Lab 2: Unprotected Admin Functionality with Unpredictable URL

**Technique:** Hidden administrative endpoint discovery.

**Steps:**
1. Open the website.
2. Inspect its HTML source code and JavaScript files.
3. Search for references to administrative functionality.
4. Identify the hidden admin URL.
5. Visit the discovered endpoint.

**Explanation:**
- Administrative URLs may be referenced in client-side source code.
- An unpredictable URL does not guarantee security.
- The server must still verify administrator permissions.

**Key takeaway:** Hiding an administrative URL is not a replacement for authorization.

### Lab 3: User Role Controlled by Request Parameter

**Technique:** Cookie-based privilege manipulation.

**Location:** `/admin`

**Steps:**
1. Intercept a request to `/admin`.
2. Inspect the request cookies.
3. Find the `Admin` cookie.
4. Observe whether its value is `false`.
5. In the authorized lab, change the value to `true`.
6. Forward the request and observe the response.

**Explanation:**
- The application uses a client-controlled cookie to determine administrative access.
- Users can modify their own cookies.
- Authorization decisions must not rely on untrusted client-side values.

**Key takeaway:** The server must verify user permissions independently.

### Lab 4: User Role Can Be Modified in User Profile

**Technique:** Mass assignment.

**Location:** `/change-email`

**Steps:**
1. Intercept the email update request.
2. Inspect its JSON body.
3. Identify the existing user-controlled properties.
4. Observe whether additional role-related properties are accepted.
5. In the lab, the extra property is `roleid`.
6. Submit the modified request.
7. Check whether administrative functionality becomes available.

**Example of the vulnerable property:**

```json
{
  "email": "user@example.com",
  "roleid": 2
}
```

**Explanation:**
- The application accepts additional properties that users should not control.
- `roleid` represents the user's role.
- This is a mass assignment vulnerability.

**Key takeaway:** Applications should explicitly allow only permitted fields during profile updates.

### Lab 5: User ID Controlled by Request Parameter

**Technique:** Horizontal privilege escalation.

**Location:** My Account page.

**Steps:**
1. Open the My Account page.
2. Inspect the URL.
3. Identify the `username` parameter.
4. Observe how the application identifies the account.
5. In the lab, change the parameter to another user's username.
6. Observe whether another account's information is returned.

**Explanation:**
- The application uses a user-controlled parameter to identify an account.
- Changing the parameter may expose another user's information.
- This is an example of broken object-level authorization.

**Key takeaway:** Users should only access resources they are authorized to access.

### Lab 6: User ID Controlled by Request Parameter with Unpredictable User IDs

**Technique:** IDOR (Insecure Direct Object Reference).

**Steps:**
1. Open a blog post written by Carlos.
2. Inspect the post and identify Carlos's user ID.
3. Visit the My Account functionality.
4. Observe the account identifier used by the application.
5. In the lab, test the identified ID.
6. Check whether the application returns Carlos's account information.

**Explanation:**
- The application uses a user ID to identify account information.
- The identifier is discoverable through another feature.
- An unpredictable ID does not replace proper authorization checks.

**Key takeaway:** Knowing an object's ID should not automatically grant access to it.

### Lab 7: User ID Controlled by Request Parameter with Data Leakage in Redirect

**Technique:** IDOR.

**Steps:**
1. Open the My Account page.
2. Inspect the request and response.
3. Identify the `id` parameter.
4. Observe how the application handles account identifiers.
5. In the lab, change the identifier to Carlos's account.
6. Inspect the resulting response.

**Explanation:**
- The application uses a numeric identifier to locate account information.
- The server may return sensitive information even when the browser redirects elsewhere.
- Inspect the complete HTTP response in Burp Suite.

**Key takeaway:** A redirect does not guarantee that sensitive information was not already disclosed.

### Lab 8: User ID Controlled by Request Parameter with Password Disclosure

**Technique:** IDOR and sensitive information disclosure.

**Steps:**
1. Open the My Account page.
2. Identify the account identifier.
3. Observe the administrator account reference.
4. In the lab, test the administrator identifier.
5. Inspect the HTTP response.
6. Check whether sensitive account information is disclosed.

**Explanation:**
- The application does not properly restrict access to administrator account data.
- The response may expose sensitive information.
- Authorization must be checked for every requested account.

**Key takeaway:** Account information must not be exposed simply because a user changes an identifier.

### Lab 9: Insecure Direct Object Reference in a File Download

**Technique:** File access control failure.

**Location:** View transcript functionality.

**Steps:**
1. Open the feature that allows users to view a transcript.
2. Intercept the download request.
3. Inspect the filename parameter.
4. Observe how the application identifies the requested file.
5. In the lab, modify the filename to `1.txt`.
6. Inspect the response.

**Explanation:**
- The application uses a filename to identify downloadable content.
- It does not properly verify whether the current user is allowed to access that file.
- Another user's information may become accessible.

**Key takeaway:** File access must be authorized on the server, not based only on the supplied filename.

---

## 3. Practitioner – Broken Access Control

### Lab 10: URL-Based Access Control Can Be Circumvented

**Technique:** Header-based access control bypass.

**Header:**

```http
X-Original-URL: /admin
```

**Steps:**
1. Intercept a request to `/`.
2. Inspect the request headers.
3. In the lab, add the `X-Original-URL` header.
4. Observe how the application handles the rewritten URL.
5. Check whether administrative functionality is exposed.

**Explanation:**
- Some applications or reverse proxies use special headers to determine the requested URL.
- The application may check one URL while the backend processes another.
- This can create an authorization bypass.

**Key takeaway:** Access control must apply to the final resource being requested.

### Lab 11: Method-Based Access Control Can Be Circumvented

**Technique:** HTTP method-based access control bypass.

**Steps:**
1. Identify the administrative user promotion functionality.
2. Observe the request used to promote a user.
3. Inspect the HTTP method.
4. In the lab, test the same action using a different HTTP method.
5. Observe whether the authorization check is applied consistently.

**Explanation:**
- Applications may enforce access control for one HTTP method but not another.
- For example, a restriction may exist for POST but be missing for GET.
- Changing the HTTP method should never remove authorization requirements.

**Key takeaway:** Authorization must be enforced regardless of HTTP method.

### Lab 12: Multi-Step Process with No Access Control on One Step

**Technique:** Incomplete authorization checks.

**Steps:**
1. Observe the administrative user promotion workflow.
2. Identify the individual requests involved.
3. Check whether every step verifies administrator permissions.
4. In the lab, compare the behavior of the different workflow requests.
5. Identify whether a later action can be performed without the required authorization.

**Explanation:**
- Some applications protect the initial step but fail to protect subsequent steps.
- Each sensitive action must independently verify authorization.
- Protecting only the beginning of a workflow is insufficient.

**Key takeaway:** Every step of a multi-step administrative process needs authorization checks.

### Lab 13: Referer-Based Access Control

**Technique:** Weak Referer-based authorization.

**Steps:**
1. Identify the administrative promotion request.
2. Inspect the `Referer` header.
3. Observe whether the application uses this header as an authorization check.
4. In the lab, compare the request behavior when the header and authenticated session are changed.
5. Check whether the server improperly trusts the Referer value.

**Explanation:**
- The `Referer` header identifies the page from which a request originated.
- It is a client-controlled HTTP header.
- It should not be used as the main authorization mechanism.

**Key takeaway:** Authorization must be based on the authenticated user's server-side permissions, not the Referer header.

---

## 4. Vulnerability Classification

| Technique | Description |
|---|---|
| Forced browsing | Accessing hidden or restricted URLs directly |
| Privilege escalation | Gaining permissions beyond the assigned role |
| Horizontal privilege escalation | Accessing another user's resources |
| Vertical privilege escalation | Gaining higher-level privileges |
| IDOR | Accessing objects by manipulating their identifiers |
| Mass assignment | Modifying unintended object properties |
| Parameter tampering | Changing identifiers or authorization-related values |
| Method-based bypass | Exploiting inconsistent authorization across HTTP methods |
| Header-based bypass | Exploiting trust in HTTP headers |
| Sensitive data disclosure | Accessing information without proper authorization |

---

## 5. Testing Checklist

### Discovery
- [ ] Inspect `/robots.txt`.
- [ ] Review HTML source code.
- [ ] Inspect JavaScript files for hidden endpoints.
- [ ] Identify administrative URLs.
- [ ] Identify user-related parameters.
- [ ] Inspect cookies and JSON request bodies.

### Horizontal Access Control
- [ ] Compare access between two user accounts.
- [ ] Inspect `id` and `username` parameters.
- [ ] Check account information endpoints.
- [ ] Inspect file download functionality.
- [ ] Check whether users can access other users' resources.

### Vertical Access Control
- [ ] Compare normal-user and administrator requests.
- [ ] Inspect role-related properties.
- [ ] Check administrative endpoints.
- [ ] Check HTTP method differences.
- [ ] Check authorization across multi-step workflows.

### HTTP Request Testing
- [ ] Inspect custom headers.
- [ ] Check URL rewriting behavior.
- [ ] Inspect `Referer` handling.
- [ ] Compare GET, POST, and other supported methods.
- [ ] Verify authorization at the server.

---

## 6. Common Mistakes

**1. Assuming hidden URLs are secure**

An undisclosed admin URL can still be discovered.

**2. Trusting client-side role values**

Cookies and JSON properties can be modified by users.

**3. Confusing authentication with authorization**

- Authentication: Who are you?
- Authorization: What are you allowed to do?

**4. Assuming unpredictable IDs prevent IDOR**

Even random identifiers require server-side authorization checks.

**5. Checking only one HTTP method**

An endpoint may have different access control behavior across methods.

**6. Trusting the Referer header**

The Referer header is not proof of authorization.

**7. Protecting only the first step**

Every sensitive action in a workflow must verify permissions.

---

## 7. Final Key Takeaways

| Concept | Remember |
|---|---|
| Forced browsing | Discover and access restricted endpoints |
| Cookie manipulation | Client-controlled role information is untrusted |
| Mass assignment | Extra properties may change protected account fields |
| IDOR | Object identifiers may expose other users' resources |
| Horizontal escalation | Access another user's data |
| Vertical escalation | Obtain higher privileges |
| URL rewriting | Special headers may affect resource routing |
| HTTP method bypass | Authorization may differ between methods |
| Multi-step bypass | Every workflow step needs authorization |
| Referer bypass | Referer is not a reliable authorization mechanism |

**Main Lesson:** Broken Access Control occurs when an application fails to verify whether the authenticated user has permission to perform a requested action or access a requested resource.

**Recommended Tools:**
- Burp Suite Proxy
- Burp Suite Repeater
- Burp Suite Comparer
- Browser Developer Tools
- PortSwigger Web Security Academy
