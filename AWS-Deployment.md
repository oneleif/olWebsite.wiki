This is a guide to deploy our vapor instance to AWS for making the CI/CD pipeline streamlined.

Steps
1. Create AWS account
2. Select free tier
3. Sign into console

# Create EC2 instance: 
1. Choose AMI:
* Ubuntu Server 18.04 LTS (HVM), SSD Volume Type 
* Choose the 64-bit (x86) option

2. Instance Type:
* Choose the t2.micro Instance Type

3. Configure Instance
* Default settings

4. Add Storage
* Chance Size to: 20 GiB

5. Add Tags
* Default settings (no tags)

6. Configure Security Groups
* Add a rule: 
Type: Custom TCP
Port Range: 8080
Source: your PC's IP
Description: web port

7. Review