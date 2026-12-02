# aws-vpc-peering-project
AWS VPC Peering implementation demonstration private communication between two VPCs using EC2, route tables, security groups and a Bastion Host.
# AWS VPC Peering – Private Network Communication

## Project Overview

This project demonstrates the implementation of AWS VPC Peering to establish private network connectivity between two independent Amazon Virtual Private Clouds (VPCs).

The infrastructure includes two VPCs, EC2 instances deployed across public and private subnets, route table configurations, security groups, and a Bastion Host for secure administrative access.

The primary objective is to enable communication between resources in different VPCs using their private IP addresses through a VPC Peering connection.

## Architecture

<!-- Add your architecture diagram here -->

![AWS VPC Peering Architecture](architecture/vpc-peering-diagram.png)

## AWS Services Used

- Amazon VPC
- VPC Peering
- Amazon EC2
- Route Tables
- Security Groups
- Internet Gateway
- AWS Key Pairs

## Network Configuration

| Resource | Configuration |
|---|---|
| AWS Region | ap-southeast-2 (Sydney) |
| VPC A | 10.10.0.0/16 |
| VPC B | 10.20.0.0/16 |
| Public Subnet A | 10.10.1.0/24 |
| Private Subnet A | 10.10.2.0/24 |
| Private Subnet B | 10.20.1.0/24 |

## Infrastructure Components

### VPC A
- Public subnet hosting the Bastion Host.
- Private subnet hosting App-A.
- Route table configured for communication with VPC B.

### VPC B
- Private subnet hosting App-B.
- Route table configured to communicate with VPC A through VPC Peering.

### Bastion Host
- Deployed in the public subnet.
- Provides an SSH entry point for accessing private EC2 instances.

## Implementation Steps

1. Created two VPCs with non-overlapping CIDR blocks.
2. Configured public and private subnets.
3. Launched EC2 instances in the respective subnets.
4. Created and accepted a VPC Peering connection.
5. Updated route tables to direct traffic between VPCs.
6. Configured security groups to allow required communication.
7. Verified connectivity using private IP addresses.

## Connectivity Testing

Document the actual connectivity tests performed between App-A and App-B here.

Include the commands used and screenshots showing the results.

## Screenshots

Implementation screenshots are available in the `screenshots/` directory.

## Key Learnings

- AWS VPC networking fundamentals.
- CIDR addressing and subnet configuration.
- VPC Peering implementation.
- Route table configuration and traffic routing.
- Security Group configuration.
- Bastion Host architecture and SSH access.
- Private communication between EC2 instances.

## Author

**Santanu Ghosh**

GitHub: [santanu0529](https://github.com/santanu0529)

---

If you found this project useful, feel free to explore the repository.
