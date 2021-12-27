PM2 Configuration
It is recommended that you limit the pm2 log size, to ensure it doesn’t grow unbounded and possibly cause storage issues.

You can do this by installing:

pm2 install pm2-logrotate

The default limit is 10MB.

It is also recommended to add timestamps to the pm2 logs by starting pm2 with the –time parameter like:

pm2 start –time app.js

Updating Node App on EC2 Instance
When changes are checked into the Git repo, you can pull those changes onto the EC2 instance and restart the app.  Pull the latest changes using:

git pull origin