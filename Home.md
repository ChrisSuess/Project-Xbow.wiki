Welcome to the Project-Xbow wiki!

Notes for a new user
====================

A step-by-step guide to getting xbow-cluster up and running.

1. Have an AWS account.
2. Generate a Key and SecretKey pair via the AWS console, and use to create a $HOME/.aws/credentials file.
3. Create/edit a $HOME/.aws/config file (to set the default Region)
4. Via the console, create the two security groups "efs-walkthrough1-ec2-sg" and "efs-walkthrough1-mt-sg" (in this order!)
5. Download/install xbow (for now, probably clone the repo)
6. Run 'xbow-configure' to create $HOME/.xbow, create the 'MyDaskScheduler' and 'MyDaskWorkers' key pairs, and create the corresponding .pem files.

You should now be able to launch an xbow-cluster with the command:

`xbow-launch_cluster`
