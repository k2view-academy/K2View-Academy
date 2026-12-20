# JWT Custom Claims & IID-Based Access Control

## Overview

Fabric extends its JWT-based session tokens to support custom (non-standard) claims, enabling fine-grained authorization throughout the session lifecycle. Combined with a new `READ_WITH_CLAIM` permission, these claims can restrict a session to a single Logical Unit Instance (LUI/IID), so that any attempt to read a different instance is denied.

> For a high-level view of how authentication methods, role permissions and instance binding (URL, claim or `attach`) fit together, see [Data Product Access: Architecture View](/articles/26_fabric_security/07_data_product_access_architecture.md).



## Core Concepts

### Internal & Standard vs. Custom Claims

Fabric JWTs have a set of reserved internal claim keys that are always excluded from the custom claims mechanism:

<table>
  <thead>
    <tr>
      <th>Claim key</th>
      <th>Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>bgr</code></td>
      <td>Roles/groups</td>
    </tr>
    <tr>
      <td><code>apk</code></td>
      <td>API key</td>
    </tr>
    <tr>
      <td><code>authname</code></td>
      <td>Authenticator name</td>
    </tr>
    <tr>
      <td><code>authtype</code></td>
      <td>Authentication type</td>
    </tr>
    <tr>
      <td><code>authtime</code></td>
      <td>Authentication timestamp</td>
    </tr>
    <tr>
      <td><code>kid</code></td>
      <td>OAuth2 key ID</td>
    </tr>
  </tbody>
</table>

**Note**: `unm` (Username) is intentionally **not** in this list - server callers (API Key based) can supply it as an explicit custom claim via `/authenticate`'s `claims` parameter, to declare a user identity for a server-mode token. It remains reserved and dropped, however, when forwarding SAML attributes as claims (see [Reserved Attribute Names](#reserved-attribute-names)), to prevent an IDP attribute from spoofing the identity.

* Any JWT claim not in the list above is treated as a custom claim. 
* Claim keys can be excluded via the `JWT_EXCLUDED_CLAIMS` configuration setting.
* The claims can be set at the JWT by its issuer:
  * An OAuth authorization server which provides the client the JWT that is sent to Fabric.
  * During Signed JWT generation
  * Using Fabric's `/authenticate` endpoint, where initiator can add and declare such claims
  * From a SAML IDP, when the `ATTRIBUTES_AS_CLAIMS` flag is enabled, SAML response attributes are forwarded as JWT claims. See [Custom Claims from SAML Attributes](#custom-claims-from-saml-attributes) below.

### Custom Claims Usage 

As described below, custom claims are used for session's IID-based access restriction as part of Fabric's core capabilities. 

Beyond that, they can also be used in project implementation code by examining the values of the `sessionUser().claims()` map, available at `UserCode`.

**Example:**

The following web service code looks for a claim named `subStatus` and returns `true` if its value is `"VIP"`:

```
  public static boolean isVipUser() throws Exception {
        Map<String, Object> claims = userSessionImp();
        Object subStatus = claims.get("subStatus");
        return "VIP".equals(subStatus);
    }
```
Here is an JWT payload example that match it:
```
{
  "unm":"test",
  "apk": "test-claims",
  "subStatus" :"VIP"
}
```



## Custom Claims from SAML Attributes

**Requires**: Fabric 8.4.4 or later

When Fabric authenticates a user via SAML, the IDP may include attributes on the SAML response (department, employee ID, full group membership, etc.). With the `ATTRIBUTES_AS_CLAIMS` flag enabled in the `[saml]` section of `config.ini`, Fabric forwards every such attribute as a claim on the JWT it issues. From that point on the values are read through `sessionUser().claims()` identically to claims sourced from OAuth, signed JWTs, or the `/authenticate` endpoint.

### Enabling

```
[saml]
ATTRIBUTES_AS_CLAIMS=true
```

Default is `false`. The flag is off by default to avoid overwhelming the JWT with attributes the project does not consume.

### Reserved Attribute Names

In addition to the Fabric internal claims listed in [Internal & Standard vs. Custom Claims](#internal--standard-vs-custom-claims), SAML attributes whose names clash with `unm` (Username) or with **standard JWT registered claims** are also silently dropped:

`unm`, `sub`, `iss`, `iat`, `exp`, `jti`, `aud`, `nbf`

This prevents the IdP from overriding identity, role, or token bookkeeping fields. If a SAML attribute that the project needs arrives under one of these names, re-map it on the IdP side.

### Groups Behavior

When the flag is enabled, the `groups` attribute is forwarded **in full**, including groups that are not mapped to Fabric roles. The mapped subset continues to appear separately under the internal `bgr` claim.

### Example

A SAML response carrying `department=Finance` and `groups=[admins, viewers, auditors]` (where only `admins` is mapped to a Fabric role) produces a JWT payload such as:

```json
{
  "unm": "alice",
  "bgr": ["admins"],
  "department": "Finance",
  "groups": ["admins", "viewers", "auditors"]
}
```

`department` and the full `groups` list are then available to implementation code via `sessionUser().claims()`  see [Custom Claims Usage](#custom-claims-usage) above for the access pattern.

The `[saml]` configuration block is documented in [SAML Configuration](/articles/26_fabric_security_iam/13_user_IAM_configuration.md#saml-configuration).



## Custom Claims Declaration on Session Initiation 

The `POST /authenticate` endpoint accepts an optional `claims` JSON parameter. When provided at login, the caller-supplied claims are merged into the JWT that Fabric issues.

**Endpoint:** `POST /authenticate`

<table>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>username</code></td>
      <td>String</td>
      <td>Fabric username</td>
    </tr>
    <tr>
      <td><code>password</code></td>
      <td>String</td>
      <td>Fabric password</td>
    </tr>
    <tr>
      <td><code>apikey</code></td>
      <td>String</td>
      <td>API key (alternative to username/password)</td>
    </tr>
    <tr>
      <td><code>claims</code></td>
      <td>JSON object</td>
      <td>Custom claims to embed in the resulting JWT. Note: <code>unm</code> may be supplied here to declare a user identity for a server-mode token (API Key without an associated user) - see below.</td>
    </tr>
    <tr>
      <td><code>responseInBody</code></td>
      <td>Boolean</td>
      <td>When <code>true</code>, returns the JWT in the response body instead of a cookie. Required when authenticating with an API Key that has no associated user. See <a href="/articles/26_fabric_security/05_fabric_webservices_security.md#authenticate-cookie-vs-response-body">Cookie vs. Response Body</a>.</td>
    </tr>
  </tbody>
</table>
**Example request:**

```http
POST /authenticate
Content-Type: application/json

{
  "username": "alice",
  "password": "secret",
  "claims": {
    "my-custom-claim-name" : "custom-claim-value"
  }
}
```

**Behavior:**

- Fabric authenticates the requester normally.
- It merges the provided `claims` into the authenticated user context (filtering out any internal claim keys if supplied, except `unm` - see [Internal & Standard vs. Custom Claims](#internal--standard-vs-custom-claims)).
- The issued JWT (in the cookie, or in the response body when `responseInBody=true`) contains the extra claims.
- On subsequent requests, these injected claims are accessible for implementation user code, for example for access restrictions.
  In addition, when a claim with the special LU claim key prefix is sent, it is later being used by Fabric for IID-based access restrictions.



## IID-Based Access Restriction

### Concept

A new Fabric permission, `READ_WITH_CLAIM`, enables **claim-gated instance access**. When a role carries this permission on a Logical Unit, Fabric verifies that the user's JWT contains a matching claim before allowing access to any instance of that LU.

The claim format is: `k2_data_product_<lu_name>: "<instance_id>"`

For example, if the LU is named `Customer`, the expected claim is: `"k2_data_product_customer": "12345"`. This ties the JWT bearer to instance `12345` of the `Customer` LU. Any attempt to read a different instance fails.

### Setting up the permission

To grant READ_WITH_CLAIM permission method on a specific LU (.e.g. "customer") to a role (e.g. "customer_viewer"), use the GRANT permission command, for example: `GRANT READ_WITH_CLAIM ON customer TO customer_viewer;`

Then ensure that  JWT includes this claim: `"k2_data_product_customer": "<instance_id>"`




> Notes: 
>
> * You can define more than a single *data product claim*, each for a different LU.
>
> * In case IID-based access restriction shall be applied only on specific LUs, and not on others, then add `READ` permissions on those other LUs. In such case do not use the "*" to apply on all resources.
>   For example: 
>   * "customer" is the main/leading LU and it is restricted by IID, using the claim and `READ_WITH_CLAIM` permission method. 
>   * "orders" LU is also being used, but it is not known ahead on which order user might ask. Accordingly, `READ` permission method shall be applied and granted on "order" resource.
>   




## Configuration

In `config.ini` (section `[fabric]`), you can set 2 attributes:

* Comma-separated list of JWT claim keys to suppress, so that will not be exposed to the `SessionUser` Broadway actor

  ```
  JWT_EXCLUDED_CLAIMS=
  ```

* Prefix for the data-product claims (default: k2_data_product_)

  ```
  DATA_PRODUCT_CLAIM_PREFIX=k2_data_product_
  ```



## MCP & IID-Based Access Restriction

[K2View’s MCP](/articles/46_MCP/01_data-product-mcp-overview.md) server provides IID-based access restriction by default, by specifying the IID in the MCP endpoint URL together with the data product. In this case, the first request that initiates the MCP session registers the data product and IID for that session. All subsequent requests using the same session ID must use the same data product and IID.

The MCP server can also be called without specifying the IID in the endpoint URL. In such cases, if an LUI is required, the `attach` tool must be called first.

The JWT custom claims mechanism is aligned with that concept and provides an additional way to enforce this behavior.

### IID Association by Claims

When a request arrives at an MCP endpoint (`/mcp/<data_product>`) **without** an explicit IID in the URL or query string, Fabric extracts the IID from the user’s JWT claims and set it as the MCP session IID

For example, a client with a JWT containing  `"k2_data_product_customer": "12345"`claim can call `/mcp/customer` without explicitly specifying the IID in the endpoint, because Fabric will resolve it from the token.

### Claims Validation in MCP Requests

If an IID **is specified in the URL**, and the user’s role has the `READ_WITH_CLAIM` permission for the requested data product, Fabric validates that the IID in the JWT claim **matches the IID specified in the URL**.




[![Previous](/articles/images/Previous.png)](/articles/26_fabric_security/05_fabric_webservices_security.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](/articles/26_fabric_security/07_data_product_access_architecture.md)
