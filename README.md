# Microsoft Entra ID: Building and Verifying a Non-Interactive Workload Identity

## Project Overview
This project focused on the architectural provisioning, security scoping, and programmatic validation of a non-human **Workload Identity** designed to operate as an autonomous background daemon service (`Graph-Daemon-Service`). The primary objective was to configure a fully non-interactive identity that can securely authenticate and query directory telemetry from the Microsoft Graph API without human intervention.

The deployment was executed through the Microsoft Entra admin center UI and validated live via native PowerShell.

---

## Technical Workflow & Steps Taken

### Step 1: Application Registration (The Blueprint)
* Initialized a new **Application Registration** scoped strictly as **Single Tenant** (`Accounts in this organizational directory only`). 
* Omitted the Redirect URI parameter entirely. Because a background daemon uses a direct headless token exchange, it has no interactive user browser context to redirect.

### Step 2: Credential Generation (The Client Secret)
* Provisioned a cryptographic **Client Secret** with a 6-month expiration policy to serve as the application's non-interactive password.
* Extracted the raw, plaintext **Value** string immediately upon generation, satisfying the administrative requirement to capture the credential before Microsoft Entra ID permanently masks it behind one-time database hashing.

### Step 3: Scoping Graph API Permissions
* Navigated the Microsoft Graph API repository and selected **Application Permissions** to ensure the identity executes calls under its own autonomous authority.
* Assigned the high-privilege **`User.Read.All`** permission scope, granting the application's underlying Service Principal the rights to view full profile configurations across the directory.

### Step 4: Bypassing the Admin Consent Gate
* Evaluated the initial restricted "Pending" state of the identity, identifying that high-privilege application scopes are hard-gated by the directory.
* Executed a tenant-wide **Grant Admin Consent** action, converting the application's permission state from a warning restriction to an active green-checkmark state.

### Step 5: Programmatic Verification & Token Retrieval
* Opened a PowerShell terminal session to execute a live validation test using the OAuth 2.0 **Client Credentials Grant** flow.
* Programmatically targeted the tenant token endpoint, passing the `client_id` (Application ID) and `client_secret` (Value string) to obtain an encrypted JSON Web Token (JWT) **Access Token (AT)**.
* Attached the token to an HTTP Authorization Header and successfully queried the Microsoft Graph user endpoint (`https://graph.microsoft.com/v1.0/users`), successfully streaming back tenant account data with zero interactive prompt friction.

---

## Technical Lessons Learned

### 1. The Core Duality of App Registrations
Registering an application in the portal creates two distinct objects:
* **Application Registration:** The global definition and structural blueprint of the identity (tracked via the Application/Client ID).
* **Enterprise Application (Service Principal):** The local instance of that identity instantiated inside the local tenant database, which acts as the actual security principal holding the keys and permission assignments.

### 2. UI Friendly Names vs. Code Protocols
A critical semantic gap exists between portal administration and backend engineering. The portal displays friendly labels like *Directory ID* and *Value*, whereas the standardized OAuth 2.0 protocol requires the backend code to explicitly map those exact parameters to `tenantId`, `client_id`, and `client_secret` inside string variables to successfully pull directory tokens.
