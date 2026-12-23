# Rebuilding TechHealth's AWS Environment as Code (AWS CDK, TypeScript)

I build cloud infrastructure as code and in this project, I'll demonstrate how to move a manually built AWS setup into code, so it can be built, checked, and torn down with a few commands.

## Problem

TechHealth Inc. built its patient portal by hand, over 5 years ago, in the AWS console, with no record of how it was set up. I rebuilt it as Infrastructure as Code (IaC) with the AWS Cloud Development Kit (CDK), allowing for the infrastructure to be built and destroyed on demand.

TechHealth Inc.'s current AWS environment:

- Lack of version control and auditability for infrastructure changes.
- High probability of human error during environment replication or recovery.
- Insecure network posture with public-facing database assets and inadequate segmentation.
- Stale documentation that fails to reflect the current state of production resources.

## Scope

This project builds the new infrastructure: the network, servers, databases, and firewalls. It does not move any data or application into it. The databases are empty and nothing runs on the EC2 servers. Moving the data is the next stage of a full migration.

## What I built

![Architecture diagram](screenshots/client-brief-architecture-diagram.png)

- 1 VPC (Virtual Private Cloud, my own private network in AWS) in us-west-1, with 2 Availability Zones (separate data centers)
- 4 subnets: 1 public and 1 private in each Availability Zone
- 2 EC2 instances (virtual servers), t3.micro, one in each public subnet
- 2 RDS instances (managed MySQL databases), db.t3.micro, one in each private subnet
- Security groups (virtual firewalls) for the servers and the databases
- An IAM role (Identity and Access Management, what the servers are allowed to do in AWS) for the EC2 instances
- No NAT Gateways, per the clients brief to keep cost down

## Decisions I made

- **No NAT Gateways.** The brief requested to keep cost down. Therefore, I constructed the private subnets to have no route to the internet. The databases don't need it, and a NAT Gateway costs money every hour.
- **Security groups, not NACLs.** The database group allows MySQL (port 3306) only from the server group. Nothing else can reach it.
- **SSH only from my IP.** Port 22 is open only to my own IP address. The IP is not in the code. It is read from an environment variable called `MY_IP`, so it never reaches GitHub.
- **Two of each, one per Availability Zone.** Each EC2 and RDS pair is pinned to its own AZ. These are two separate databases, not a failover setup.
- **Secrets Manager for the database password.** CDK generated the password, so it is never written in my code.
- **Key pair created in the console.** The `.pem` private key lives in `~/.ssh` outside the repo, and `*.pem` is in `.gitignore`.
- **`cdk.out` is gitignored.** The generated templates contain account details.
- **SSH instead of Session Manager.** I followed the project plan and connected with SSH and a key pair. The EC2 role also includes Session Manager access, so that option is available too.

## What broke and how I fixed it

**1. `cdk init` failed in a non-empty folder.**
- How I found it: the error said the folder must be empty.
- Fix: When I created the repo in GitHub I opted for automatic generation of a README.md file. Since cdk init creates its own readme file this created a problem, I temporarily moved the files outside of the folder and performed the command successfully. 

![cdk init error](screenshots/03-cdk-init-error-non-empty-folder.png)

**2. `cdk synth` couldn't find subnets.**
- How I found it: the error mentioned `s-notfound`.
- Fix: the stack didn't know which account and region it was for. I turned on `env` in the `bin/` file so CDK could look up the real Availability Zones.

**3. The database subnet group only covered one Availability Zone.**
- How I found it: reading the synthesized template, each group listed only 1 subnet. RDS needs at least 2 AZs.
- Fix: I removed the AZ filter from `vpcSubnets` and used the `availabilityZone` setting on each database to pin it instead.

**4. `cdk deploy` failed and rolled back.**
- How I found it: the CloudFormation events showed `Not authorized for images` on the second EC2 instance.
- Cause: `latestAmazonLinux()` picks Amazon Linux 1, which has been retired.
- Fix: switched both instances to `latestAmazonLinux2023()`. I checked it with `cdk diff` first, then the deploy worked.

**5. `ERROR 1045 Access denied` when connecting with MySQL.**
- How I found it: the error appeared twice, even though the network path was fine.
- Cause: the password was pasted wrong. Getting an auth error instead of a timeout showed the network and security groups were working. Since pasting the password doesn't show on the monitor I accidently pasted it twice. 
- Fix: copied the password once, cleanly, from Secrets Manager.

## Result

- `cdk deploy` created the whole stack (about 9 minutes).
- I connected over SSH to an EC2 instance, then to the RDS database in the same Availability Zone from there, and ran `SHOW DATABASES;`. I installed a MySQL client on the EC2 server
- `cdk destroy` removed everything, and I confirmed in the console that only the CDKToolkit stack was left.

### How this fixes the original problems

- **No version control or auditability:** the whole environment is TypeScript in a Git repo, so every change is a commit. `cdk diff` shows what will change before anything is deployed.
- **Human error when replicating or recovering:** one command (`cdk deploy`) builds the whole stack and one command (`cdk destroy`) removes it. I deployed it, fixed a failed deploy, redeployed, and destroyed it in one evening.
- **Insecure network:** the databases sit in private subnets with no route to the internet. Only the EC2 security group can reach them on port 3306, and SSH is limited to my IP.
- **Stale documentation:** the code is the documentation. The stack file always matches what gets deployed.

### Proof, step by step

**1. Bootstrap and deploy.** `cdk bootstrap` prepared my account for CDK. `cdk deploy` then showed me what it would create and asked for approval.

![cdk bootstrap](screenshots/05-cdk-bootstrap.png)
![cdk deploy approval](screenshots/07-cdk-deploy-approval.png)
![cdk deploy success](screenshots/10-cdk-deploy-success.png)

**2. What got built.** Two EC2 instances running, one per Availability Zone, and four subnets across two zones.

![EC2 instances running](screenshots/11-ec2-instances.png)
![VPC subnets](screenshots/12-vpc-subnets.png)
![Subnets and their Availability Zones](screenshots/13-vpc-subnets-azs.png)

**3. Security groups.** The EC2 group accepts web traffic and SSH from my IP only. The database group accepts MySQL (port 3306) only from the EC2 group.

![EC2 security group inbound rules](screenshots/15-ec2-security-group-inbound.png)
![RDS security group inbound rules](screenshots/16-rds-security-group-inbound.png)

**4. EC2 to RDS connection.** I connected to the EC2 instance over SSH, installed a MySQL client on it, then connected to the database in the same Availability Zone and ran `SHOW DATABASES;`.

![SSH into EC2](screenshots/17-ssh-into-ec2.png)
![MySQL client installed](screenshots/18-mysql-client-installed.png)
![Connected to RDS](screenshots/19-rds-connection-success.png)
![SHOW DATABASES output](screenshots/20-show-databases.png)

**5. Cleanup.** `cdk destroy` removed the whole stack. CloudFormation afterward shows only the CDKToolkit stack from bootstrap.

![cdk destroy](screenshots/22-cdk-destroy-success.png)
![CloudFormation after destroy](screenshots/23-cloudformation-clean.png)

## Cost

I ran the stack for under an hour, then destroyed it. I set an AWS Budgets alert at $1 first. My usage showed about .50 cents for my RDS usage and my December 2026 bill shows $0.00.

## What I would improve

![Upgrade architecture](screenshots/upgrade-architecture-diagram.png)

- Migrate the data (stage two). Export the old database with `mysqldump` (a command that saves a database to a file), or use AWS DMS (Database Migration Service, which copies data between databases while the old one keeps running), then load it into the new RDS instance.
- Put an Application Load Balancer in front of the web servers.
- Turn on Multi-AZ for RDS so one database can fail over, instead of two separate ones.
- Turn on RDS storage encryption (the console showed it was off).
- Use a newer MySQL version. The 8.0 version I used is past standard support and had RDS Extended Support enabled.
- Remove the open SSH rule and use Session Manager only.

## How to run it

Prerequisites: Node.js, the AWS CLI configured with your credentials, and an EC2 key pair named `techhealth-key` created in us-west-1.

## Useful commands
```bash
npm install
npm run build
export MY_IP="YOUR.PUBLIC.IP/32"   # same terminal you will deploy from
npx cdk bootstrap                  # first time only
npx cdk synth                      # preview the CloudFormation template
npx cdk diff                       # preview what will change
npx cdk deploy
npx cdk destroy                    # delete everything when finished
```

## Links

- Video: [add link]
- Blog post: [add link]


