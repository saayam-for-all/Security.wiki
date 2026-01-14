# **Purpose**

This wiki page is regarding the migration of our current Cognito User Pool to a new one to fix critical issues with social login (Google/Facebook) authentication.

## **JSON configuration Files**

[saayam_dev_user-pool-config.json](https://github.com/user-attachments/files/24625387/saayam_dev_user-pool-config.json)

[saayam_test_webapp_config.json](https://github.com/user-attachments/files/24625390/saayam_test_webapp_config.json)



# **Current Issue**

Social login (Google/Facebook) fails with the following error:
```
User pool client does not have required attributes: phone_number
```

**Impact:**
- Users cannot sign up or log in using Google/Facebook
- Only email/password registration works


## **Reason for Login Failures:**

The current Userpool, which is DevUserPool, has 4 required attributes that social identity providers don't always provide. When Google/Facebook doesn't provide a required attribute, Cognito rejects the sign-up, and the authentication fails.

* email
* phone_number
* given_name
* family_name
```
"SchemaAttributes": [ {
                "Name": "phone_number",
                "Required": true,
                }
            },
	       {
                "Name": "email",
                "Required": true,
                }
            }
	       {
                "Name": "given_name",
                "Required": true,
               },

              {
                "Name": "family_name",
                "Required": true,
               } ]

```
Moreover, the UserAttributes used are email and Phone_number. This means that an email or phone number is always required for authentication.

```
"UsernameAttributes": [
            "email",
            "phone_number"
        ],

```
Once a user pool is created, you **CANNOT** change:
- `UsernameAttributes` - How users sign in
- `SchemaAttributes` - Required status (cannot change `Required: true` - > `Required: false`)


# Recommended Changes

Cognito supports `AliasAttributes`, which act as an optional attribute that it can collect during signup/sign-in. By making the `sub` field required, which is a unique username that Cognito generates for each user, we can leave the `UsernameAttributes` empty and place `email`, `phone_number` under 
`AliasAttributes`. This will ensure that social and traditional sign-ups/logins work without any issues.

It is worth noting that `UsernameAttributes`, when left empty ([]), will require a unique username for each user, which is a limitation of this approach. 
`This means that the application should have a username field or a backend process that generates a username for each user.`

## Configuration Changes

### 1. UsernameAttributes

| Setting | Old Value | New Value | Reason |
|---------|-----------|-----------|--------|
| `UsernameAttributes` | `["email", "phone_number"]` | `[]` | Allows username-based auth, compatible with social login |


### 2. AliasAttributes 

| Setting | Old Value | New Value | Reason |
|---------|-----------|-----------|--------|
| `AliasAttributes` | `null` | `["email", "phone_number"]` | Users can sign in with email OR phone OR username |

 **Despite having usernames, users can still log in with their email (they never need to see/remember the username).**

### 3. Required Attributes

| Attribute | Old Value | New Value | Reason |
|-----------|-----------|-----------|--------|
| `email` | `Required: true` | `Required: false` | Social providers don't guarantee email |
| `phone_number` | `Required: true` | `Required: false` | Social providers don't provide phone |
| `given_name` | `Required: true` | `Required: false` | May be missing from social providers |
| `family_name` | `Required: true` | `Required: false` | May be missing from social providers |

**All user attributes become optional, allowing social login to succeed.**

# Code Changes Required

## **Change 1: Sign-Up Flow: Direct Registration Auth Flow**

With the new configuration, Cognito requires a `username` field, but our sign-up form doesn't collect usernames.

**Current attributes in the sign-up form:**
```
- First Name
- Last Name  
- Email
- Password
```

### **Workaround to avoid frontend changes**
Another workaround to avoid making any frontend changes is to create a backend process to create a username using `UUIDv4` or any combination of user identity attributes. `This is only for sign-ups through web-apps and will not be required for social flows, as each IdP creates a unique user ID and Cognito auto-generates a username from the IDP's user ID`

## **Login Flow and Social Login**

We don't need to make any changes to the login flows:

* Login flow remains the same because we're using email as an alias.
* Social login continues to work the same way without `phone_number` or `email`.
