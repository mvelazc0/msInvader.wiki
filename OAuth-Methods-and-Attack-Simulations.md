## Understanding OAuth Methods and Attack Simulations

Multiple scenarios exist in which attackers may execute post-exploitation activities against Microsoft 365 and Azure. To effectively simulate these different scenarios, msInvader leverages various OAuth flows to obtain tokens, each representing distinct attack vectors and compromise scenarios.

### Resource Owner Password Credentials (ROPC) Flow

This OAuth flow allows msInvader to simulate scenarios where a user's credentials have been compromised through phishing, password spraying, or other credential harvesting methods. The ROPC flow is not compatible with users who have Multi-Factor Authentication (MFA) enabled, highlighting the flow's specific application to scenarios without MFA protections.

**Attack Scenarios Simulated**:
- Credential stuffing attacks using compromised passwords
- Post-phishing exploitation with harvested credentials
- Internal threat scenarios with legitimate user credentials
- Attacks targeting accounts without MFA protection

**Implementation Details**:
- Uses well-known Microsoft Office client ID for realistic simulation
- Supports both M365 and Azure resource access
- Automatically handles scope-specific token acquisition

### Device Authorization Authentication

msInvader utilizes the Device Authorization flow to simulate attacks targeting users with Multi-Factor Authentication (MFA) enabled, including scenarios like adversary-in-the-middle attacks, consent phishing, or token theft. This flow is particularly effective in mimicking sophisticated attack techniques that bypass or exploit MFA protections through social engineering.

**Attack Scenarios Simulated**:
- Consent phishing attacks bypassing MFA
- Device-based social engineering attacks
- Token theft scenarios in MFA-enabled environments
- Adversary-in-the-middle attacks exploiting user trust

**Implementation Details**:
- Interactive authentication with user code generation
- Automatic polling for authentication completion
- Supports complex attack chains requiring user interaction
- Realistic simulation of consent-based attacks

### Client Credentials Flow

msInvader leverages the Client Credentials flow to simulate scenarios where attackers have compromised application registration credentials within Entra ID that possess permissions over Microsoft 365 and Azure resources. This flow facilitates the emulation of attacks exploiting application-level access, demonstrating how attackers could leverage such credentials for malicious purposes within the environment.

**Attack Scenarios Simulated**:
- Compromised service principal credentials
- Application secret theft and abuse
- Privilege escalation through application permissions
- Cross-tenant attacks using multi-tenant applications
- Supply chain attacks targeting application credentials

**Implementation Details**:
- Supports custom application registrations and service principals
- Enables high-privilege operations without user interaction
- Facilitates Azure infrastructure attacks through ARM API access
- Supports Key Vault access through application-level permissions