# Objective
The goal of this implementation is to enhance the security of all user logins, including social and federated logins such as Google or Amazon—by detecting suspicious activity and mitigating risk in real time. The aim of this project is to: 

* Identify unusual behavior.
* Block or challenge high-risk login attempts before issuing JWT tokens.
* Enforce additional verification using TOTP/MFA where necessary.

# Initial Design Overview

To achieve these objectives, we utilize AWS Cognito’s CUSTOM_AUTH flow combined with its Advanced Security Features and Lambda triggers. The system evaluates each login request in multiple phases, accessing context data such as IP address, geolocation, device information, and risk scores for federated logins.

Based on this information, the system can make programmatic decisions to approve logins, challenge users with additional verification, or block access entirely. This approach gives us full control over the authentication proces.

# Authentication Flow

## Phase 1: Pre-Authentication / Login Initiation

During this phase, the **DefineAuthChallenge** and **CreateAuthChallenge **Lambdas are triggered to determine the authentication path for each login attempt.

### Key actions:

* Retrieving context data: IP address, geographic location (city, region, country, timezone), device details, and Cognito risk signals.

* Running initial fraud checks such as impossible travel detection, TOR/VPN usage, and compromised credential detection.

### Outcomes:

* If fraud is detected, the login is blocked and no tokens are issued.

* If no risk is identified, the process moves to the Challenge Generation phase.

## Phase 2: Challenge Generation

Next, the **CreateAuthChallenge** Lambda triggers additional verification for users flagged as high-risk but not completely blocked.

### Key actions :

* Initiating TOTP or MFA challenges using SMS or authenticator apps.

* Optionally customizing challenge messages based on device or IP history.

### Outcomes:

* Users must successfully complete the challenge to proceed.

* Failed challenges prevent JWT token issuance, ensuring only legitimate users gain access.

## Phase 3: Authentication Verification

In this final phase, the VerifyAuthChallengeResponse Lambda validates the user’s response to the MFA/TOTP challenge.

### Key actions:

* Confirming the user’s challenge response.

* Updating the user’s login history with IP, geolocation, and device details.

* Logging events for audit and security audits.

### Outcomes:

* Successful verification allows token issuance and login completion.

* Failed verification blocks access.

# Design Considerations

* Even after authentication via external IdPs, custom auth allows us to enforce risk checks and control token issuance.

* **Logging**: Using Cognito Advanced Security and CloudWatch, every phase can be logged for auditing and future analysis.

* **Cost Efficiency**: Advanced security features cost $0.015 per MAU, ensuring the process is not cost intensive.

* High-risk users may encounter additional MFA prompts or informative failure messages. 

```mermaid

flowchart TD
    A[User Login Attempt] --> B{Pre-Authentication / Login Initiation}
    
    B --> C[Retrieve contextData: IP, Geo, Device, Risk Signals]
    C --> D[Run Initial Fraud Checks: Impossible Travel, TOR/VPN, Compromised Credentials]
    
    D --> E{Fraud Detected?}
    E -->|Yes| F[Block Login → event.response.issueTokens=false, failAuthentication=true]
    E -->|No| G[Proceed to Challenge Generation]
    
    G --> H{High-Risk User?}
    H -->|Yes| I[Trigger MFA/TOTP Challenge → CreateAuthChallenge Lambda]
    H -->|No| J[Allow Login → Issue JWT Tokens]
    
    I --> K[User Responds to Challenge → VerifyAuthChallengeResponse Lambda]
    K --> L{Challenge Success?}
    L -->|Yes| J
    L -->|No| F

    F --> M[Log Event for Audit & Security Analytics]
    J --> M
'''