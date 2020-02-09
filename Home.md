Welcome to the Capstone wiki!

## Project Requirements:  

You have been Hired Sr. Devops Engineer in Abode Softwares.  
They want to implement Devops Lifecycle in their company.  
You have been asked to implement this lifecycle as fast as possible.  

Abode Softwares is a product based company, their product is available on this github link.

<Git-Hub>

Following are the specifications of the lifecycle:

1. Git Workflow has to be implemented
2. Code Build should automatically be triggered once commit is made to master branch or develop branch.

If commit is made to master branch, test and push to prod
If commit is made to develop branch, just test the product, do not push to prod


3. The Code should be containerized with the help of a Dockerfile.  The Dockerfile should be built everytime there is a push to Git-Hub. Use the following pre-built container for your application:
hshar/webapp

The code should reside in '/var/www/html'

4. Once the website is built, you have to design a test-case, which will basically check if the website can be opened or not. If yes, the test should pass. This test has to run in headless mode, on the test server.

5. Since you are setting up the server for the first time, ensure the following file exists on both Test and Prod server in /home/ubuntu/config-management/status.txt. This file will be used by a third party tool.

The content of this file, should be based on whether git is installed or not.

If git is installed => "Git is Installed on this System"
If git is not installed => "Git is not installed on this System"

For improving code readability, ensure you create modules on Puppet-Master, to accomplish this task.


__Architectural Advice:__  

Create 3 servers on AWS __"t2.micro"__  
Server 1 - should have Jenkins Master and Puppet Master Installed  
Server 2 - Testing Server, Jenkins Slave  
Server 3 - Prod Server, Jenkins Slave  

## Pre-requisite

- [x] Github Account
- [x] Travis CI account
- [x] AWS Account
- [x] AWS access_key and secret_key

## Configuring Environment  

1. To configure the environment as per architecture advice, login to github and fork below projects.  

__Environment Project:__ https://github.com/hemanth22/ansible-role-intellipaat.git  

__Devops Project code:__ https://github.com/hemanth22/Capstone.git

2. Go to your AWS Account and create AWS Access Key and AWS Secret Key from Amazon IAM console.  

3. Go to AWS account and create a keypair and download .pem file.  

4. Configure the AWS EC2 __Access Key__ and __Secret Key__ in the travis CI as below.  

![Image of travisconfig](https://raw.githubusercontent.com/hemanth22/Images/master/travisconfig.png)

## Executing Devops Project  

1. Now go to ansible-role-intellipaat repository in your github account and modify below values in `defaults/main.yml` and commit in your github repository.  

keypair: hemanth __(add your ec2 keypair)__  
security_group: sg-0fa454335a1f75b19 __(add security group id from ec2 console)__    
vpc_subnet_id: subnet-05078fa4222866fef __(add vpc id from ec2 console)__  


2. After committing above changes, Travis CI will start three ec2 instances as shown in below link.  

__Travis CI output:__ https://travis-ci.org/hemanth22/ansible-role-intellipaat/builds/638788265  

3. After creating three ec2 instances, created a __Multibranch pipeline with defaults__ and give the capstone project link, it will automatically scans the capstone project and creates the jobs as below.  

![Image of Jenkins](https://raw.githubusercontent.com/hemanth22/Images/master/Jenkins.jpg)

4.
