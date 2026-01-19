# **Purpose**

* This document serves as the procedure and architecture for managing CMK's, which are responsible for encrypting DB secrets in SSM Parameter Store.

# **CMK Scope**

* Currently, one CMK is used to decrypt all the DB secrets per environment. The CMK is designed to be used only by SSM for SecureString to reduce the blast radius and reduce risk.

# **Architecture and Phases**

The steps required to efficiently create/manage CMKs and use them to secure DB Secrets involve the following steps:

* Create a CMK with a baseline key policy
* Define the intended usage 
* IAM Authorization: create roles with permissions to access parameters with decryption. 


## **CMK Creation:**

Use the command below to create a new key:

`aws kms create-key --description "CMK for encrypting SSM SecureString parameters (env)" --policy file://kms_key_policy.json --region us-east-1`

**PleaNote: env—dev|QA|staging|prod. The policy can be a file or a manually created policy using the IAM console, whichever works.**

[kms_key_policy.json](https://github.com/user-attachments/files/24723688/kms_key_policy.json)


### Step 1:
 
You'll be displayed an output in JSON format, displaying the information about the CMK key. Make a note of the `key-id`

### Step 2:

Create an alias for the CMK using the key ID. Creating an alias prevents hardcoding the key ID and allows transparent use in IAM policies, which we will work on later in the phases

`aws kms create-alias --alias-name alias/ssm-<env> --target-key-id <key-id>`

**Please Note: env—dev|QA|staging|prod.**

### Step 3:

The KMS keys should be rotated frequently, and we should allow the automatic rotation of keys in the environment. The automatic rotation is free and also ensures zero downtime with no app changes when rotated.

`aws kms enable-key-rotation --key-id <key-id>`

## Define the intended Usage

The current Key created above with the JSON policy allows least-privilege and only allows SSM to access it to either decrypt or encrypt the data, enabling least privilege access. Only the root account can recover it during a lockout.

* `CMK: alias/ssm-<env>`
* `Purpose: Encrypt SSM SecureString parameters`
* `Allowed service: SSM only`
* `Environment: <env>`
* `Blast radius: <env> secrets unavailable if key disabled`


## Migrate Secrets to the Parameter Store.

`aws ssm put-parameter   --name "/<env>/saayam/db/<region>/<DB_Group>"     --value '{
        "HOST": "Value",
        "USERNAME": "Value",
        "PASSWORD": "Value",
        "DATABASE NAME": "Value",
        "PORT": Port_no,
        "SSL": "require"
    }'     --type "SecureString"  --key-id "alias/<key alias>" `


### Values to update: 

*  `--name: env-dev/QA/prod, i.e., a hierarchical naming system should be followed for better readability and usage. For Microservices: use admin/user like {/dev/saayam/db/Virginia/Volunteer/user} `
* `region—Virginia/Ireland.` 
* `DB_Group—name of the team/Group, i.e., Master, Volunteer, etc.`
* `--key-id: alias/<key-alias>`

 Once created, it will ideally look like this: 

<img width="2027" height="67" alt="image" src="https://github.com/user-attachments/assets/5c88728b-5686-49da-a1a8-4eb804eb77b1" />


## Modify/Create Roles to allow Parameter reads and decryption

Once the DB credentials are migrated and after parameter creation, update the below policy with respect to the parameter and KMS key ID `(use the full ARN for the key ID, do not use Alias)`. Once updated, either create a new policy/role or update existing policies to accommodate the permissions.
 
[IAM_Policy.txt](https://github.com/user-attachments/files/24724261/IAM_Policy.txt)






