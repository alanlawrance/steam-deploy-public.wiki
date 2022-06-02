# Welcome to the SteamDeployPublic Wiki!

Unity Cloud Build provides a robust solution for automatically creating builds it doesn’t provide out of the box support for deployment to Steam. Unity Cloud Build combined with automatic deployment to Steam provides a low cost continuous integration solution.

## Unity Cloud Build
https://learn.unity.com/tutorial/unity-cloud-build

## Server Setup
### Setting Up Node on AWS
Unity Cloud Build can be configured to send messages to an endpoint based on build events, such as when a build is successful. A Node application can listen for these events and take the steps to deploy the build to Steam.

### Launch EC2 Instance on AWS
There are multiple ways to set up and host a server Node application -- the route I took was to use AWS (Amazon Web Services). You can create an AWS account and set up an EC2 instance for free following the steps in the link below:

https://aws.amazon.com/ec2/getting-started/

In addition to the above, you will need to update the security rules to allow for inbound traffic on a port your Node app listens to. In the Description tab for the EC2 instance there is a link to the active security group. Select the security group, and then select the Inbound tab, and then select Edit. From the “Edit Inbound Rules” window select Add Rule and select “Custom TCP Rule” as the type, TCP as the protocol, and 5000 as the Port Range, and Anywhere is the Source.


### Install SteamCmd on the EC2 Instance
steamcmd is used to upload builds to Steam from the EC2 instance.

Install SteamCmd on Linux by following the steps shown here:
https://developer.valvesoftware.com/wiki/SteamCMD

SteamCmd will invoke Steam Guard the first time it is run.  Remember to log into Steam from the ec2 instance once, so the automated uploads are not interrupted by Steam Guard.

### Install Node on EC2 Instance
Install Node on the EC2 instance using the steps in the following link:

https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-up-node-on-ec2-instance.html

### Install Node App on EC2 Instance
Use the following command to copy the Node app onto the EC2 instance:

`git clone https://github.com/alanlawrance/steam-deploy-public.git`

Install the Node app dependencies by navigating to the app folder (i.e., steam-deploy-public) and type:
`npm install`

### PM2 Configuration
You will need PM2 to easily manage the app, you can install it with:
`npm install pm2 -g`

It is recommended that you limit the pm2 log size, to ensure it doesn’t grow unbounded and possibly cause storage issues.
You can do this by installing:
`pm2 install pm2-logrotate`
The default limit is 10MB.

## Node App Configuration
### Configuration file
Each target in Unity Cloud build needs an associated yml file that contains information on how to package it and upload it to Steam. The yml configuration files need to be in a subdirectory named build, like in the following example:

https://github.com/alanlawrance/steam-deploy-public/tree/master/build

Each yml file requires a subdirectory named the same as the configuration file, which contains the Steam configuration files for that build target. For example, if the build target is named win64-master, you would have:

win64-master.yml  
win64-master/

**Example yml file**  
```
username: <username>  
password: <password>  
steamBuilderPath: ../steam-deploy-public  
steamcmdPath: ../steamcmd/steamcmd.sh  
appId: <app_id>  
steamBuildConfigurationPath: app_win64_dev_build.vdf <-- this file is inside the folder with the same name of this file  
steamDllFilename: Roboplant_Data/Plugins/x86_64/steam_api64.dll <-- this file is in the built game  
useDRM: false <-- read note below  
DRMType: 0 #https://partner.steamgames.com/doc/features/drm?l=english  
execForDRM: Roboplant.exe  
```
**Use of Steam DRM: this will activate the Steam internal DRM tool, but be aware that it doesn't work well with .Net application so in that case keep it disabled and use other means to add a protection layer to your game.**

### Steam VDF Files
Uploading the build to Steam requires build script files. Place these in the build directory, e.g., steam-deploy-public\build

## Configuring Unity Cloud Build
Now that we have a Node server set up that can receive messages from Unity Cloud build, the next step is to configure Unity Cloud build to POST a BuildSucess message.

Select Settings > Integrations from the Unity Cloud Dashboard, which will give you an option to start a New Integration.  After clicking on New Integration, select Webhook.

On the next screen select the “Cloud Build” service and then “Build Success” event within that service. There are other events that can be sent, but only Build Success is needed to get the information to deploy the build to Steam.

On the next screen you will need to specify the Webhook URL, which is the URL of the EC2 instance. You can find the Public DNS (URL) for the EC2 instance on the Description tab in AWS.  Another way to get it is from the EC2 instance command line:

`host <ip.address>`

You will see output that looks like 
XXX.XXX.XXX.XXX.in-addr.arpa domain name pointer `ec2-XXX-XXX-XXX-XXX.us-east-2.compute.amazonaws.com`

The `ec2-XXX-XXX-XXX-XXX.us-east-2.compute.amazonaws.com` part is the URL. You will need to append the port number to the URL, so what you enter will look like:

http://ec2-XXX-XXX-XXX-XXX.us-east-2.compute.amazonaws.com:5000

### Executable Name
Set the executable name generated by Unity Cloud Build so that it matches what is specified to launch on Steam.  Set the executable name produced by Unity Cloud Build via:

Cloud Build > Config > Advanced Options > Edit Advanced Options > Executable Name

## Server Security
Once you deploy this application you may want to protect the endpoint from not authorized accesses, this can be done activating the HMAC-SH256 Signature verification step.

Unity Cloud Build will sign the post request that will send to you, then when you read it you'll be checking if the signature match yours, if so the request is valid. The signature verification is done by using a secret you will set on both your server and the Unity Cloud Build.

How to activate:
* Generate a long and secure key
* On Unity Cloud Build in the integration page set the key you have generated in the "Authorization Secret" and select "HMAC-SH256 Signature" in the dropdown below.
* On the server rename the file "example.env" to ".env" and inside change from "test" to your generated key.
* Restart the app and you are good to go.

## Launching Node App on EC2 Instance
From within steam-deploy-public launch the Node app using pm2 (a process management tool) so it will restart automatically if there is a crash or abnormal exit: 
`pm2 start --time app.js`

You can stop the app using: 
`pm2 stop app.js`

Show status of pm2 processes: 
`pm2 list`

For additional information on pm2 see: http://pm2.keymetrics.io/docs/usage/quick-start/

## Updating Node App on EC2 Instance
When changes are checked into the Git repo, you can pull those changes onto the EC2 instance and restart the app.  Pull the latest changes using:

`git pull origin`
