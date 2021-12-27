## Setting Up Node on AWS ##
The Unity Cloud Build API provides the ability to send REST messages based on build events, such as when a build is successful. A Node application can listen for these events and take the steps to deploy the build to Steam.

## Launch EC2 Instance on AWS ##
There are multiple ways to set up and host a server Node application -- the route I took was to use AWS (Amazon Web Services). You can create an AWS account and set up an EC2 instance for free following the steps in the link below:

https://aws.amazon.com/ec2/getting-started/
(Select “Amazon Linux AMI” as the OS for your EC2 instance)

In addition to the above, you will need to update the security rules to allow for inbound traffic on a port your Node app listens to. In the Description tab for the EC2 instance there is a link to the active security group. Select the security group, and then select the Inbound tab, and then select Edit. From the “Edit Inbound Rules” window select Add Rule and select “Custom TCP Rule” as the type, TCP as the protocol, and 5000 as the Port Range, and Anywhere is the Source.

## Install steamcmd on EC2 Instance ##
steamcmd is used to upload builds to Steam from the EC2 instance.

Install steamcmd on Linux by following the steps shown here:
https://developer.valvesoftware.com/wiki/SteamCMD

steamcmd will invoke Steam Guard the first time it is run.  Remember to log into Steam from the ec2 instance once, so the automated uploads are not interrupted by Steam Guard.

## Install Node on EC2 Instance ##
Install Node on the EC2 instance using the steps in the following link:

https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-up-node-on-ec2-instance.html

## Install Node App on EC2 Instance ##
An easy way to get code onto an EC2 instance is to use Github. Use the following command to copy the Node app onto the EC2 instance:

git clone https://github.com/alanlawrance/steam-deploy-public.git

Install the Node app dependencies by navigating to the app folder (i.e., steam-deploy-public) and type:

npm install