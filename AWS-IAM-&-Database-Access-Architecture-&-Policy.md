# **Purpose**
This document defines how database credentials and AWS permissions are managed using IAM roles, IAM groups, and AWS Systems Manager Parameter Store, without using SSO or RDS IAM Authentication. The goal is to enforce least privilege and secure secret handling for access to resources for the microservices teams.

# **High-Level Design**
* Database credentials are stored securely in AWS SSM Parameter Store as **SecureStrings**.
* Microservices inside AWS use IAM roles to access resources.
* Developers who require AWS resource access would assume roles through STS:AssumeRole and IAM groups.
* Permissions are divided into **RW for users** and **RWD for admins**.

# **Users and Permission**

The users and permissions are split into 2 categories as listed below:

| Role | Permissions |
| --------------- | --------------- | 
| \<env>_user | INSERT, SELECT, UPDATE (RW+) | 
| \<env>_admin | DELETE, INSERT, SELECT, TRIGGER, UPDATE (RW+) | 

**P.S : env - dev | QA | staging | Prod**


# **IAM Permissions Architecture:**

## **IAM Roles:**

The roles define the actual permission levels, which directly connect the resources that the microservices team needs, e.g S3. Each microservice will have 2 roles:

* **svc_\<env>_\<microservice_group>_rw_user**
* **svc_\<env>_\<microservice_group>_rwd_admin**

The roles will contain:

* **Access to SSM parameters**
* **Access to AWS services (S3, Lambda, etc.)**

## **IAM Groups**

Development for various applications and business functionalities is still in progress, which requires developers to write and test their code on local machines using Postman and other tools. This requires them to access resources outside the AWS perimeter, which requires additional security controls. 

Similarly, 2 IAM groups will be created with the necessary permissions to assume the corresponding roles mentioned above. It is to be noted that IAM Groups do not grant resource access but only allow users to assume roles, which will give them least-privilege access.

Users will be added to the user groups with access keys created so that they can assume the roles.

## **Trust Policies**

Trust policies will be attached to the roles for each microservice, and only specific/corresponding groups and microservices can assume them. This is to explicitly define who can assume the roles.

#  **Access Flow**

##  **IAM Role - Internal AWS Access**

```mermaid
graph TD;
    **Service**-->**IAM-Role** ;
    **IAM-Role**-->**SSM-Parameter-Store**;
    **IAM-Role**--> **AWS-Resource-Access**
    **SSM-Parameter-Store**-->**Database**;
    
```

##  **IAM User Groups—External Access**

```mermaid
graph TD;
    **IAM-User**-->**IAM-Group** ;
    **IAM-Group**-->**sts:AssumeRole**;
    **sts:AssumeRole**-->**Temporary-Credentials**;
    **Temporary-Credentials** --> **AWS-Resources**;
    **Temporary-Credentials** --> **SSM-Parameter-Store**;
    **SSM-Parameter-Store**-->**Database**; 
```

# **Risk Management Controls**

| Credential | Risk Control |
| --------------- | --------------- | 
| DB Static Password | Rotated every 90 days |
| DB Static Password | Encrypted at Rest in SSM Parameter store |
| IAM Access Keys |  Rotated every 90 days |
| External Tool Access | Short lived credentials |

# **Risk Acceptance**

This approach is considered secure and acceptable given current constraints. Migration to AWS SSO and RDS IAM Authentication may be evaluated in the future in a QA environment.

# **Potential Future Improvements/Features**

* Integrating an audit/monitoring flow with CloudTrail and CloudWatch is an important step going forward and must be implemented when migrated to QA.
* RDS IAM Auth has to replace static passwords to move to a more secure environment.








