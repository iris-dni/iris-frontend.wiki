## Enable basic auth

If basic HTTP auth protection is required (e.g. for staging servers) it can be enabled via ENV variables:

```
# feature flag to enable basic auth
HTTP_AUTH_ENABLED=true 
# HTTP auth username
HTTP_AUTH_USER=secretuser
# hashed password
HTTP_AUTH_PASSWORD=xxxxxxxxxxxxxxxxxxxxx
```

## Generate password hash

To generate the password hash there is a command line script that logs the password to the console.
Run this from the root folder of the project:

```
node scripts/generate-auth-password.js passwordtobehashed
```
