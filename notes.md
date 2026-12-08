**AWS VPC Peering**

Handle: aktham 
Region: us-east-1 
- staging   10.1.0.0/16, server 10.1.1.10 (answers HTTP on 80), security group clippy-staging
- analytics 10.2.0.0/16, server 10.2.1.10 (calls staging every 20 s and writes peer-http on its own tags)
- peering   pcx-055c675a45d39f1da (requested by analytics, accepted for staging)

## Commands
- aws ec2 create-vpc-peering-connection --vpc-id <analytics> --peer-vpc-id <staging> (tags lab, student)
- aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id <pcx>
- aws ec2 authorize-security-group-ingress --group-id <clippy-staging> --protocol tcp --port 80 --cidr 10.2.0.0/16
- aws ec2 create-route --route-table-id <analytics rtb> --destination-cidr-block 10.1.0.0/16 --vpc-peering-connection-id <pcx>
- aws ec2 create-route --route-table-id <staging rtb> --destination-cidr-block 10.2.0.0/16 --vpc-peering-connection-id <pcx>