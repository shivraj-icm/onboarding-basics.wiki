# DevOps Bi-Weekly Newsletter – April 2026

---

##  Key Highlights
- Implemented WAF across backend services (ICM, Bidd, Partner) in UAT, India, and Prod environments
- Auto Scaling enabled for production (ICM, Bullion, Partner, MF), improving scalability and availability
- High Availability (HA) successfully implemented for ICM, Bullion, Partner, MF, and Bidd Backend services
- Migration of public facing infrastructure to Private VPC initiated to enhance overall security
- SSL certificate expiry alerting implemented using Grafana and Prometheus to prevent unexpected downtime
- Netskope Publisher setup completed for secure, controlled infrastructure access
- Session persistence enabled on jump servers using screen for improved operational stability
- OS hardening implemented across critical jump servers (ICM, Bidd, Partner) aligned with CIS benchmarks

---

## Major Work Completed

###  Security & Access

#### WAF Implementation
- Implemented WAF protection for backend URLs across all environments (UAT, India, Production)
- Deployed AWS WAF on backend Application Load Balancers with Layer 7 protection using AWS Core Rule Sets and rate based controls to block OWASP threats, filter malicious traffic, and prevent API abuse while ensuring seamless access for legitimate users.

#### Netskope Setup
- Completed Netskope publisher setup for secure, controlled, and auditable access
- The architecture routes user connections through the Netskope Client to the Publisher, which is integrated with jump servers. Ensuring all SSH sessions are authenticated and securely proxied before reaching target servers.

#### OS Hardening
- Executed OS hardening across jump servers of ICM, Bidd, and Partner environments to align with CIS security benchmarks
- Used OpenSCAP along with the SCAP Security Guide to scan servers for security gaps, generate audit reports, and apply automated fixes helping ensure consistent and secure configurations across all environments.

---

###  Infrastructure & Networking
- Initiated migration of public servers to Private VPC, reducing direct internet exposure and improving network isolation
- Implemented Auto Scaling for production environments across ICM, Bullion, Partner, and MF services, improving availability and scalability

---

###  Monitoring & Reliability
- Deployed SSL certificate expiry alerting system to proactively monitor and prevent certificate-related outages
- Deployed SSL certificate expiry alerting in Grafana integrated with Prometheus to proactively track certificate validity across services. Configured multi-threshold alerts (30, 15, and 7 days) to ensure timely notifications and prevent potential outages due to expired certificates.

---

###  Operational Improvements
- Enabled session persistence using screen
- Enabled screen on jump servers to improve visibility into user activities during SSH sessions, making it easier to track actions performed on servers accessed via jumpservers

---

###  High Availability
- Successfully completed HA setup for ICM, Bullion, Partner, MF, and Bidd Backend services, ensuring improved fault tolerance and service reliability

---

## Change Impact Matrix

| Task                                      | Systems Affected                 | Environments                | Scope |
|-------------------------------------------|----------------------------------|-----------------------------|-------|
| WAF Implementation                        | ICM, Bidd, Partner               | UAT, India, Production      | All backend services |
| Auto Scaling Setup                        | ICM, Bullion, Partner, MF        | Production                  | Service-specific |
| High Availability (HA) Setup              | ICM, Bullion, Partner, MF, Bidd Backend | Production          | Critical services |
| Private VPC Migration                     | All services (in progress)       | UAT, India, Production      | Infrastructure-wide |
| SSL Expiry Alerting                       | All services                     | All environments            | Platform-wide |
| Netskope Publisher Setup                  | All services (via jump servers)  | All environments            | Access layer |
| OS Hardening (Jump Servers)               | ICM, Bidd, Partner               | All environments            | Security layer |
| Screen Enablement (Jump Servers)          | All services (via jump servers)  | All environments            | Access visibility |
| HA Setup (Bidd Frontend - Ongoing)        | Bidd Frontend                    | Production                  | Service-specific |
| Grafana Alerts → Google Chat (Ongoing)    | All services                     | All environments            | Monitoring layer |
| Jenkins Upgrade (Planned)                 | All services                     | CI/CD Pipeline              | Platform-wide |
| Private URL Transition (Planned)          | All services                     | All environments            | Security layer |
| Auto Scaling (Bidd - Planned)             | Bidd                            | Production                  | Service-specific |

---

##  Ongoing Tasks
- High Availability (HA) setup in progress for Bidd Prod Frontend
- Continued migration of services to Private VPC architecture
- Integration of Grafana alerts with Google Chat for real-time infrastructure and application notifications

---

##  Upcoming Tasks
- Jenkins version upgrade to enhance CI/CD performance, security, and maintainability
- Transition of service URLs to private access wherever applicable to strengthen internal security posture
- Auto Scaling setup for Bidd production environment

---

##  Challenges & Considerations
- HA implementation across multiple services requires careful coordination to avoid downtime
- Private VPC migration involves dependency handling and phased execution to ensure stability

---

## Impact Summary
- Strengthened security posture through WAF implementation and OS hardening
- Reduced risk of outages via proactive SSL monitoring
- Improved access control and visibility with Netskope integration
- Enhanced infrastructure reliability through HA initiatives and operational improvements

---

##  Closing Note
The DevOps team continues to focus on improving security, scalability, and reliability across all platforms. Ongoing initiatives aim to build a more resilient and secure infrastructure to support future growth.