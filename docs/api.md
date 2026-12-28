# API

## Reference

A complete API reference in the Swagger UI is available at:

[https://mainfluxlabs.github.io/docs/swagger](https://mainfluxlabs.github.io/docs/swagger)

## Users

### Create Token

To log in to the Mainflux system, you need to create a `user_token`. The obtained token is used for access control in the system.

> Must-have: registered `email` and `password`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" http://localhost/tokens -d '{"email":"<user_email>",
"password":"<user_password>"}'
```

Response:

```bash
HTTP/1.1 201 Created
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:07:18 GMT
Content-Type: application/json
Content-Length: 281
Connection: keep-alive
Strict-Transport-Security: max-age=63072000; includeSubdomains
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: *
Access-Control-Allow-Headers: *

{"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE2MTU0MjQ4MzgsImlhdCI6MTYxNTM4ODgzOCwiaXNzIjoibWFpbmZsdXguYXV0aCIsInN1YiI6InRlc3RAZW1haWwuY29tIiwiaXNzdWVyX2lkIjoiZDc4MmI0MmItZTMxNy00Y2Q3LTlkZDAtNGUyZWEwZjM0OWM4IiwidHlwZSI6MH0.TAQxV6TImKw06RsK0J11rOHiWPvexEOA4BNZnhLhtxs"}
```

### Refresh Token

Exchanges a login token for a new login token in the same session. Each login token can be refreshed only once; presenting an already refreshed token revokes the whole session. A session cannot be refreshed beyond `MF_AUTH_MAX_SESSION_DURATION` from login.

> Must-have: `user_token`

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" http://localhost/tokens/refresh
```

Response:

```bash
HTTP/1.1 201 Created
Content-Type: application/json

{"token":"<new_user_token>"}
```

### Logout

Revokes the session of the given login token.

> Must-have: `user_token`

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" http://localhost/sessions/logout
```

Response:

```bash
HTTP/1.1 204 No Content
Content-Type: application/json
```

### Logout All Sessions

Revokes all sessions of the user that owns the given login token, including the sessions they impersonate. From an impersonated session, it revokes only that session.

> Must-have: `user_token`

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" http://localhost/sessions/logout-all
```

Response:

```bash
HTTP/1.1 204 No Content
Content-Type: application/json
```

### Create User

The predefined user within the Mainflux system is the `platform owner`.
The `platform owner` or a `platform admin` adds users to the system by creating their accounts with this endpoint or by sending them a [Platform Invite](#create-platform-invite).
Users can also [register themselves](#self-register-user) when self-registration is enabled.

> Must-have: `email`, `password` (password must meet the [password policy](authentication.md#password-policy)) and `user_token`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/users -d '{"email":"<user_email>", "password":"<user_password>"}'
```

Response:

```bash
HTTP/1.1 201 Created
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:06:45 GMT
Content-Type: application/json
Content-Length: 0
Connection: keep-alive
Location: /users/d782b42b-e317-4cd7-9dd0-4e2ea0f349c8
Strict-Transport-Security: max-age=63072000; includeSubdomains
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: *
Access-Control-Allow-Headers: *
```

### Self-Register User

Allows a new user to register themselves. The system sends an email verification link to complete registration.
Self-registration is enabled when `MF_USERS_SELF_REGISTER_ENABLED` is `true`, which is the default; otherwise the request fails with `403 Forbidden`.

> Must-have: `user` object (with `email` and `password`) and `redirect_path` (URL for verification)

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" http://localhost/register \
-d '{"user": { "email": "<user_email>", "password": "<user_password>"}, "redirect_path": "https://example.com/verify"}'
```

Response (on success, returns empty JSON `{}` but sends email verification link):

```bash
HTTP/1.1 201 Created
Content-Type: application/json
Date: Thu, 11 Apr 2024 12:00:00 GMT
Content-Length: 2

{}
```

### Verify Email

Completes user registration by verifying the e-mail using the token sent during self-registration.

> Must-have: `email_token` (from the verification email)

```bash
curl -s -S -i -X POST "http://localhost/register/verify?email_token=<email_token>"
```

Response:

```bash
HTTP/1.1 201 Created
Content-Type: application/json
Date: Thu, 11 Apr 2024 12:05:00 GMT
Content-Length: 0
Location: /users/d782b42b-e317-4cd7-9dd0-4e2ea0f349c8
```

### View User

View a user by ID. Non-admin users can view only their own user.

> Must-have: `user_id` and `user_token`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/users/<user_id>
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:09:47 GMT
Content-Type: application/json
Content-Length: 85
Connection: keep-alive
Strict-Transport-Security: max-age=63072000; includeSubdomains
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: *
Access-Control-Allow-Headers: *

{"id":"d782b42b-e317-4cd7-9dd0-4e2ea0f349c8","email":"test@email.com"}
```

### View Profile

Retrieve the profile of the currently logged-in user.

> Must-have: `user_token` (Bearer token)

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/users/profile
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Thu, 11 Apr 2024 12:10:00 GMT
Content-Length: 120

{
  "id": "d782b42b-e317-4cd7-9dd0-4e2ea0f349c8",
  "email": "test@email.com",
  "metadata": {
    "foo": "bar"
  },
  "role": "platform_admin"
}
```

### List Users

List all users. Requires admin privileges. The `role` field is `platform_owner` for the platform owner and `platform_admin` for a platform admin, and it is omitted for regular users.

> Must-have: `user_token`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/users
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:11:28 GMT
Content-Type: application/json
Content-Length: 213
Connection: keep-alive
Strict-Transport-Security: max-age=63072000; includeSubdomains
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: *
Access-Control-Allow-Headers: *

{"total":2,"offset":0,"limit":10,"users":[{"id":"4bf4a13a-e9c3-4207-aa11-fe569986c301","email":"admin@example.com","role":"platform_owner"},{"id":"d782b42b-e317-4cd7-9dd0-4e2ea0f349c8","email":"test@email.com"}]}
```

### Search Users

Search users with optional filters such as status, email, and metadata. Supports pagination and ordering. Requires admin privileges.

> Must-have: `user_token` (Bearer token)
> Optional JSON body fields: `offset`, `limit`, `order`, `dir`, `status`, `email`, `metadata`

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" \ http://localhost/users/search -d '{"offset": 0,
"limit": 10, "order": "id", "dir": "desc", "status": "enabled", "email": "example@email.com", "metadata": {"foo":"bar"}}'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Thu, 11 Apr 2024 12:10:00 GMT
Content-Type: application/json
Content-Length: 120

{
  "total": 1,
  "offset": 0,
  "limit": 10,
  "order": "id",
  "dir": "desc",
  "email": "example@email.com",
  "status": "enabled",
  "users": [
    {
      "id": "d782b42b-e317-4cd7-9dd0-4e2ea0f349c8",
      "email": "example@email.com",
      "metadata": {"foo":"bar"}
    }
  ]
}
```

### Update User

Update the metadata of the logged-in user.

> Must-have: `user_token`

```bash
curl -s -S -i -X PUT -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/users -d
'{"metadata":{"foo":"bar"}}'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:15:31 GMT
Content-Type: application/json
Content-Length: 0
Connection: keep-alive
Strict-Transport-Security: max-age=63072000; includeSubdomains
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: *
Access-Control-Allow-Headers: *
```

#### Request Password Reset

Request a password reset link to be sent to the user's email. The link will contain a token used for resetting the password.

> Must-have: `email` and `redirect_path`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" \ http://localhost/password/reset-request -d '{"email": "user@example.com",
"redirect_path": "/reset-password"}'
```

Response:

```bash
HTTP/1.1 201 Created
Server: nginx/1.16.0
Date: Thu, 11 Apr 2024 12:30:00 GMT
Content-Type: application/json
Content-Length: 40

{
  "msg": "Email with reset link is sent"
}
```

#### Reset Password

Use the token received by email to set a new password. Both `password` and `confirm_password` must match.

> Must-have: `token`, `password`, `confirm_password`

```bash
curl -s -S -i -X PUT -H "Content-Type: application/json" \ http://localhost/password/reset -d '{"token": "<reset_token>",
"password": "<new_password>", "confirm_password": "<new_password>"}'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Thu, 11 Apr 2024 12:31:00 GMT
Content-Type: application/json
Content-Length: 0
```

### Change Password

Change the password of the logged-in user.

> Must-have: `user_token`, `old_password` and `password` (new_password)

```bash
curl -s -S -i -X PATCH -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/password -d '{"old_password":"<old_password>", "password":"<new_password>"}'
```

Response:

```bash
HTTP/1.1 201 Created
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:17:36 GMT
Content-Type: application/json
Content-Length: 11
Connection: keep-alive
Strict-Transport-Security: max-age=63072000; includeSubdomains
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: *
Access-Control-Allow-Headers: *
```

### OAuth Login

The Mainflux system supports login via OAuth providers: Google, GitHub and a generic OpenID Connect (OIDC) provider such as Keycloak, Azure AD or Okta. The OIDC provider reads its endpoints from the issuer's `.well-known/openid-configuration`. This flow involves two endpoints: initiating the OAuth login and handling the provider callback.

#### Initiate OAuth Login

Redirect the user to the OAuth provider's login page. You can optionally provide an `inviteID` and a `redirect_path` where the user should be redirected after login.

> Must-have: `provider` (`google`, `github` or `oidc`)
> Optional query params: `invite_id`, `redirect_path`

```bash
curl -s -S -i -X GET "http://localhost/users/oauth/google?invite_id=<invite_id>&redirect_path=/dashboard"
```

Response:

```bash
{
  "url": "https://accounts.google.com/o/oauth2/auth?client_id=...&state=...&code_challenge=..."
}
```

#### OAuth Callback

After the user authenticates with the OAuth provider, the provider redirects to this endpoint with a code and state. This endpoint completes the login process and redirects to `MF_HOST` + `MF_REDIRECT_LOGIN_URL` with the login token in the URL fragment.

> Must-have: `provider` (`google`, `github` or `oidc`), `code`, `state` (from OAuth provider)
> Cookies: `state` and `verifier` must be set

```bash
curl -s -S -i -X GET "http://localhost/users/oauth/google/callback?code=<auth_code>&state=<state_from_login>"
```

Response:

```bash
HTTP/1.1 302 Found
Location: https://localhost/auth/login#token=<user_token>
```

#### Enable User

Activate a user account. Requires admin privileges.

> Must-have: `user_token` (Bearer token), `id` (user ID)

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" \ http://localhost/users/<user_id>/enable
```

Response:

```bash
HTTP/1.1 204 No Content
```

The request fails with `409 Conflict` when the user is already enabled.

#### Disable User

Deactivate a user account and revoke all its sessions and API keys. Requires admin privileges. The API keys are deleted and are not restored when the user is enabled again. A user with a platform role cannot be disabled; unassign the role first.

> Must-have: `user_token` (Bearer token), `id` (user ID)

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" \ http://localhost/users/<user_id>/disable
```

Response:

```bash
HTTP/1.1 204 No Content
```

The request fails with `409 Conflict` when the user is already disabled.

#### Assign Admin Role

Assign the platform admin role to an enabled user without a platform role. Requires platform owner privileges.

> Must-have: `user_token` (Bearer token), `id` (user ID)

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" http://localhost/users/<user_id>/admin
```

Response:

```bash
HTTP/1.1 204 No Content
```

#### Unassign Admin Role

Unassign the platform admin role from a user and revoke all sessions of the user. Requires platform owner privileges.

> Must-have: `user_token` (Bearer token), `id` (user ID)

```bash
curl -s -S -i -X DELETE -H "Authorization: Bearer <user_token>" http://localhost/users/<user_id>/admin
```

Response:

```bash
HTTP/1.1 204 No Content
```

#### Impersonate User

Sign in as another user without their password, for support and troubleshooting. Requires admin privileges, and only the platform owner can impersonate a platform admin. The platform owner, disabled users and the caller cannot be impersonated, and an impersonated session cannot start another impersonation or issue API keys.

The response holds a login key for the impersonated user. The key carries the impersonating admin as impersonator and keeps it across refresh. Every audit event raised with it records both users, and starting the impersonation records a `user.impersonate` event. Logging out, or logging out of all sessions, ends only the impersonated session. When the impersonating admin logs out of all sessions, changes their password or loses the platform admin role, their impersonated sessions end too.

> Must-have: `user_token` (Bearer token), `id` (user ID)

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" http://localhost/users/<user_id>/impersonate
```

Response:

```bash
HTTP/1.1 201 Created
Content-Type: application/json

{"token":"<impersonated_user_token>"}
```

## Orgs

### Create Org

To create an org, you need the org name, description, metadata and a `user_token`.

> Must-have: `user_token`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/orgs -d '{"name": "<org_name>", "description": "<org_description>", "metadata": {}}'
```

Response:

```bash
HTTP/1.1 201 Created
Content-Type: application/json
Location: /orgs/25da5d7a-d3f5-435e-bcad-0cf22343121a
Date: Fri, 14 Jul 2023 14:03:14 GMT
Content-Length: 0
```

### View Org

To view an org, you need the org ID and a `user_token`.

> Must-have: `user_token` and `org_id`

```bash
curl -s -S -i -X GET -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/orgs/<org_id>
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Fri, 14 Jul 2023 14:22:48 GMT
Content-Length: 250

{"id":"25da5d7a-d3f5-435e-bcad-0cf22343121a","name":"org_name","owner_id":"a08bd22c-916d-4ed1-8ca4-8d32ede58822","description":"org_description","created_at":"2023-07-14T14:03:14.897Z","updated_at":"2023-07-14T14:03:14.897Z"}
```

### Update Org

To update an org, you need the org ID, name, description, metadata and a `user_token`.

> Must-have: `user_token` and `org_id`

```bash
 curl -s -S -i -X PUT -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>"  http://localhost/orgs/<org_id> -d '{"name": "<org_name>", "description": "<org_desc>", "metadata":{}}'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Fri, 14 Jul 2023 14:41:23 GMT
Content-Length: 0
```

### Delete Org

To delete an org, you need the org ID and a `user_token`.

> Must-have: `user_token` and `org_id`

```bash
curl -s -S -i -X DELETE -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/orgs/<org_id>
```

Response:

```bash
HTTP/1.1 204 No Content
Content-Type: application/json
Date: Fri, 14 Jul 2023 14:47:24 GMT
```

### Delete Orgs

Delete multiple organizations by providing a list of org IDs.

> Must-have: `user_token` and at least one `org_id`

```bash
curl -s -S -i -X PATCH -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/orgs -d '{"org_ids":["<org_id_1>","<org_id_2>"]}'
```

Response:

```bash
HTTP/1.1 204 No Content
Content-Type: application/json
Date: Fri, 14 Jul 2023 14:47:24 GMT
```

### List Orgs

To list orgs, you need a `user_token`.
Only admin users can list all orgs; other users can list only the orgs they are members of.

> Must-have: `user_token`

```bash
curl -s -S -i -X GET -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/orgs
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Fri, 14 Jul 2023 20:43:58 GMT
Content-Length: 456

{"limit":10,"offset":0,"total":2,"orgs":[{"id":"9883c534-eeb5-4e30-aec9-bd6cf1639f95","name":"org_name_1","owner_id":"a08bd22c-916d-4ed1-8ca4-8d32ede58822", "metadata":{"meta":"test1"},"created_at":"2023-07-13T09:35:40.116Z","updated_at":"2023-07-13T10:58:32.523Z"},{"id":"49114ab9-acbb-4d0b-be01-0dc2f396136c","name":"org_name_2","owner_id":"a08bd22c-916d-4ed1-8ca4-8d32ede58822","metadata":{"meta":"test2"},"created_at":"2023-07-13T09:29:41.718Z","updated_at":"2023-07-13T11:08:22.586Z"}]}
```

### Search Orgs

Search organizations with filtering and pagination options.

Supports `name`, `limit`, `offset`, `order`, and `dir` in the request body.

> Must-have: `user_token`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/orgs/search -d '{"name":"<org_name>","limit":10,"offset":0,"order":"name","dir":"asc"}'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Fri, 14 Jul 2023 20:43:58 GMT
Content-Length: 456

{"total":1,"offset":0,"limit":10,"order":"name","dir":"asc","name":"<org_name>","orgs":[{"id":"9883c534-eeb5-4e30-aec9-bd6cf1639f95","owner_id":"a08bd22c-916d-4ed1-8ca4-8d32ede58822","name":"org_name","description":"org_description","metadata":{"key":"value"},"created_at":"2023-07-13T09:35:40.116Z","updated_at":"2023-07-13T10:58:32.523Z"}]}
```

## Org Memberships

### Create Memberships

To create org memberships, you need the org ID, member email addresses, their roles and a `user_token`.

> Must-have: `user_token`, `org_id`, `email` and `role`

The `org_memberships` field is a list of membership objects,
each representing a user you want to add to the organization.

Each object must include:

- **email**: The email address of the user to be added to the organization.
  Must refer to an existing registered user.

- **role**: The role you want to assign to the user within the organization.
  Only roles listed in the [Roles Section](authorization.md#roles) are allowed.

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/orgs/<org_id>/memberships -d '{"org_memberships":[{"email": "<user_email>","role": "user_role"}]}'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Mon, 17 Jul 2023 08:24:44 GMT
Content-Length: 0
```

### Remove Memberships

To remove org memberships, you need the org ID, member IDs and a `user_token`.

> Must-have: `user_token`, `org_id` and `member_id`

```bash
curl -s -S -i -X PATCH -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/orgs/<org_id>/memberships -d '{"member_ids":["<member_id>"]}'
```

Response:

```bash
HTTP/1.1 204 No Content
Content-Type: application/json
Date: Mon, 17 Jul 2023 08:44:58 GMT
```

### Update Memberships

To update org memberships, you need the org ID, member email addresses, their new roles and a `user_token`.

> Must-have: `user_token`, `org_id`, `email` and `role`

The `org_memberships` field is a list of membership objects representing users whose roles you want to update.

Each object must include:

- **email**: The email address of an existing member whose role is being changed.
- **role**: The new role to assign. Only roles listed in the [Roles Section](authorization.md#roles) are allowed.

```bash
curl -s -S -i -X PUT -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/orgs/<org_id>/memberships -d '{"org_memberships":[{"email": "<user_email>", "role":"new_role"}]}'
```

### View Membership

To view an org membership, you need the org ID, member ID and a `user_token`.

> Must-have: `user_token`, `member_id`, `org_id`

```bash
curl -s -S -i -X GET -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/orgs/<org_id>/members/<member_id>
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Mon, 24 Mar 2025 09:10:20 GMT
Content-Length: 87

{"member_id":"a08bd22c-916d-4ed1-8ca4-8d32ede58822","email":"user@example.com","role":"owner"}
```

### List Memberships

To list org memberships, you need the org ID and a `user_token`. Results can be filtered by `role` (e.g. `owner`, `admin`, `editor`, `viewer`), in addition to the usual `limit`/`offset` pagination.

> Must-have: `user_token` and `org_id`

```bash
curl -s -S -i -X GET -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/orgs/<org_id>/memberships

# Filter by role
curl -s -S -i -X GET -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" "http://localhost/orgs/<org_id>/memberships?role=admin"
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Mon, 17 Jul 2023 09:13:22 GMT
Content-Length: 235

{"limit":10,"offset":0,"total":2,"org_memberships":[{"member_id":"a08bd22c-916d-4ed1-8ca4-8d32ede58822","email":"user@example.com","role":"owner"},{"member_id":"34cf0a14-dc23-42ed-87bd-fa7ecc205bc2","email":"user_2@example.com","role":"admin"}
```

## Backup and Restore

Users are backed up by the Users service and Orgs, Org Memberships and platform roles by the Auth service. Restore Orgs before Users, because restoring Users can revoke the platform owner role of the current login key.

### Backup Users

Export the platform owner, all users and their OAuth identities. Requires platform owner privileges. The response contains password hashes.

> Must-have: `user_token`

```bash
curl -s -S -X GET -H "Authorization: Bearer <user_token>" http://localhost/svcusers/backup -o users-backup.json
```

Content of `users-backup.json`:

```json
{"platform_owner":{"id":"4bf4a13a-e9c3-4207-aa11-fe569986c301","email":"admin@example.com","password":"<password_hash>","status":"enabled"},"users":[{"id":"d782b42b-e317-4cd7-9dd0-4e2ea0f349c8","email":"test@email.com","password":"<password_hash>","status":"enabled"}],"identities":[]}
```

### Restore Users

Restore users and OAuth identities from a backup. Requires platform owner privileges.

The backed up `platform_owner` keeps its role only when its e-mail matches the configured platform owner. The platform owner then takes the ID from the backup, so restored memberships still refer to it. Otherwise the backed up `platform_owner` is restored as a regular user.

When the platform owner takes another ID, the current login keys lose the platform owner role. Restore Users last, or log in again afterwards.

> Must-have: `user_token` and the backup JSON

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/svcusers/restore --data-binary @users-backup.json
```

Response:

```bash
HTTP/1.1 201 Created
```

### Backup Orgs

Export all Orgs, Org Memberships and platform roles. Requires admin privileges.

> Must-have: `user_token`

```bash
curl -s -S -X GET -H "Authorization: Bearer <user_token>" http://localhost/svcauth/backup -o auth-backup.json
```

Content of `auth-backup.json`:

```json
{"orgs":[{"id":"c75a2c56-2d33-4b8a-8bba-3d6e3e44e2e1","name":"org","owner_id":"4bf4a13a-e9c3-4207-aa11-fe569986c301","created_at":"2024-01-01T00:00:00Z","updated_at":"2024-01-01T00:00:00Z"}],"org_memberships":[{"member_id":"4bf4a13a-e9c3-4207-aa11-fe569986c301","org_id":"c75a2c56-2d33-4b8a-8bba-3d6e3e44e2e1","role":"owner","created_at":"2024-01-01T00:00:00Z","updated_at":"2024-01-01T00:00:00Z"}],"user_roles":[{"user_id":"4bf4a13a-e9c3-4207-aa11-fe569986c301","role":"platform_owner"},{"user_id":"d782b42b-e317-4cd7-9dd0-4e2ea0f349c8","role":"platform_admin"}]}
```

### Restore Orgs

Restore Orgs, Org Memberships and platform roles from a backup. Requires platform owner privileges.

The `platform_owner` role is never restored, since it belongs only to the configured platform owner. A user who already has a platform role keeps it. Each `user_roles` entry needs a `user_id` and a `role` of `platform_owner` or `platform_admin`; otherwise the request fails with `400 Bad Request` before anything is restored.

> Must-have: `user_token` and the backup JSON

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/svcauth/restore --data-binary @auth-backup.json
```

Response:

```bash
HTTP/1.1 201 Created
```

## Metrics

The Auth service forwards metrics queries to Prometheus, which collects the request counts, request latencies and Go runtime metrics of every service. Prometheus accepts only requests carrying the basic-auth credential held by the Auth service, so other services on the deployment network cannot read it. Queries use [PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/), and the Prometheus response is returned unchanged, including its errors, such as `400 Bad Request` for a malformed query. The request fails with `503 Service Unavailable` if Prometheus cannot be reached, or if the query timed out or was aborted. The Auth service waits at most 30 seconds for Prometheus by default, set by `MF_AUTH_PROMETHEUS_TIMEOUT`, so a query whose `timeout` parameter is longer fails with `503 Service Unavailable` and `metrics store unavailable` once that limit is reached.

### Query Metrics

Evaluate a query at a single point in time. Requires platform admin or owner privileges. Optional `time` is an RFC 3339 or Unix timestamp and defaults to now.

> Must-have: `user_token` and `query`

```bash
curl -s -S -i -G -H "Authorization: Bearer <user_token>" http://localhost/metrics/query --data-urlencode 'query=up{job="auth"}'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"success","data":{"resultType":"vector","result":[{"metric":{"__name__":"up","instance":"auth:9301","job":"auth"},"value":[1798450296.941,"1"]}]}}
```

### Query Metrics Range

Evaluate a query over a range of time. Requires platform admin or owner privileges. `start` and `end` are RFC 3339 or Unix timestamps, and `step` is a duration such as `60s` or a number of seconds.

> Must-have: `user_token`, `query`, `start`, `end` and `step`

```bash
curl -s -S -i -G -H "Authorization: Bearer <user_token>" http://localhost/metrics/query_range --data-urlencode 'query=up{job="auth"}' --data-urlencode 'start=1798450176' --data-urlencode 'end=1798450296' --data-urlencode 'step=60'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"success","data":{"resultType":"matrix","result":[{"metric":{"__name__":"up","instance":"auth:9301","job":"auth"},"values":[[1798450176,"1"],[1798450236,"1"],[1798450296,"1"]]}]}}
```

## Groups

### Create Group

To create a group, you need the group name, description, metadata, `org_id` and a `user_token`.

> Must-have: `org_id`, `user_token`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/svcthings/orgs/<org_id>/groups -d '[{"name": "<group_name>", "description": "<group_description>", "metadata": {}}]'
```

Response:

```bash
HTTP/1.1 201 Created
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 16:58:09 GMT
Content-Type: application/json
Content-Length: 0
Connection: keep-alive
Location: /groups/01F0EH61SA7C7NDKWYCXVG7PWD
Access-Control-Expose-Headers: Location
```

### View Group

View a group by ID.

> Must-have: `user_token` and `group_id`

```bash
curl -s -S -i -X GET -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/groups/<group_id>
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 17:06:48 GMT
Content-Type: application/json
Content-Length: 264
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"id":"5316d843-abf8-4db4-93fd-bdc8917d42ec","org_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"group_name","description":"desc","created_at":"2021-03-10T16:58:09.579Z","updated_at":"2021-03-10T16:58:09.579Z"}
```

### List Groups

Get all groups. List requests accept `limit` and `offset` query parameters.

> Must-have: `user_token`

```bash
curl -s -S -i -X GET -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/groups
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 17:09:28 GMT
Content-Type: application/json
Content-Length: 573
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":2,"limit":10,"offset":0,"groups":[{"id":"5316d843-abf8-4db4-93fd-bdc8917d42ec","org_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"group_name","description":"desc","created_at":"2021-03-10T16:58:09.579Z","updated_at":"2021-03-10T16:58:09.579Z"},{"id":"2513d843-abf8-4db4-93fd-bdc8917d42mm","org_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"group_name_1","description":"desc","created_at":"2021-03-10T17:07:52.13Z","updated_at":"2021-03-10T17:07:52.13Z"}]}
```

### List Groups by Org

List the groups of an organization.

> Must-have: `user_token`, `org_id`

```bash
curl -s -S -i -X GET -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/svcthings/orgs/<org_id>/groups
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Mon, 24 Mar 2025 15:10:28 GMT
Content-Type: application/json
Content-Length: 573
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":2,"limit":10,"offset":0,"groups":[{"id":"5316d843-abf8-4db4-93fd-bdc8917d42ec","org_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"group_name","description":"desc","created_at":"2021-03-10T16:58:09.579Z","updated_at":"2021-03-10T16:58:09.579Z"},{"id":"2513d843-abf8-4db4-93fd-bdc8917d42mm","org_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"group_name_1","description":"desc","created_at":"2021-03-10T17:07:52.13Z","updated_at":"2021-03-10T17:07:52.13Z"}]}
```

### Search Groups

Search groups with filtering and pagination options.

Supports `name`, `limit`, `offset`, `order`, and `dir` in the request body.

> Must-have: `user_token`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/groups/search -d '{"name":"<group_name>","limit":10,"offset":0,"order":"name","dir":"asc"}'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Wed, 10 Mar 2021 17:09:28 GMT
Content-Length: 573

{"total":1,"offset":0,"limit":10,"order":"name","dir":"asc","name":"<group_name>","groups":[{"id":"5316d843-abf8-4db4-93fd-bdc8917d42ec","org_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"group_name","description":"desc","metadata":{"key":"value"},"created_at":"2021-03-10T16:58:09.579Z","updated_at":"2021-03-10T16:58:09.579Z"}]}
```

### Search Groups by Org

Search groups filtered by a specific organization.

> Must-have: `user_token`, `org_id`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/svcthings/orgs/<org_id>/groups/search -d '{"name":"<group_name>","limit":10,"offset":0,"order":"name","dir":"asc"}'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Mon, 24 Mar 2025 15:10:28 GMT
Content-Length: 573

{"total":1,"offset":0,"limit":10,"order":"name","dir":"asc","name":"<group_name>","groups":[{"id":"5316d843-abf8-4db4-93fd-bdc8917d42ec","org_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"group_name","description":"desc","metadata":{"key":"value"},"created_at":"2021-03-10T16:58:09.579Z","updated_at":"2021-03-10T16:58:09.579Z"}]}
```

### Update Group

Update a group.

> Must-have: `user_token`, `group_id`

```bash
curl -s -S -i -X PUT -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/groups/<group_id> -d '{"name": "<group_name>"}'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 17:11:51 GMT
Content-Type: application/json
Content-Length: 0
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

### Delete Group

Delete a group.

> Must-have: `user_token`, `group_id`

```bash
curl -s -S -i -X DELETE -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/groups/<group_id>
```

Response:

```bash
HTTP/1.1 204 No Content
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 17:14:13 GMT
Content-Type: application/json
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

### Delete Groups

Delete multiple groups by providing a list of group IDs.

> Must-have: `user_token` and at least one `group_id`

```bash
curl -s -S -i -X PATCH -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/groups -d '{"group_ids":["<group_id_1>","<group_id_2>"]}'
```

Response:

```bash
HTTP/1.1 204 No Content
Content-Type: application/json
Date: Wed, 10 Mar 2021 17:14:13 GMT
```

### View Group by Thing

View the group of a thing.

> Must-have: `user_token`, `thing_id`

```bash
curl -s -S -i -X GET -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/things/<thing_id>/groups
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 17:06:48 GMT
Content-Type: application/json
Content-Length: 264
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"id":"5316d843-abf8-4db4-93fd-bdc8917d42ec","org_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"group_name","description":"desc","created_at":"2021-03-10T16:58:09.579Z","updated_at":"2021-03-10T16:58:09.579Z"}
```

### View Group by Profile

View the group of a profile.

> Must-have: `user_token`, `profile_id`

```bash
curl -s -S -i -X GET -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/profiles/<profile_id>/groups
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 17:06:48 GMT
Content-Type: application/json
Content-Length: 264
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"id":"5316d843-abf8-4db4-93fd-bdc8917d42ec","org_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"group_name","description":"desc","created_at":"2021-03-10T16:58:09.579Z","updated_at":"2021-03-10T16:58:09.579Z"}
```

## Group Memberships

### Create Memberships

To create group memberships, you need the group ID, member IDs, their roles and a `user_token`.

> Must-have: `user_token`, `group_id`, `member_id` and `role`

The `group_memberships` field is a list of membership objects,
each representing a user you want to **add** to the group.

Each object must include:

- **member_id**: The UUID of the user to be added to the group.
  Must refer to an existing registered user.

- **role**: The role to assign to the user within the group.
  Only roles listed in the [Roles Section](authorization.md#roles) are allowed.

```bash
curl -isSX POST http://localhost/groups/<group_id>/memberships -d '{"group_memberships":[{"member_id":"123e4567-e89b-12d3-a456-426614174000","role":"viewer"}]}' -H "Authorization: Bearer <user_token>" -H 'Content-Type: application/json'
```

Response:

```bash
HTTP/1.1 201 Created
Content-Type: application/json
Date: Wed, 03 Nov 2021 13:00:14 GMT
Content-Length: 3

{}
```

### Remove Memberships

To remove group memberships, you need the group ID, member IDs and a `user_token`.

> Must-have: `user_token`, `group_id`, `member_ids`

```bash
curl -isSX PATCH http://localhost/groups/<group_id>/memberships -d '{"member_ids":["987fbc97-4bed-5078-9f07-9141ba07c9f3","c9bf9e57-1685-4c89-bafb-ff5af830be8a"]}' -H "Authorization: Bearer <user_token>" -H 'Content-Type: application/json'
```

Response:

```bash
HTTP/1.1 204 No Content
Content-Type: application/json
Date: Wed, 03 Nov 2021 13:00:05 GMT
```

### Update Memberships

To update group memberships, you need the group ID, member IDs, new roles and a `user_token`.

> Must-have: `user_token`, `group_id`, `member_id`, `role`

The `group_memberships` field is a list of membership objects representing users whose roles you want to update.

Each object must include:

- **member_id**: The UUID of an existing group member whose role you want to change.

- **role**: The new role to assign. Only roles listed in the [Roles Section](authorization.md#roles) are allowed.

```bash
curl -s -S -i -X PUT -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/groups/<group_id>/memberships -d '{"group_memberships":[{"member_id":"123e4567-e89b-12d3-a456-426614174000","role":"editor"}]}'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 17:11:51 GMT
Content-Type: application/json
Content-Length: 0
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

### List Memberships

To list group memberships, you need the group ID and a `user_token`. Results can be filtered by `role` (e.g. `owner`, `admin`, `editor`, `viewer`), in addition to the usual `limit`/`offset` pagination.

> Must-have: `user_token`, `group_id`

```bash
curl -s -S -i -X GET -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/groups/<group_id>/memberships

# Filter by role
curl -s -S -i -X GET -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" "http://localhost/groups/<group_id>/memberships?role=editor"
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 17:09:28 GMT
Content-Type: application/json
Content-Length: 225
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":2,"limit":10,"offset":0,"group_memberships":[{"member_id":"5316d843-abf8-4db4-93fd-bdc8917d42ec","email":"user@gmail.com","role":"viewer"},{"member_id":"2513d843-abf8-4db4-93fd-bdc8917d42mm","email":"user2@gmail.com","role":"editor"}]}
```

## Profiles

### Create Profile with external ID

A profile is a set of configuration parameters that can be applied to a Thing within the same group.
To create a profile with external ID, the user needs to provide a UUID v4 format unique ID, `group_id`, metadata, config and a `user_token`.
The detailed configuration of the Profile Config can be found at [Profile Config](messaging.md#configure-profile-config).

> Must-have: `user_token`,`group_id`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/groups/<group_id>/profiles -d '[{"id": "<xxxxxxxx-xxxx-xxxx-xxxxxxxxxxxxxxxx>","name": "<profile_name>","metadata":{"key":"val"},"config":{"content_type":"application/json"}}]'
```

Response:

```bash
HTTP/1.1 201 Created
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:26:51 GMT
Content-Type: application/json
Content-Length: 204
Connection: keep-alive
Location: /profiles/db4b7428-e278-4fe3-b85a-d65554d6abe9
Access-Control-Expose-Headers: Location

{"profiles":[{"id":"<xxxxxxxx-xxxx-xxxx-xxxxxxxxxxxxxxxx>","name":"profile_name","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","metadata":{"key":"val"},"config":{"content_type":"application/json"}}]}

```

### Create Profiles

Multiple profiles can be created in a single request by providing a list of profiles together with a `user_token` and `<group_id>`.

> Must-have: `user_token`, `group_id` and profiles

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/groups/<group_id>/profiles -d '[{"name": "<profile_name_1>"}, {"name": "<profile_name_2>","metadata":{"key":"val"},"config":{"content_type":"application/json"}}]'
```

Response:

```bash
HTTP/1.1 201 Created
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:28:10 GMT
Content-Type: application/json
Content-Length: 352
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"profiles":[{"id":"b8073d41-01dc-46ad-bb26-cfecc596c6c1","name":"profile_name_1","group_id":"123e4567-e89b-12d3-a456-426614174000"},{"id":"2200527a-f590-4fe5-b9d6-892fc6f825c3","name":"profile_name_2","group_id":"123e4567-e89b-12d3-a456-426614174000","metadata":{"key":"val"},"config":{"content_type":"application/json"}}]}
```

### Create Profiles with external ID

Multiple profiles with external IDs can be created in a single request.

> Must-have: `user_token`, `group_id` and at least 2 profiles

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/groups/<group_id>/profiles -d '[{"id": "<xxxxxxxx-xxxx-xxxx-xxxxxxxxxxxxxxx1>","name": "<profile_name_1>","metadata":{"key":"val"},"config":{"content_type":"application/json"}}, {"id": "<xxxxxxxx-xxxx-xxxx-xxxxxxxxxxxxxxx2>","name": "<profile_name_2>","metadata":{"key":"val"},"config":{"content_type":"application/json"}}]'
```

Response:

```bash
HTTP/1.1 201 Created
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:28:10 GMT
Content-Type: application/json
Content-Length: 398
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"profiles":[{"id":"<xxxxxxxx-xxxx-xxxx-xxxxxxxxxxxxxxx1>","name":"profile_name_1","group_id":"123e4567-e89b-12d3-a456-426614174000","metadata":{"key":"val"},"config":{"content_type":"application/json"}},{"id":"<xxxxxxxx-xxxx-xxxx-xxxxxxxxxxxxxxx2>","name":"profile_name_2","group_id":"123e4567-e89b-12d3-a456-426614174000","metadata":{"key":"val"},"config":{"content_type":"application/json"}}]}
```

### View Profile

View a profile by ID.

> Must-have: `user_token` and `profile_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/profiles/<profile_id>
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:29:49 GMT
Content-Type: application/json
Content-Length: 188
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"id":"db4b7428-e278-4fe3-b85a-d65554d6abe9","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"profile_name","metadata":{"key":"val"},"config":{"content_type":"application/json"}}
```

### View Profile by Thing

View the profile of a thing.

> Must-have: `user_token` and `thing_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/things/<thing_id>/profiles
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Mon, 24 Mar 2025 11:20:10 GMT
Content-Type: application/json
Content-Length: 188
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"id":"db4b7428-e278-4fe3-b85a-d65554d6abe9","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"profile_name","metadata":{"key":"val"},"config":{"content_type":"application/json"}}
```

### List Profiles

Get all profiles that the user can access. List endpoints accept `limit`, `offset`, `order`, `dir`, `name`, `metadata`, and `content_type` (filter by the profile's configured content type, e.g. `application/json`) query parameters.

> Must-have: `user_token`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/profiles

# Filter by content type
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" "http://localhost/profiles?content_type=application/json"
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:30:34 GMT
Content-Type: application/json
Content-Length: 493
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":3,"offset":0,"limit":10,"profiles":[{"id":"db4b7428-e278-4fe3-b85a-d65554d6abe9","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"profile_name","metadata":{"key":"val"},"config":{"content_type":"application/json"}},{"id":"b8073d41-01dc-46ad-bb26-cfecc596c6c1","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"profile_name_1","metadata":{"key":"val"},"config":{"content_type":"application/json"}},{"id":"2200527a-f590-4fe5-b9d6-892fc6f825c3","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"profile_name_2","metadata":{"key":"val"},"config":{"content_type":"application/json"}}]}
```

### List Profiles by Group

List the profiles of a group.

> Must-have: `user_token`, `<group_id>`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/groups/<group_id>/profiles
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:30:34 GMT
Content-Type: application/json
Content-Length: 427
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":2,"offset":0,"limit":10,"profiles":[{"id":"b8073d41-01dc-46ad-bb26-cfecc596c6c1","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"profile_name_1","metadata":{"key":"val"},"config":{"content_type":"application/json"}},{"id":"2200527a-f590-4fe5-b9d6-892fc6f825c3","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"profile_name_2","metadata":{"key":"val"},"config":{"content_type":"application/json"}}]}
```

### List Profiles by Org

List the profiles of an organization.

> Must-have: `user_token`, `<org_id>`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/svcthings/orgs/<org_id>/profiles
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Mon, 24 Mar 2025 10:30:34 GMT
Content-Type: application/json
Content-Length: 493
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":3,"offset":0,"limit":10,"profiles":[{"id":"db4b7428-e278-4fe3-b85a-d65554d6abe9","group_id":"b9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"profile_name","metadata":{"key":"val"},"config":{"content_type":"application/json"}},{"id":"b8073d41-01dc-46ad-bb26-cfecc596c6c1","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"profile_name_1","metadata":{"key":"val"},"config":{"content_type":"application/json"}},{"id":"2200527a-f590-4fe5-b9d6-892fc6f825c3","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"profile_name_2","metadata":{"key":"val"},"config":{"content_type":"application/json"}}]}
```

### Update Profile

Update a profile.

> Must-have: `user_token` and `profile_id`

```bash
curl -s -S -i -X PUT -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/profiles/<profile_id> -d '{"name": "<profile_name>"}'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:32:08 GMT
Content-Type: application/json
Content-Length: 0
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

### Delete Profile

Delete a profile that is not assigned to any thing.

> Must-have: `user_token` and `profile_id`

```bash
curl -s -S -i -X DELETE -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/profiles/<profile_id>
```

Response:

```bash
HTTP/1.1 204 No Content
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:33:21 GMT
Content-Type: application/json
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

### Delete Profiles

Delete multiple profiles by providing a list of profile IDs.

> Must-have: `user_token` and at least one `profile_id`

```bash
curl -s -S -i -X PATCH -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/profiles -d '{"profile_ids":["<profile_id_1>","<profile_id_2>"]}'
```

Response:

```bash
HTTP/1.1 204 No Content
Content-Type: application/json
```

### Search Profiles

Full-text and field search across all profiles the user can access. Accepts `name`, `metadata`, `limit`, and `offset` in the request body.

> Must-have: `user_token`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
  http://localhost/profiles/search \
  -d '{"name":"<profile_name>","limit":10,"offset":0}'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{"total":1,"offset":0,"limit":10,"profiles":[{"id":"db4b7428-e278-4fe3-b85a-d65554d6abe9","name":"profile_name","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a"}]}
```

### Search Profiles by Group

Search profiles filtered by a specific group.

> Must-have: `user_token` and `group_id`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
  http://localhost/groups/<group_id>/profiles/search \
  -d '{"name":"<profile_name>","limit":10,"offset":0}'
```

### Search Profiles by Org

Search profiles filtered by a specific organization.

> Must-have: `user_token` and `org_id`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
  http://localhost/svcthings/orgs/<org_id>/profiles/search \
  -d '{"name":"<profile_name>","limit":10,"offset":0}'
```

## Things

A thing represents a physical or virtual device — a sensor, actuator, gateway, or any connected asset — registered in the platform. Every thing belongs to a group and must be assigned to a **profile**, which defines its communication schema and behaviour. The `key` returned at creation is the thing's secret credential, used to authenticate all device-side API calls (messaging, metadata, commands).

### Create Things

One or more things can be created in a single request. Each thing must specify a `name`, a `type`, and is implicitly associated with the profile in the URL path.

Valid values for `type`: `device`, `sensor`, `actuator`, `controller`, `gateway`.

> Must-have: `user_token`, `profile_id`, `name`, `type`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
  http://localhost/profiles/<profile_id>/things \
  -d '[{"name":"<thing_name_1>","type":"device"},{"name":"<thing_name_2>","type":"sensor","metadata":{"key":"val"}}]'
```

Response:

```bash
HTTP/1.1 201 Created
Content-Type: application/json

{"things":[{"id":"4328f3e4-4c67-40b3-9491-0ab782c48d50","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name_1","type":"device","key":"828c6985-c2d6-419e-a124-ba99147b9920"},{"id":"38aa33fe-39e5-4ee3-97ba-4227cfac63f6","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name_2","type":"sensor","key":"f73e7342-06c1-499a-9584-35de495aa338","metadata":{"key":"val"}}]}
```

### Create Things with external ID

When integrating an existing asset registry (e.g. a device management system or ERP), you can supply your own UUID v4 as the thing ID. This avoids introducing an artificial cross-platform indirection — the same ID used in your external system becomes the thing ID in Mainflux, making the two records directly interchangeable without extra mapping.

Two constraints apply: the ID must be in **UUID v4 format**, and it must be **unique** across the Mainflux domain.

> Must-have: `user_token`, `profile_id`, `id`, `name`, `type`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
  http://localhost/profiles/<profile_id>/things \
  -d '[{"id":"<xxxxxxxx-xxxx-xxxx-xxxxxxxxxxxx0001>","name":"<thing_name_1>","type":"device"},{"id":"<xxxxxxxx-xxxx-xxxx-xxxxxxxxxxxx0002>","name":"<thing_name_2>","type":"sensor"}]'
```

Response:

```bash
HTTP/1.1 201 Created
Content-Type: application/json

{"things":[{"id":"<xxxxxxxx-xxxx-xxxx-xxxxxxxxxxxx0001>","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name_1","type":"device","key":"659aa6ca-1781-4a69-9a20-689ddb235506"},{"id":"<xxxxxxxx-xxxx-xxxx-xxxxxxxxxxxx0002>","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name_2","type":"sensor","key":"840c1ea1-2e8d-4809-a6d3-3433a5c489d2"}]}
```

### Create Things with external key

An `external_key` is a freeform, unique identifier you assign from an external system — for example, a serial number, device EUI, or asset tag. It lets external systems authenticate on behalf of a thing using their own identifier rather than the Mainflux-generated internal key. Must be at least 5 characters and unique across the platform.

The external key can be provided at creation time:

> Must-have: `user_token`, `profile_id`, `name`, `type`, `external_key`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
  http://localhost/profiles/<profile_id>/things \
  -d '[{"name":"<thing_name>","type":"device","external_key":"<external_key>"}]'
```

It can also be set or replaced on an existing thing:

```bash
curl -s -S -i -X PATCH -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
  http://localhost/things/<thing_id>/external-key \
  -d '{"key":"<external_key>"}'
```

And removed when no longer needed:

```bash
curl -s -S -i -X DELETE -H "Authorization: Bearer <user_token>" \
  http://localhost/things/<thing_id>/external-key
```

Once set, the thing can authenticate using its external key:

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" \
  http://localhost/identify \
  -d '{"key":"<external_key>","type":"external"}'
```

### View Thing

View a thing by ID.

> Must-have: `user_token` and `thing_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/things/<thing_id>
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:20:52 GMT
Content-Type: application/json
Content-Length: 185
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"id":"64140f0b-6448-41cf-967e-1bbcc703c332","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name","key":"659aa6ca-1781-4a69-9a20-689ddb235506","metadata":{"key":"val"}}
```

### View Metadata by Key

View the metadata of a thing by its `thing_key`.

> Must-have: `thing_key`

```bash
curl -s -S -i -X GET -H "Authorization: Thing <thing_key>" http://localhost/svcthings/metadata
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.20.0
Date: Tue, 21 Jan 2025 15:46:10 GMT
Content-Type: application/json
Content-Length: 29
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"metadata":{"test":"data"}}
```

### List Things

Get all things that the user can access. List endpoints accept `limit`, `offset`, `order`, `dir`, `name` (partial match), `metadata`, and `type` (filter by thing type: `device`, `sensor`, `actuator`, `controller`, `gateway`) query parameters. This applies to all "List Things" variants below (by group, by profile, by org) as well as the search endpoints.

> Must-have: `user_token`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/things

# Filter by type
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" "http://localhost/things?type=sensor"
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:21:49 GMT
Content-Type: application/json
Content-Length: 582
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":3,"offset":0,"limit":10,"things":[{"id":"64140f0b-6448-41cf-967e-1bbcc703c332","group_id":"550e8400-e29b-41d4-a716-446655440000","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name","type":"device","key":"659aa6ca-1781-4a69-9a20-689ddb235506","metadata":{"key":"val"}},{"id":"4328f3e4-4c67-40b3-9491-0ab782c48d50","group_id":"550e8400-e29b-41d4-a716-446655440000","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name_1","type":"device","key":"828c6985-c2d6-419e-a124-ba99147b9920"},{"id":"38aa33fe-39e5-4ee3-97ba-4227cfac63f6","group_id":"550e8400-e29b-41d4-a716-446655440000","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name_2","type":"sensor","key":"f73e7342-06c1-499a-9584-35de495aa338"}]}
```

### List Things by Group

List the things of a group.

> Must-have: `user_token`, `group_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/groups/<group_id>/things
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:21:49 GMT
Content-Type: application/json
Content-Length: 582
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":3,"offset":0,"limit":10,"things":[{"id":"64140f0b-6448-41cf-967e-1bbcc703c332","group_id":"550e8400-e29b-41d4-a716-446655440000","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name","key":"659aa6ca-1781-4a69-9a20-689ddb235506","metadata":{"key":"val"}},{"id":"4328f3e4-4c67-40b3-9491-0ab782c48d50","group_id":"550e8400-e29b-41d4-a716-446655440000","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name_1","key":"828c6985-c2d6-419e-a124-ba99147b9920"},{"id":"38aa33fe-39e5-4ee3-97ba-4227cfac63f6","group_id":"550e8400-e29b-41d4-a716-446655440000","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name_2","key":"f73e7342-06c1-499a-9584-35de495aa338"}]}
```

### List Things by Profile

List the things of a profile.

> Must-have: `user_token`, `profile_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/profiles/<profile_id>/things
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Mon, 24 Mar 2025 15:21:49 GMT
Content-Type: application/json
Content-Length: 582
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":3,"offset":0,"limit":10,"things":[{"id":"64140f0b-6448-41cf-967e-1bbcc703c332","group_id":"550e8400-e29b-41d4-a716-446655440000","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name","key":"659aa6ca-1781-4a69-9a20-689ddb235506","metadata":{"key":"val"}},{"id":"4328f3e4-4c67-40b3-9491-0ab782c48d50","group_id":"550e8400-e29b-41d4-a716-446655440000","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name_1","key":"828c6985-c2d6-419e-a124-ba99147b9920"},{"id":"38aa33fe-39e5-4ee3-97ba-4227cfac63f6","group_id":"550e8400-e29b-41d4-a716-446655440000","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name_2","key":"f73e7342-06c1-499a-9584-35de495aa338"}]}
```

### List Things by Org

List the things of an organization.

> Must-have: `user_token`, `org_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/svcthings/orgs/<org_id>/things
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Mon, 24 Mar 2025 15:21:49 GMT
Content-Type: application/json
Content-Length: 582
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":3,"offset":0,"limit":10,"things":[{"id":"64140f0b-6448-41cf-967e-1bbcc703c332","group_id":"550e8400-e29b-41d4-a716-446655440000","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name","key":"659aa6ca-1781-4a69-9a20-689ddb235506","metadata":{"key":"val"}},{"id":"4328f3e4-4c67-40b3-9491-0ab782c48d50","group_id":"550e8400-e29b-41d4-a716-446655440000","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name_1","key":"828c6985-c2d6-419e-a124-ba99147b9920"},{"id":"38aa33fe-39e5-4ee3-97ba-4227cfac63f6","group_id":"550e8400-e29b-41d4-a716-446655440000","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","name":"thing_name_2","key":"f73e7342-06c1-499a-9584-35de495aa338"}]}
```

### Update Thing

Updates a thing's name, type, key, or metadata. To reassign a thing to a different profile or group, use the [Update Thing Group and Profile](#update-thing-group-and-profile) endpoint instead.

> Must-have: `user_token`, `thing_id`, `name`, `key`, `type`

```bash
curl -s -S -i -X PUT -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/things/<thing_id> -d '{"name": "<thing_name>","key":"<thing_key>","type":"device"}'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:23:36 GMT
Content-Type: application/json
Content-Length: 0
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

### Update Thing Group and Profile

Reassigns a thing to a different profile and/or group. The profile must belong to the target group.

> Must-have: `user_token`, `thing_id`, `profile_id`, `group_id`

```bash
curl -s -S -i -X PATCH -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/things/<thing_id> -d '{"profile_id":"<profile_id>","group_id":"<group_id>"}'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:23:36 GMT
Content-Type: application/json
Content-Length: 0
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

### Update Things Metadata

Update the metadata of multiple things.

> Must-have: `user_token`

```bash
curl -s -S -i -X PUT -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/things -d '[{"id":"64140f0b-6448-41cf-967e-1bbcc703c332","metadata":{"new_key1":"new_val1"}},{"id":"4328f3e4-4c67-40b3-9491-0ab782c48d50","metadata":{"new_key2":"new_val2"}}]'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Mon, 24 Mar 2025 16:00:00 GMT
Content-Type: application/json
Content-Length: 0
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

### Delete Thing

Delete a thing.

> Must-have: `user_token` and `thing_id`

```bash
curl -s -S -i -X DELETE -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/things/<thing_id>
```

Response:

```bash
HTTP/1.1 204 No Content
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 15:24:44 GMT
Content-Type: application/json
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

### Identify

Validates a thing's key and returns its ID. The `type` field must be `internal` or `external`, depending on which key type is being submitted.

> Must-have: `thing_key`, `type`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" http://localhost/identify -d '{"key": "<thing_key>", "type": "internal"}'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Mon, 22 Mar 2021 15:04:41 GMT
Content-Type: application/json
Content-Length: 46
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"id":"d69d0098-072b-41bf-8c6e-ce4dbb12d333"}
```

### Get Group by Thing

Returns the group a thing belongs to.

> Must-have: `user_token` and `thing_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/things/<thing_id>/groups
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","name":"group_name","org_id":"...","description":"...","metadata":{},"created_at":"...","updated_at":"..."}
```

### Search Things

Full-text and field search across all things the user can access. Accepts `name`, `metadata`, `limit`, and `offset` in the request body.

> Must-have: `user_token`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
  http://localhost/things/search \
  -d '{"name":"<thing_name>","limit":10,"offset":0}'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{"total":1,"offset":0,"limit":10,"things":[{"id":"4328f3e4-4c67-40b3-9491-0ab782c48d50","name":"thing_name","key":"828c6985-c2d6-419e-a124-ba99147b9920","group_id":"c9bf9e57-1685-4c89-bafb-ff5af830be8a","profile_id":"a9bf9e57-1685-4c89-bafb-ff5af830be8b","type":"device"}]}
```

### Search Things by Profile

Search things filtered by a specific profile.

> Must-have: `user_token` and `profile_id`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
  http://localhost/profiles/<profile_id>/things/search \
  -d '{"name":"<thing_name>","limit":10,"offset":0}'
```

### Search Things by Group

Search things filtered by a specific group.

> Must-have: `user_token` and `group_id`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
  http://localhost/groups/<group_id>/things/search \
  -d '{"name":"<thing_name>","limit":10,"offset":0}'
```

### Search Things by Org

Search things filtered by a specific organization.

> Must-have: `user_token` and `org_id`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
  http://localhost/svcthings/orgs/<org_id>/things/search \
  -d '{"name":"<thing_name>","limit":10,"offset":0}'
```

### Backup Things

Exports all Groups, Group Memberships, Profiles and Things, including the Thing keys. Requires admin privileges.

> Must-have: `user_token`

```bash
curl -s -S -X GET -H "Authorization: Bearer <user_token>" http://localhost/svcthings/backup -o things-backup.json
```

The backup is a JSON document with the `groups`, `group_memberships`, `profiles` and `things` lists.

### Restore Things

Restores Groups, Group Memberships, Profiles and Things from a backup file created by [Backup Things](#backup-things). Requires admin privileges and `Content-Type: application/json`.

> Must-have: `user_token`, `file_name`

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" http://localhost/svcthings/restore --data-binary @<file_name>
```

Response:

```bash
HTTP/1.1 201 Created
```

## Messages

### Send Messages

Sends messages over HTTP.

> Must-have: `thing_key`

For SenML:

```bash
curl -s -S -i -X POST -H "Authorization: Thing <thing_key>" -H "Content-Type: application/json" "http://localhost/http/messages" -d '[{"bn":"some-base-name:","bt":1.276020076001e+09,"bu":"A","bver":5,"n":"voltage","u":"V","v":120.1}, {"n":"current","t":-5,"v":1.2}, {"n":"current","t":-4,"v":1.3}]'
```

For JSON:

```bash
curl -X POST -H "Authorization: Thing <thing_key>" -H "Content-Type: application/json" "http://localhost/http/messages" -d '[{ "name": "temperature", "value": 20.5, "unit": "°C"}, {"name": "humidity", "value": 68, "unit": "%"}]'
```

Response:

```bash
HTTP/1.1 202 Accepted
Server: nginx/1.16.0
Date: Wed, 10 Mar 2021 16:53:54 GMT
Content-Length: 0
Connection: keep-alive
```

### Read Messages

Reads messages from the database with optional filtering and pagination.

> Must-have: `user_token` and `format`.

For SenML:

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" "http://localhost/reader/senml"
```

For JSON:

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" "http://localhost/reader/json"
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Wed, 10 Mar 2021 16:54:58 GMT
Content-Length: 660

{"offset":0,"limit":10,"format":"messages","total":3,"messages":[{"thing_id":"33eb28c3-4ca2-45c3-b1c5-d5d049c6c24e","protocol":"http","name":"some-base-name:voltage","unit":"V","time":1276020076.001,"value":120.1},{"thing_id":"33eb28c3-4ca2-45c3-b1c5-d5d049c6c24e","protocol":"http","name":"some-base-name:current","unit":"A","time":1276020072.001,"value":1.3},{"thing_id":"33eb28c3-4ca2-45c3-b1c5-d5d049c6c24e","protocol":"http","name":"some-base-name:current","unit":"A","time":1276020071.001,"value":1.2}]}
```

### Delete All Messages

Deletes all messages for the authenticated thing, with an optional time range filter.

> Must-have: `user_token`

For SenML:

```bash
curl -X DELETE -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" "http://localhost/reader/senml?from=<start_timestamp>&to=<end_timestamp>"
```

For JSON:

```bash
curl -X DELETE -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" "http://localhost/reader/json?from=<start_timestamp>&to=<end_timestamp>"
```

Response:

```bash
HTTP/1.1 204 No Content
```

### Delete Messages by Thing

Deletes messages from a specific thing, with an optional time range filter.

> Must-have: `user_token`, `thing_id`

For SenML:

```bash
curl -X DELETE -H "Authorization: Bearer <user_token>" "http://localhost/reader/senml/<thing_id>?from=<start_timestamp>&to=<end_timestamp>"
```

For JSON:

```bash
curl -X DELETE -H "Authorization: Bearer <user_token>" "http://localhost/reader/json/<thing_id>?from=<start_timestamp>&to=<end_timestamp>"
```

Response:

```bash
HTTP/1.1 204 No Content
```

Note: `<start_timestamp>` and `<end_timestamp>` are int values in nanoseconds. Currently supported formats are `json` and `senml`.

### Backup Messages

Exports all stored JSON and SenML messages as a single JSON document. Requires admin privileges.

> Must-have: `user_token`

```bash
curl -s -S -X GET -H "Authorization: Bearer <user_token>" "http://localhost/reader/backup" -o "backup.json"
```

### Export Messages

Exports messages in a specific format, optionally converting to CSV.

> Must-have: `user_token`

For SenML:

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" "http://localhost/reader/senml/export?convert=<file_type>" -o "<file_name>.<file_type>"
```

For JSON:

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" "http://localhost/reader/json/export?convert=<file_type>" -o "<file_name>.<file_type>"
```

Note: You can use `csv` or `json` for `file_type`. If `?convert` is omitted, the response is returned as JSON.

### Restore Messages

Restores messages from a backup file created by [Backup Messages](#backup-messages). Requires admin privileges and `Content-Type: application/json`.

> Must-have: `user_token`, `file_name`

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" "http://localhost/reader/restore" --data-binary @<file_name>
```

Response:

```bash
HTTP/1.1 201 Created
```

### Search Messages

Search messages using one or more queries. Each query supports filtering, pagination, and aggregation options.

> Must-have: `user_token`

For SenML:

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" "http://localhost/reader/senml/search" -d '[{"thing_id":"<thing_id>","from":<start_timestamp>,"to":<end_timestamp>,"limit":10,"offset":0}]'
```

For JSON:

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" "http://localhost/reader/json/search" -d '[{"thing_id":"<thing_id>","from":<start_timestamp>,"to":<end_timestamp>,"limit":10,"offset":0}]'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Wed, 10 Mar 2021 16:54:58 GMT
Content-Length: 660

[{"total":1,"messages":[{"thing_id":"33eb28c3-4ca2-45c3-b1c5-d5d049c6c24e","protocol":"http","name":"some-base-name:voltage","unit":"V","time":1276020076.001,"value":120.1}]}]
```

## API Key

### Issue API Key

Generates a new API key. The new API key is uniquely identified by its ID.
Duration is expressed in seconds.

The `type` must be `2` and the `duration` must be positive; otherwise the request fails with `400 Bad Request`. Login and recovery keys are issued only by the Users service.

> Must-have: `user_token`

```bash
curl -isSX POST  http://localhost/keys -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" -d '{"type":2, "duration":10000}'
```

Response:

```bash
HTTP/1.1 201 Created
Server: nginx/1.20.0
Date: Sun, 19 Dec 2021 17:39:44 GMT
Content-Type: application/json
Content-Length: 476
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"id":"4d62fb1e-085e-435c-a0c5-5255febfa35b","value":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE2NDAwMzU1ODQsImp0aSI6IjRkNjJmYjFlLTA4NWUtNDM1Yy1hMGM1LTUyNTVmZWJmYTM1YiIsImlhdCI6MTYzOTkzNTU4NCwiaXNzIjoibWFpbmZsdXguYXV0aCIsInN1YiI6ImZscDFAZW1haWwuY29tIiwiaXNzdWVyX2lkIjoiYzkzY2FmYjMtYjNhNy00ZTdmLWE0NzAtMTVjMTRkOGVkMWUwIiwidHlwZSI6Mn0.RnvjhygEPPWFDEUKtfk5okzVhZzOcO0azr8gd5vby5M","issued_at":"2021-12-19T17:39:44.175088349Z","expires_at":"2021-12-20T21:26:24.175088349Z"}
```

### View API key details

> Must-have: 'user_token' and 'key_id'

```bash
curl -isSX GET  http://localhost/keys/<key_id> -H 'Content-Type: application/json' -H 'Authorization: Bearer <user_token>'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.20.0
Date: Sun, 19 Dec 2021 17:43:30 GMT
Content-Type: application/json
Content-Length: 218
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"id":"f630f594-d967-4c54-85ef-af58efe8e8ed","issuer_id":"c93cafb3-b3a7-4e7f-a470-15c14d8ed1e0","subject":"test@email.com","type":2,"issued_at":"2021-12-19T17:42:40.884521Z","expires_at":"2021-12-20T21:29:20.884521Z"}
```

### List API Keys

Returns a paginated list of API keys issued by the authenticated user.

> Must-have: `user_token`

```bash
curl -isSX GET http://localhost/keys -H 'Authorization: Bearer <user_token>'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.20.0
Date: Sun, 19 Dec 2021 17:50:00 GMT
Content-Type: application/json
Content-Length: 320
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":1,"offset":0,"limit":10,"keys":[{"id":"f630f594-d967-4c54-85ef-af58efe8e8ed","issuer_id":"c93cafb3-b3a7-4e7f-a470-15c14d8ed1e0","subject":"test@email.com","type":2,"issued_at":"2021-12-19T17:42:40.884521Z","expires_at":"2021-12-20T21:29:20.884521Z"}]}
```

### Revoke API Key

> Must-have: `user_token` and `key_id`

```bash
curl -isSX DELETE  http://localhost/keys/<key_id> -H 'Content-Type: application/json' -H 'Authorization: Bearer <user_token>'
```

Response:

```bash
HTTP/1.1 204 No Content
Server: nginx/1.20.0
Date: Sun, 19 Dec 2021 17:47:11 GMT
Content-Type: application/json
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

The request fails with `404 Not Found` when the API key does not exist.

## Org Invites

Org Invites allow organization administrators to invite registered users to join an organization. An invitation is delivered via email and must be explicitly accepted or declined by the recipient.

### Create Org Invite

Creates an invitation for a registered user to join the specified organization with a given role. An optional list of groups and roles can be included; the invitee will be automatically added to those groups upon acceptance.

> Must-have: `user_token`, `org_id`, `email`, `role`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/orgs/<org_id>/invites -d '{"email":"<invitee_email>","role":"editor","redirect_path":"/invite-view"}'
```

Response:

```bash
HTTP/1.1 201 Created
Content-Type: application/json
Date: Fri, 14 Jul 2023 14:03:14 GMT
Content-Length: 0
```

### List Org Invites

Returns a paginated list of invitations for the specified organization.

> Must-have: `user_token`, `org_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/orgs/<org_id>/invites
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Fri, 14 Jul 2023 14:05:00 GMT
Content-Length: 350

{"total":1,"offset":0,"limit":10,"invites":[{"id":"a1b2c3d4-e5f6-7890-abcd-ef1234567890","invitee_email":"<invitee_email>","inviter_id":"a08bd22c-916d-4ed1-8ca4-8d32ede58822","inviter_email":"admin@example.com","org_id":"25da5d7a-d3f5-435e-bcad-0cf22343121a","org_name":"my_org","invitee_role":"editor","state":"pending","created_at":"2023-07-14T14:03:14.897Z","expires_at":"2023-07-21T14:03:14.897Z"}]}
```

### View Org Invite

Returns the details of a specific invitation.

> Must-have: `user_token`, `invite_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/svcauth/invites/<invite_id>
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Fri, 14 Jul 2023 14:06:00 GMT
Content-Length: 310

{"id":"a1b2c3d4-e5f6-7890-abcd-ef1234567890","invitee_email":"<invitee_email>","inviter_id":"a08bd22c-916d-4ed1-8ca4-8d32ede58822","inviter_email":"admin@example.com","org_id":"25da5d7a-d3f5-435e-bcad-0cf22343121a","org_name":"my_org","invitee_role":"editor","state":"pending","created_at":"2023-07-14T14:03:14.897Z","expires_at":"2023-07-21T14:03:14.897Z"}
```

### Accept Org Invite

The invitee accepts the invitation. Upon acceptance, the invitee is added to the organization (and any groups specified in the invite) with the assigned role.

> Must-have: `user_token` (of the invitee), `invite_id`

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" http://localhost/svcauth/invites/<invite_id>/accept
```

Response:

```bash
HTTP/1.1 201 Created
Content-Type: application/json
Date: Fri, 14 Jul 2023 14:10:00 GMT
Content-Length: 0
```

The request fails with `409 Conflict` when the invite is not pending.

### Decline Org Invite

The invitee declines the invitation.

> Must-have: `user_token` (of the invitee), `invite_id`

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" http://localhost/svcauth/invites/<invite_id>/decline
```

Response:

```bash
HTTP/1.1 204 No Content
Content-Type: application/json
Date: Fri, 14 Jul 2023 14:11:00 GMT
```

The request fails with `409 Conflict` when the invite is not pending.

### Revoke Org Invite

The inviter cancels a pending invitation. Only the user who created the invite can revoke it.

> Must-have: `user_token` (of the inviter), `invite_id`

```bash
curl -s -S -i -X DELETE -H "Authorization: Bearer <user_token>" http://localhost/svcauth/invites/<invite_id>
```

Response:

```bash
HTTP/1.1 204 No Content
Content-Type: application/json
Date: Fri, 14 Jul 2023 14:12:00 GMT
```

The request fails with `409 Conflict` when the invite is not pending.

### List Invites Received by User

Returns a paginated list of invitations received by the specified user (as invitee). The endpoint accepts `limit`, `offset`, `order`, `dir`, `state`, and `email` (partial match on the inviter email) query parameters.

> Must-have: `user_token`, `user_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/svcauth/users/<user_id>/invites/received
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Fri, 14 Jul 2023 14:13:00 GMT
Content-Length: 350

{"total":1,"offset":0,"limit":10,"invites":[{"id":"a1b2c3d4-e5f6-7890-abcd-ef1234567890","invitee_email":"<invitee_email>","inviter_email":"admin@example.com","org_id":"25da5d7a-d3f5-435e-bcad-0cf22343121a","org_name":"my_org","invitee_role":"editor","state":"pending","created_at":"2023-07-14T14:03:14.897Z","expires_at":"2023-07-21T14:03:14.897Z"}]}
```

### List Invites Sent by User

Returns a paginated list of invitations sent by the specified user (as inviter). The endpoint accepts `limit`, `offset`, `order`, `dir`, `state`, and `email` (partial match on the invitee email) query parameters.

> Must-have: `user_token`, `user_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/svcauth/users/<user_id>/invites/sent
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Fri, 14 Jul 2023 14:14:00 GMT
Content-Length: 350

{"total":1,"offset":0,"limit":10,"invites":[{"id":"a1b2c3d4-e5f6-7890-abcd-ef1234567890","invitee_email":"<invitee_email>","inviter_email":"admin@example.com","org_id":"25da5d7a-d3f5-435e-bcad-0cf22343121a","org_name":"my_org","invitee_role":"editor","state":"pending","created_at":"2023-07-14T14:03:14.897Z","expires_at":"2023-07-21T14:03:14.897Z"}]}
```

## Platform Invites

Platform Invites allow administrators to invite unregistered users to the platform, optionally pre-assigning them to an organization and groups. Unlike Org Invites (which target already-registered users), Platform Invites are for onboarding new users.

### Create Platform Invite

> Must-have: `user_token`, `email`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
  http://localhost/svcusers/invites \
  -d '{"email":"<invitee_email>","org_id":"<org_id>","role":"editor","group_invites":[{"group_id":"<group_id>","member_role":"viewer"}]}'
```

Response:

```bash
HTTP/1.1 201 Created
Content-Type: application/json
Location: /invites/a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

### List Platform Invites

Get all platform invites. The endpoint accepts `limit`, `offset`, `order`, `dir`, `state`, and `email` (partial match on the invitee email) query parameters.

> Must-have: `user_token`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" http://localhost/svcusers/invites
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{"total":1,"offset":0,"limit":10,"invites":[{"id":"a1b2c3d4-e5f6-7890-abcd-ef1234567890","invitee_email":"<invitee_email>","state":"pending","created_at":"2023-07-14T14:03:14.897Z","expires_at":"2023-07-21T14:03:14.897Z"}]}
```

### View Platform Invite

Returns the details of a single Platform Invite. No authentication is required — the invite ID acts as a shared secret, allowing the link to be opened by the recipient before they have an account.

> Must-have: `invite_id`

```bash
curl -s -S -i -X GET http://localhost/svcusers/invites/<invite_id>
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"a1b2c3d4-e5f6-7890-abcd-ef1234567890","invitee_email":"<invitee_email>","state":"pending","created_at":"2023-07-14T14:03:14.897Z","expires_at":"2023-07-21T14:03:14.897Z","org_invite":{"id":"b2c3d4e5-f6a7-8901-bcde-f12345678901","org_id":"25da5d7a-d3f5-435e-bcad-0cf22343121a","org_name":"my_org","invitee_role":"editor","group_invites":[{"group_id":"c3d4e5f6-a7b8-9012-cdef-123456789012","member_role":"viewer"}]}}
```

The `org_invite` field is omitted when the Platform Invite has no org component.

### Revoke Platform Invite

Cancels a pending Platform Invite, together with its Org Invite if it has one. Requires admin privileges.

> Must-have: `user_token`, `invite_id`

```bash
curl -s -S -i -X DELETE -H "Authorization: Bearer <user_token>" http://localhost/svcusers/invites/<invite_id>
```

Response:

```bash
HTTP/1.1 204 No Content
```

The request fails with `409 Conflict` when the invite is not pending.

### Register via Platform Invite

Completes registration for a user who received a Platform Invite. The submitted email must match the invite.

> Must-have: `invite_id`, `email`, `password`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" \
  http://localhost/register/invite/<invite_id> \
  -d '{"email":"<invitee_email>","password":"<password>"}'
```

Response:

```bash
HTTP/1.1 201 Created
```

## Webhooks

### Create Webhooks

Creates webhooks for a thing. Each webhook requires a `name` and the `url` to which messages are forwarded, and accepts optional HTTP `headers` and `metadata`.

Multiple webhooks can be created in a single request.

> Must-have: `user_token`, `thing_id`, `name` and `url`

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" http://localhost/svcwebhooks/things/<thing_id>/webhooks -d '[{"name":"webhook_name","url":"https://webhook.com","headers":{"content_type":"application/json"}}]'
```

Response:

```bash
HTTP/1.1 201 Created
Server: nginx/1.20.0
Date: Thu, 11 Apr 2024 11:47:12 GMT
Content-Type: application/json
Content-Length: 257
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"webhooks":[{"id":"f630f594-d967-4c54-85ef-af58efe8e8ed","group_id":"c93cafb3-b3a7-4e7f-a470-15c14d8ed1e0","thing_id":"64140f0b-6448-41cf-967e-1bbcc703c332","name":"webhook_name","url":"https://webhook.com","headers":{"content_type":"application/json"}}]}

```

### List Webhooks by Group

List the webhooks of a group.

> Must-have: `user_token` and `group_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" http://localhost/svcwebhooks/groups/<group_id>/webhooks
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.20.0
Date: Thu, 11 Apr 2024 11:44:57 GMT
Content-Type: application/json
Content-Length: 488
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":3,"offset":0,"limit":10,"webhooks":[{"id":"f630f594-d967-4c54-85ef-af58efe8e8ed","thing_id":"64140f0b-6448-41cf-967e-1bbcc703c332","group_id":"50e6b371-60ff-45cf-bb52-8200e7cde536","name":"Test","url":"https://api.test.com/","headers":{"content_type":"application/json"}},{"id":"1234f594-d967-4c54-85ef-af58efe8e8ed","thing_id":"12140f0b-6448-41cf-967e-1bbcc703c332","group_id":"50e6b371-60ff-45cf-bb52-8200e7cde536","name":"Test2","url":"https://api.test2.com/","headers":{}}]}
```

### List Webhooks by Thing

List the webhooks of a thing.

> Must-have: `user_token` and `thing_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" http://localhost/svcwebhooks/things/<thing_id>/webhooks
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.20.0
Date: Mon, 24 Mar 2025 11:44:57 GMT
Content-Type: application/json
Content-Length: 250
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":1,"offset":0,"limit":10,"webhooks":[{"id":"f630f594-d967-4c54-85ef-af58efe8e8ed","thing_id":"64140f0b-6448-41cf-967e-1bbcc703c332","group_id":"50e6b371-60ff-45cf-bb52-8200e7cde536","name":"Test","url":"https://api.test.com/","headers":{"content_type":"application/json"}}]}
```

### Search Webhooks by Group

Search webhooks for a specific group with filtering and pagination options.

> Must-have: `user_token` and `group_id`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/svcwebhooks/groups/<group_id>/webhooks/search -d '{"name":"<webhook_name>","limit":10,"offset":0,"order":"name","dir":"asc"}'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Thu, 11 Apr 2024 11:44:57 GMT
Content-Length: 488

{"total":1,"offset":0,"limit":10,"order":"name","dir":"asc","name":"<webhook_name>","webhooks":[{"id":"f630f594-d967-4c54-85ef-af58efe8e8ed","thing_id":"64140f0b-6448-41cf-967e-1bbcc703c332","group_id":"50e6b371-60ff-45cf-bb52-8200e7cde536","name":"Test","url":"https://api.test.com/","headers":{"content_type":"application/json"},"metadata":{"key":"value"}}]}
```

### Search Webhooks by Thing

Search webhooks for a specific thing with filtering and pagination options.

> Must-have: `user_token` and `thing_id`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" http://localhost/svcwebhooks/things/<thing_id>/webhooks/search -d '{"name":"<webhook_name>","limit":10,"offset":0,"order":"name","dir":"asc"}'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Mon, 24 Mar 2025 11:44:57 GMT
Content-Length: 250

{"total":1,"offset":0,"limit":10,"order":"name","dir":"asc","name":"<webhook_name>","webhooks":[{"id":"f630f594-d967-4c54-85ef-af58efe8e8ed","thing_id":"64140f0b-6448-41cf-967e-1bbcc703c332","group_id":"50e6b371-60ff-45cf-bb52-8200e7cde536","name":"Test","url":"https://api.test.com/","headers":{"content_type":"application/json"},"metadata":{"key":"value"}}]}
```

### View Webhook

View a webhook by ID.

> Must-have: `user_token` and `group_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" http://localhost/webhooks/<webhook_id>
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.20.0
Date: Thu, 11 Apr 2024 11:44:57 GMT
Content-Type: application/json
Content-Length: 185
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"id":"f630f594-d967-4c54-85ef-af58efe8e8ed","thing_id":"64140f0b-6448-41cf-967e-1bbcc703c332","group_id":"50e6b371-60ff-45cf-bb52-8200e7cde536","name":"Test","url":"https://api.test.com/","headers":{"content_type":"application/json"}}
```

### Update Webhook

Update a webhook.

> Must-have: `user_token` and `webhook_id`

```bash
curl -s -S -i -X PUT -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/webhooks/<webhook_id> -d '{"name": "<webhook_name>"}'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Thu, 11 Apr 2024 11:54:52 GMT
Content-Type: application/json
Content-Length: 0
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

### Delete Webhooks

Delete webhooks by ID.

> Must-have: `user_token`, webhook_ids

```bash
curl -s -S -i -X PATCH -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/webhooks -d '{"webhook_ids":["c93cafb3-b3a7-4e7f-a470-15c14d8ed1e0","2513d843-abf8-4db4-93fd-bdc8917d42mm"]}'
```

Response:

```bash
HTTP/1.1 204 No Content
Server: nginx/1.16.0
Date: Thu, 11 Apr 2024 11:55:10 GMT
Content-Type: application/json
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

## Notifiers

### Create Notifiers

Creates notifiers for a group. Each notifier requires a `name` and the `contacts` to which notifications are sent, and accepts optional `metadata`.

Multiple notifiers can be created in a single request.

> Must-have: `user_token`, `group_id`, `name` and `contacts`

```bash
curl -s -S -i -X POST -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" http://localhost/svcsmtp/groups/<group_id>/notifiers -d '{"notifiers":[{"name":"notifier_name","contacts":["email1@example.com","email2@example.com"],"metadata":{}}]}'
```

Response:

```bash
HTTP/1.1 201 Created
Server: nginx/1.20.0
Date: Thu, 11 Apr 2024 12:17:12 GMT
Content-Type: application/json
Content-Length: 190
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"notifiers":[{"id":"a630f594-d967-4c54-85ef-af58efe8e8eb","group_id":"c93cafb3-b3a7-4e7f-a470-15c14d8ed1e0","name":"notifier_name","contacts":["email1@example.com","email2@example.com"]}]}

```

**Note:** Creating notifiers requires the `editor` role in the group.

### List Notifiers by Group

List the notifiers of a group.

> Must-have: `user_token` and `group_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" http://localhost/svcsmtp/groups/<group_id>/notifiers
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.20.0
Date: Thu, 11 Apr 2024 12:19:57 GMT
Content-Type: application/json
Content-Length: 337
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"total":2,"offset":0,"limit":10,"notifiers":[{"id":"a630f594-d967-4c54-85ef-af58efe8e8eb","group_id":"50e6b371-60ff-45cf-bb52-8200e7cde536","name":"Test","contacts": ["test1@example.com"]},{"id":"2234f594-d967-4c54-85ef-af58efe8e8ed","group_id":"50e6b371-60ff-45cf-bb52-8200e7cde536","name":"Test2","contacts": ["test2@example.com"]}]}
```

### Search Notifiers by Group

Search Notifiers for a specific group with filtering and pagination.

> Must-have: `user_token` and `group_id`

```bash
curl -s -S -i -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <user_token>" \
http://localhost/svcsmtp/groups/<group_id>/notifiers/search \
-d '{"name":"<notifier_name>","limit":10,"offset":0,"order":"name","dir":"asc"}'
```

Response:

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Date: Thu, 11 Apr 2024 12:19:57 GMT
Content-Length: 337

{"total":2,"offset":0,"limit":10,"order":"name","dir":"asc","name":"<notifier_name>","notifiers":[{"id":"a630f594-d967-4c54-85ef-af58efe8e8eb","group_id":"50e6b371-60ff-45cf-bb52-8200e7cde536","name":"Test","contacts":["test1@example.com"],"metadata":{"key":"value"}},{"id":"2234f594-d967-4c54-85ef-af58efe8e8ed","group_id":"50e6b371-60ff-45cf-bb52-8200e7cde536","name":"Test2","contacts":["test2@example.com"],"metadata":{"key":"value"}}]}
```

### View Notifier

View a notifier by ID.

> Must-have: `user_token` and `group_id`

```bash
curl -s -S -i -X GET -H "Authorization: Bearer <user_token>" -H "Content-Type: application/json" http://localhost/svcsmtp/notifiers/<notifier_id>
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.20.0
Date: Thu, 11 Apr 2024 12:24:57 GMT
Content-Type: application/json
Content-Length: 145
Connection: keep-alive
Access-Control-Expose-Headers: Location

{"id":"a630f594-d967-4c54-85ef-af58efe8e8eb","group_id":"50e6b371-60ff-45cf-bb52-8200e7cde536","name":"Test","contacts": ["test1@example.com"]}}
```

### Update Notifier

Update a notifier.

> Must-have: `user_token` and `notifier_id`

```bash
curl -s -S -i -X PUT -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/svcsmtp/notifiers/<notifier_id> -d '{"name": "<new_notifier_name>"}'
```

Response:

```bash
HTTP/1.1 200 OK
Server: nginx/1.16.0
Date: Thu, 11 Apr 2024 12:34:52 GMT
Content-Type: application/json
Content-Length: 0
Connection: keep-alive
Access-Control-Expose-Headers: Location
```

### Delete Notifiers

Delete notifiers by ID.

> Must-have: `user_token` and `notifier_ids`

```bash
curl -s -S -i -X PATCH -H "Content-Type: application/json" -H  "Authorization: Bearer <user_token>" http://localhost/svcsmtp/notifiers -d '{"notifier_ids":["a93cafb3-b3a7-4e7f-a470-15c14d8ed1e1","b513d843-abf8-4db4-93fd-bdc8917d42m2"]}'
```

Response:

```bash
HTTP/1.1 204 No Content
Server: nginx/1.16.0
Date: Thu, 11 Apr 2024 12:55:10 GMT
Content-Type: application/json
Connection: keep-alive
Access-Control-Expose-Headers: Location
```
