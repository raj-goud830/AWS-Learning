# AWS VPC – Virtual Private Cloud 🌐

## 1. What is Amazon VPC?

Amazon VPC (Virtual Private Cloud) is an AWS networking service that allows you to create a logically isolated virtual network within the AWS Cloud.

It gives you control over IP address ranges, subnets, routing, and network security.

**In simple words:** VPC is your own private network in AWS where you can launch and manage resources such as EC2 instances.

## 2. Important VPC Components

| Component | Description |
|---|---|
| VPC | A logically isolated virtual network in AWS |
| CIDR Block | Defines the IP address range of a VPC or subnet |
| Subnet | Divides a VPC into smaller network segments |
| Internet Gateway (IGW) | Allows communication between a VPC and the internet |
| Route Table | Controls where network traffic is directed |
| NAT Gateway | Allows resources in private subnets to access the internet without allowing unsolicited inbound internet connections |
| Security Group | Controls inbound and outbound traffic at the resource level |
| Network ACL (NACL) | Controls inbound and outbound traffic at the subnet level |

## 3. Types of Subnets

**1. Public Subnet**

A public subnet has a route to an Internet Gateway through its route table.

Example: Web servers that need to receive internet traffic.

**2. Private Subnet**

A private subnet does not have a direct route to an Internet Gateway.

Example: Application servers and databases that should not be directly accessible from the internet.

## 4. How VPC Works

Imagine you are hosting a web application on AWS.

- Create a VPC with an IP address range.
- Create public and private subnets.
- Attach an Internet Gateway to the VPC.
- Configure route tables.
- Deploy a web server in a public subnet.
- Deploy application or database servers in private subnets.
- Configure Security Groups to control network access.

This architecture helps separate internet-facing resources from internal resources.

## 5. Benefits of Amazon VPC

- **Network Isolation:** Create logically isolated cloud networks.
- **Security:** Control traffic using Security Groups and Network ACLs.
- **Customization:** Configure IP ranges and subnets.
- **Connectivity:** Connect to the internet and other networks.
- **Scalability:** Build network infrastructure for growing applications.

## 6. Practical Learning Checklist

- [ ] Understand VPC and CIDR blocks.
- [ ] Create a custom VPC.
- [ ] Create public and private subnets.
- [ ] Configure an Internet Gateway.
- [ ] Configure route tables.
- [ ] Explore NAT Gateway.
- [ ] Configure Security Groups.
- [ ] Understand Network ACLs.
- [ ] Launch EC2 instances inside your VPC.
- [ ] Test connectivity between subnets.

## 7. Useful Resources

- [Amazon VPC Official Website](https://aws.amazon.com/vpc/)
- [Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/)
- [AWS VPC Networking](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)

---

**Learning AWS one service at a time! 🚀**

#AWS #VPC #Networking #CloudComputing #DevOps