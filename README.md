# AWS VPC Peering Project – EWB Courses Internship

## Project Overview
This project demonstrates private connectivity between two Amazon Virtual Private Clouds (VPCs) using AWS VPC Peering.

**Cloud Provider:** Amazon Web Services (AWS)  
**Region:** Asia Pacific (Mumbai) – ap-south-1  
**Project:** EWB VPC Peering  
**Student:** Aishwarya  
**Batch:** B.Tech CSE, 2025–2029

## Architecture

Two VPCs were configured with non-overlapping CIDR blocks:

| Resource | Name | CIDR / Private IP |
|---|---|---|
| VPC A | ewb-vpc-a | 10.10.0.0/16 |
| Public Subnet A | ewb-a-public | 10.10.1.0/24 |
| Private Subnet A | ewb-a-private | 10.10.2.0/24 |
| VPC B | ewb-vpc-b | 10.20.0.0/16 |
| Private Subnet B | ewb-b-private | 10.20.1.0/24 |
| Bastion Host | ewb-bastion | 10.10.1.10 |
| Application A | ewb-app-a | 10.10.2.10 |
| Application B | ewb-app-b | 10.20.1.10 |

## AWS Resources
- Two VPCs with non-overlapping CIDR blocks.
- Public and private subnets.
- Internet Gateway attached to VPC A.
- Three route tables with appropriate routes.
- VPC Peering connection: ewb-a-b-peer.
- Security groups for the Bastion and application instances.
- Three EC2 instances running Amazon Linux 2023.

## Routing Configuration

| Route Table | Destination | Target |
|---|---|---|
| ewb-rt-a-public | 0.0.0.0/0 | Internet Gateway |
| ewb-rt-a-public | 10.20.0.0/16 | VPC Peering |
| ewb-rt-a-private | 10.20.0.0/16 | VPC Peering |
| ewb-rt-b-private | 10.10.0.0/16 | VPC Peering |

Local VPC routes are automatically maintained by AWS.

## Connectivity Testing

**Successfully demonstrated:**
- VPC Peering connection reached Active status.
- App-A successfully pinged App-B using its private IP address.
- Four ICMP packets were transmitted and received with 0% packet loss.
- SSH access to App-A and App-B through the Bastion Host was established.
- Application instances had no public IPv4 addresses.

**Additional validation not completed:**
- Baseline ping failure before peering.
- Reverse ping from App-B to App-A.
- Controlled ICMP failure and recovery test.

These tests were not performed and are not claimed as completed.

## Evidence

Screenshots of the AWS configuration and successful connectivity tests are available in the `evidence` folder.

## Cleanup

All three EC2 instances were terminated after testing. No EBS volumes, NAT Gateways or Elastic IP addresses were left in the account at the time of cleanup.

## Learning Outcomes
- Understanding VPCs, CIDR blocks and subnetting.
- Configuring route tables and Internet Gateways.
- Establishing VPC Peering.
- Configuring security groups.
- Understanding Bastion Host access.
- Testing private network connectivity between VPCs.

---

**Project completed as part of the EWB Courses AWS Internship.**
