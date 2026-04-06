# Project 4: Entra ID Conditional Access Policy

## Overview
Created and tested Conditional Access policies in Microsoft Entra ID that enforce access decisions based on user location, device compliance, and MFA status. Designed policies that block or allow login based on configurable risk signals — applying Zero Trust principles in a hands-on environment.

**Why it matters:** Conditional Access is one of the most in-demand IAM skills right now. Zero Trust is the standard — and this lab proves you can implement it, not just describe it.

---

## Tools & Technologies
- Microsoft Entra ID (P1/P2 trial or developer tenant)
- Conditional Access Policy Engine
- Named Locations
- MFA (Microsoft Authenticator)
- Device compliance signals

---

## What I Built

### Policy 1: Block Access by Location
- Configured Named Locations to define trusted vs. untrusted IP ranges
- Created a Conditional Access policy to block login attempts originating from outside trusted locations
- Tested by simulating access from an excluded IP range and confirmed block behavior

### Policy 2: Require MFA for All Users
- Built a baseline policy requiring MFA for all users on all applications
- Excluded break-glass emergency accounts from the policy scope
- Tested MFA prompt enforcement across different login scenarios

### Policy 3: Require Compliant Device
- Created a policy requiring device compliance for access to sensitive applications
- Tested access from a non-compliant device and confirmed the block
- Reviewed the Entra ID sign-in logs to validate policy enforcement and understand the decision trail

### Sign-In Log Analysis
- Reviewed Entra ID sign-in logs after each test
- Identified which policy triggered, what condition was evaluated, and what the outcome was
- Used this to understand how policy layering and precedence works in production environments

---

## Key Concepts Practiced
- Zero Trust access model (never trust, always verify)
- Risk-based access control using location, device, and MFA signals
- Policy scoping: users, applications, conditions, and grant controls
- Break-glass account exclusions
- Sign-in log analysis and policy troubleshooting
