# Cloud Computing - Lab 4: Amazon VPC (Public & Private Subnets)

- **Student ID**: e20220671
- **Course**: Cloud Computing

---

## 1. VPC & Internet Gateway Configuration

### 1.1 Virtual Private Cloud (VPC)
Created custom VPC `lab4-vpc` (`vpc-078b2541157b050d2`) with IPv4 CIDR block `10.0.0.0/24` and DNS resolution enabled.

![VPC Configuration](images/01-vpc.png)

### 1.2 Internet Gateway (IGW)
Created Internet Gateway `lab4-internet-gateway` (`igw-0901f42e34b682e0c`) and attached it to `lab4-vpc` (`vpc-078b2541157b050d2`).

![Internet Gateway](images/02-internet-gateway.png)

---

## 2. Public Subnet & Public EC2 Instance

### 2.1 Public Subnet
Created public subnet `lab4-public-subnet` (`subnet-06657980210703aa7`) inside `lab4-vpc` with IPv4 CIDR block `10.0.0.0/25`.

![Public Subnet](images/03-public-subnet.png)

### 2.2 Public Route Table
Configured the main route table (`rtb-066a911608fe79a79`), explicitly associated it with `lab4-public-subnet` (`subnet-06657980210703aa7`), and added a default route (`0.0.0.0/0`) targeting the Internet Gateway (`igw-0901f42e34b682e0c`):
- `10.0.0.0/24` → `local`
- `0.0.0.0/0` → `igw-0901f42e34b682e0c`

![Public Route Table](images/04-public-route-table.png)

### 2.3 Public EC2 Instance
Launched EC2 instance `lab4-ec2-01` (`i-0c9e98a29185de4ef`, `t2.micro`) in `lab4-public-subnet` with IAM role `LabRole`:
- **Public IPv4**: `44.203.231.152`
- **Private IPv4**: `10.0.0.94` (`ip-10-0-0-94.ec2.internal`)

![Public EC2 Instance](images/05-ec2-public.png)

### 2.4 Testing Public Instance Connectivity
Tested connectivity on `lab4-ec2-01` (`i-0c9e98a29185de4ef`) using AWS Systems Manager **Run Command** (`5cb2bf1d-f3fe-43f1-800f-41083a490f6d`).

![Test Public Instance](images/06-test-public.png)

---

## 3. Private Subnet, NAT Gateway & Private EC2 Instance

### 3.1 Private Subnet
Created private subnet `lab4-private-subnet` (`subnet-09f2c004109875f25`) inside `lab4-vpc` with IPv4 CIDR block `10.0.0.128/25`.

![Private Subnet](images/07-private-subnet.png)

### 3.2 NAT Gateway
Provisioned public NAT Gateway `lab4-nat-gateway` (`nat-04aacff76b499e7e8`) inside `lab4-public-subnet` (`subnet-06657980210703aa7`, primary private IP `10.0.0.46`) with an Elastic IP.

![NAT Gateway](images/08-nat-gateway.png)

### 3.3 Private Route Table
Created custom route table `lab4-custom-route-table` (`rtb-0d18c377d30f1ec06`), explicitly associated it with `lab4-private-subnet` (`subnet-09f2c004109875f25`), and routed outbound internet traffic (`0.0.0.0/0`) to the NAT Gateway (`nat-04aacff76b499e7e8`):
- `10.0.0.0/24` → `local`
- `0.0.0.0/0` → `nat-04aacff76b499e7e8`

![Private Route Table](images/09-private-route-table.png)

### 3.4 Private EC2 Instance
Launched EC2 instance `lab4-ec2-02` (`i-069938199a5f8445f`, `t2.micro`) inside `lab4-private-subnet` with IAM role `LabRole`:
- **Public IPv4**: None (Private subnet)
- **Private IPv4**: `10.0.0.191` (`ip-10-0-0-191.ec2.internal`)

![Private EC2 Instance](images/10-ec2-private.png)

### 3.5 Testing Private Instance Connectivity
Verified outbound connectivity on `lab4-ec2-02` (`i-069938199a5f8445f`) via the NAT Gateway using AWS Systems Manager **Run Command** (`82d71e20-23f1-4111-8a0d-70a17cbd2bcd`).

![Test Private Instance](images/11-test-private.png)
