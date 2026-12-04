
# AWS VPC Peering Architecture

This diagram represents the AWS infrastructure created for the EWB VPC Peering project in the Mumbai region (ap-south-1).

```mermaid
flowchart TD
    Internet((Internet))
    IGW["Internet Gateway<br/>ewb-igw-a"]

    Internet --> IGW

    subgraph VPC_A["VPC A - ewb-vpc-a<br/>10.10.0.0/16"]
        direction TB

        subgraph PUBLIC["Public Subnet - ewb-a-public<br/>10.10.1.0/24"]
            Bastion["Bastion Host<br/>10.10.1.10<br/>Public IP: 52.66.200.7"]
        end

        subgraph PRIVATE_A["Private Subnet - ewb-a-private<br/>10.10.2.0/24"]
            AppA["Application A<br/>ewb-app-a<br/>10.10.2.10"]
        end
    end

    subgraph VPC_B["VPC B - ewb-vpc-b<br/>10.20.0.0/16"]
        subgraph PRIVATE_B["Private Subnet - ewb-b-private<br/>10.20.1.0/24"]
            AppB["Application B<br/>ewb-app-b<br/>10.20.1.10"]
        end
    end

    IGW --> Bastion

    Bastion -.->|"SSH via Bastion"| AppA
    Bastion -.->|"SSH via Bastion"| AppB

    AppA <-->|"VPC Peering<br/>ewb-a-b-peer<br/>Private Connectivity"| AppB
```

## Network Configuration

| Component | CIDR / IP |
|---|---|
| VPC A | 10.10.0.0/16 |
| VPC B | 10.20.0.0/16 |
| Public Subnet A | 10.10.1.0/24 |
| Private Subnet A | 10.10.2.0/24 |
| Private Subnet B | 10.20.1.0/24 |
| Bastion | 10.10.1.10 |
| App-A | 10.10.2.10 |
| App-B | 10.20.1.10 |

## Connectivity

- VPC A and VPC B are connected using VPC Peering.
- App-A communicates with App-B through private IP addresses.
- Bastion Host provides SSH access to the private instances.
- App-A to App-B ping was successfully tested with 0% packet loss.

