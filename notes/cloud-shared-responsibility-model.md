# Cloud Shared-Responsibility Model

## Core Idea
Cloud security is shared. The provider secures the infrastructure that runs the service; the customer secures the data, identities, access, and configuration they control within it.

## Provider Responsibilities (typical)
- Physical data centres and hardware
- Underlying virtualisation and network infrastructure
- Availability and resilience of the platform itself

## Customer Responsibilities (typical)
- Data classification and protection
- User accounts, passwords, and multi-factor authentication
- Access permissions and least-privilege configuration
- Application and workload configuration
- Monitoring logs and reviewing settings regularly

## Service Model Matters
- IaaS: customer manages operating systems, applications, and more configuration.
- PaaS: provider manages more of the platform; customer still owns data and access.
- SaaS: provider manages the application; customer still owns accounts, data, and sharing settings.

## Practical Checklist
- [ ] List every cloud service in use
- [ ] Document which controls the provider owns vs. which you own
- [ ] Enable MFA on all cloud accounts
- [ ] Apply least-privilege access and review permissions regularly
- [ ] Check storage and sharing settings for unintended public access
- [ ] Enable logging and review alerts
- [ ] Back up critical data and test restoration

## Key Takeaway
A secure cloud platform cannot fix insecure customer configuration. Knowing exactly where provider responsibility ends and yours begins is the first step to safer cloud use.
