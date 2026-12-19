# Hi, I'm HeroTheGreat

**Aspiring Cloud Security Engineer | Self-directed, hands-on training in AWS, Linux, and Terraform**

I'm building toward a Junior Cloud Security Engineer role through a structured program of 12 milestones (the "weeks" mark thresholds of capability, not a fixed calendar), combining Linux administration, networking fundamentals, Infrastructure as Code, and incident diagnostics, documented in public, milestone by milestone.

**9 Terraform-built AWS lab environments across Weeks 6-10**, from EC2 and IAM with MFA enforcement to a VPC with public/private subnets and a NAT Gateway, then a layered Security Group and NACL design that I probed from outside and broke on purpose. I traced each failure with Reachability Analyzer, CloudTrail and small Python scripts.

I don't just complete tutorials. Every milestone includes a queue of deliberately broken systems I have to diagnose, fix, and write up, so the skills are tested under failure, not just demonstrated in a happy path.

---

## What I'm Working With

**Cloud Platforms:** AWS (EC2, S3, IAM, CloudTrail, VPC, NAT Gateway, VPC Peering, NACLs, Security Groups)

**Infrastructure as Code:** Terraform

**Systems & Networking:** Linux (Debian-based) · Bash · SSH hardening · DNS/DHCP/ARP fundamentals · VPC routing · Reachability Analyzer · Cisco Packet Tracer

**Security Fundamentals:** IAM least-privilege and MFA enforcement · CloudTrail log analysis · S3 bucket policy design · Network segmentation (public/private subnets, NACLs, security groups) · Threat modelling · SSH key auth & hardening · Security incident diagnostics · AWS cost estimation and credit-aware budget checks

**In Progress:** Python/boto3 (Security Group audit, CloudTrail investigation and budget-status scripts) · AWS Cloud Practitioner (CLF-C02) and CompTIA Security+ as foundational study

---

## Currently Learning

- Deeper Terraform patterns (parameterized configs; S3 remote state, now set up for Project 03)
- Python/boto3 for automating AWS checks
- **Project 03: Secure VPC + Threat Model** (threat model written; Terraform stack with VPC, NAT, security groups, NACLs and remote state written and plan-validated; apply and break/fix drills next)
- AWS Cloud Practitioner (CLF-C02) material as foundational study

---

## Featured Work

**Project 03 Stack + Cost Visibility (Week 11, in progress):** Combined the Week 9 VPC and the Week 10 security groups into one Terraform stack with encrypted, versioned S3 remote state, and wrote new NACLs designed around the NAT path. Validated with `plan`, not yet applied. Also found that a zero-spend budget with credits included reported no spend while real spend accrued, and wrote a boto3 script that flags credit-hiding budgets and alerts on a threshold. [Stack](https://github.com/olabodedanielogooluwa-collab/cloud-security-portfolio/tree/main/project-03/terraform) · [Week 11 notes](https://github.com/olabodedanielogooluwa-collab/cloud-security-portfolio/tree/main/week-11)

**Security Groups, NACLs + Threat Model (Week 10):** Built a two-tier Security Group design and a custom NACL in Terraform, then tested them from outside. Found that Reachability Analyzer checks one direction at a time: a forward test still said "reachable" while the NACL's reply rule was missing, and only a reverse-path test caught it. Wrote a boto3 script that flags internet-open Security Group rules, used it to catch a deliberate SSH exposure, and investigated CloudTrail for unknown IPs. Turned the findings into a ranked threat model. Biggest finding: not in the firewall rules at all, but a Week 7 server I had forgotten about, public and running for about 110 days, surfaced by an inventory check. [Read the writeup](https://github.com/olabodedanielogooluwa-collab/cloud-security-portfolio/tree/main/week-10) · [Threat model](https://github.com/olabodedanielogooluwa-collab/cloud-security-portfolio/blob/main/project-03/threat-model.md)

**VPC Architecture + Incident Response (Week 9):** Built a VPC from scratch in Terraform with public and private subnets, an Internet Gateway, a NAT Gateway, and separate route tables. Then broke it three ways and traced each failure: a stateless NACL dropping return traffic, a VPC peering route on only one side, and a database deployed into the public subnet. Biggest finding: moving the database to the private subnet closed the exposure before the security group was touched. [Read the writeup](https://github.com/olabodedanielogooluwa-collab/cloud-security-portfolio/tree/main/week-9)

**IAM + CloudTrail (Week 8):** IAM groups, users, and a least-privilege policy managed in Terraform, plus an MFA-enforcement policy and multi-region CloudTrail. Traced an AccessDenied error to the MFA policy instead of the S3 policy using IAM Policy Simulator. [Read the writeup](https://github.com/olabodedanielogooluwa-collab/cloud-security-portfolio/tree/main/week-8)

**EC2 + Terraform Deployment:** Live EC2 instance provisioned end-to-end with Terraform (security group, key pair, and instance wired together), with Apache running and reachable at a public IP. Debugged real provisioning failures along the way: provider version mismatches, Free Tier instance-type changes, duplicate resource conflicts.

**S3 Bucket Security Project:** S3 bucket built with ownership controls and an account-restricted bucket policy. Includes a documented incident where a 403 error was traced to Public Access Block settings and confirmed as correct, expected behavior via an authenticated access test: not just "fixed," understood.

**Incident Queue:** Each milestone includes 2-3 deliberately broken systems (file permission failures, runaway processes, service outages, misconfigured IAM and networking) diagnosed and documented from first principles.

---

## How I Work

I document everything as I go: runbooks with what broke, how I diagnosed it, and what I'd do differently. The goal isn't to look finished; it's to make the reasoning visible.

I use Claude (Anthropic) as a study partner: it explains concepts, drafts code and reviews my work. I predict the result before running anything, run every command on my own AWS account, explain why it behaved that way, and make my own edits. The decisions, debugging, verification and write-ups are mine.

---

## Open to

Junior Cloud Security Engineer roles · Cloud Support · DevOps-adjacent security work

📍 Nigeria 🐦 Writing on X: [@iam_HeroTGreat](https://x.com/iam_HeroTGreat)
