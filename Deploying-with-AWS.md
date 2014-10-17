This document assumes you have [eb](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/command-reference-get-started.html) installed and have a `~/.elasticbeanstalk/` directory with a `aws_credential_file`(ask a team member for one).

Deploying to Amazon is relatively easy. Even if you haven't read `eb`'s documentation, you can guess what the commands are doing.

```
(rad)~/Programming/open/radremedy (master) wil
>>> la
application.py   dev-reqs.txt   .git        .idea    README.md  requirements.txt
CONTRIBUTING.md  .ebextensions  .gitignore  LICENSE  remedy     scripts
```

Here we see the files and directories of our project's root folder. The ones we will be dealing with are `requirements.txt`, `application.py`, `./.ebextensions` and `remedy/static`.

We have two requirements files, one for the deployed version and one for the development. The reason being that Amazon requires `MySQL-python==1.2.3` and we don't.

```
(rad)~/Programming/open/radremedy (master) wil
>>> eb init
To get your AWS Access Key ID and Secret Access Key, 
  visit "https://aws-portal.amazon.com/gp/aws/securityCredentials".
Enter your AWS Access Key ID (current value is "AKIAJ*****6UY2Q"): 
Enter your AWS Secret Access Key (current value is "DDu32*****OB8Np"): 
Select an AWS Elastic Beanstalk service region.
Available service regions are:
1) US East (Virginia)
2) US West (Oregon)
3) US West (North California)
4) EU West (Ireland)
5) Asia Pacific (Singapore)
6) Asia Pacific (Tokyo)
7) Asia Pacific (Sydney)
8) South America (Sao Paulo)
Select (1 to 8): 1
Enter an AWS Elastic Beanstalk application name (auto-generated value is "radremedy"): 
Enter an AWS Elastic Beanstalk environment name (auto-generated value is "radremedy-env"): 
Select an environment tier.
Available environment tiers are:
1) WebServer::Standard::1.0
2) Worker::SQS/HTTP::1.0
Select (1 to 2): 1
Select a solution stack.
Available solution stacks are:
1) 64bit Amazon Linux 2014.03 v1.0.4 running PHP 5.5
2) 64bit Amazon Linux 2014.03 v1.0.3 running PHP 5.5
3) 32bit Amazon Linux 2014.03 v1.0.3 running PHP 5.5
4) 64bit Amazon Linux 2014.03 v1.0.4 running PHP 5.4
5) 64bit Amazon Linux 2014.03 v1.0.3 running PHP 5.4
6) 32bit Amazon Linux 2014.03 v1.0.3 running PHP 5.4
7) 32bit Amazon Linux running PHP 5.3
8) 64bit Amazon Linux running PHP 5.3
9) 64bit Amazon Linux 2014.03 v1.0.4 running Node.js
10) 64bit Amazon Linux 2014.03 v1.0.3 running Node.js
11) 32bit Amazon Linux 2014.03 v1.0.3 running Node.js
12) 64bit Windows Server 2008 R2 running IIS 7.5
13) 64bit Windows Server 2012 running IIS 8
14) 64bit Windows Server 2012 R2 running IIS 8.5
15) 64bit Windows Server Core 2012 R2 running IIS 8.5
16) 64bit Amazon Linux 2014.03 v1.0.4 running Tomcat 7 Java 7
17) 64bit Amazon Linux 2014.03 v1.0.3 running Tomcat 7 Java 7
18) 32bit Amazon Linux 2014.03 v1.0.3 running Tomcat 7 Java 7
19) 64bit Amazon Linux 2014.03 v1.0.4 running Tomcat 7 Java 6
20) 64bit Amazon Linux 2014.03 v1.0.3 running Tomcat 7 Java 6
21) 32bit Amazon Linux 2014.03 v1.0.3 running Tomcat 7 Java 6
22) 32bit Amazon Linux running Tomcat 7
23) 64bit Amazon Linux running Tomcat 7
24) 32bit Amazon Linux running Tomcat 6
25) 64bit Amazon Linux running Tomcat 6
26) 64bit Amazon Linux 2014.03 v1.0.4 running Python 2.7
27) 64bit Amazon Linux 2014.03 v1.0.3 running Python 2.7
28) 32bit Amazon Linux 2014.03 v1.0.3 running Python 2.7
29) 64bit Amazon Linux 2014.03 v1.0.4 running Python
30) 32bit Amazon Linux 2014.03 v1.0.3 running Python
31) 64bit Amazon Linux 2014.03 v1.0.3 running Python
32) 32bit Amazon Linux running Python
33) 64bit Amazon Linux running Python
34) 64bit Amazon Linux 2014.03 v1.0.0 running Ruby 2.1 (Puma)
35) 64bit Amazon Linux 2014.03 v1.0.0 running Ruby 2.1 (Passenger Standalone)
36) 64bit Amazon Linux 2014.03 v1.0.5 running Ruby 2.0 (Puma)
37) 64bit Amazon Linux 2014.03 v1.0.4 running Ruby 2.0 (Puma)
38) 64bit Amazon Linux 2014.03 v1.0.4 running Ruby 2.0 (Passenger Standalone)
39) 64bit Amazon Linux 2014.03 v1.0.3 running Ruby 2.0 (Passenger Standalone)
40) 64bit Amazon Linux 2014.03 v1.0.4 running Ruby 1.9.3
41) 64bit Amazon Linux 2014.03 v1.0.3 running Ruby 1.9.3
42) 32bit Amazon Linux 2014.03 v1.0.3 running Ruby 1.9.3
43) 32bit Amazon Linux 2014.02 v1.0.1 running Ruby 1.8.7
44) 64bit Amazon Linux 2014.02 v1.0.1 running Ruby 1.8.7
45) 64bit Amazon Linux 2014.03 v1.0.1 running Docker 1.0.0
Select (1 to 45): 30
Select an environment type.
Available environment types are:
1) LoadBalanced
2) SingleInstance
Select (1 to 2): 1
Create an RDS DB Instance? [y/n]: y
Create an RDS BD Instance from (current value is "[No snapshot]"):
1) [No snapshot]
2) [Other snapshot]
Select (1 to 2): 
Enter an RDS DB master password: 
Retype password to confirm: 
If you terminate your environment, your RDS DB Instance will be deleted and you will lose your data.
Create snapshot? [y/n]: y
Attach an instance profile (current value is "[Create a default instance profile]"):
1) [Create a default instance profile]
2) aws-elasticbeanstalk-ec2-role
3) [Other instance profile]
Select (1 to 3): 1
Updated AWS Credential file at "/home/wil/.elasticbeanstalk/aws_credential_file".
```

This is a one time thing which creates a `.elasticbeanstalk` folder at the directory in which it was executed, which is why it is very important it is executed from the project's root. This also adds `.elasticbeanstalk/` to the project's `.gitignore` because, in this directory private environment variables are set. The team must share this directory through some other means.

```
(rad)~/Programming/open/radremedy (master) wil
>>> ls ./.elasticbeanstalk/
config
(rad)~/Programming/open/radremedy (master) wil
>>> cat ./.elasticbeanstalk/config
[global]
ApplicationName=radremedy
...
SolutionStack=32bit Amazon Linux 2014.03 v1.0.3 running Python

```
We will come back to this file. Next we will look at `.ebextensions`. This file contains other application settings and commands, these can be available publicly.

```
(rad)~/Programming/open/radremedy (master) wil
>>> cat ./.ebextensions/app.config 
container_commands:
  01migrate:
    command: "python application.py db upgrade"
    leader_only: true
  02populatedata:
    command: "python application.py scrape"
    leader_only: true
```

These files are written in YAML(though I think Amazon added JSON support recently). The `container_commands` namespace contains commands that will be executed when we deploy our app. The `leader_only` parameter tells Amazon that only the leader should execute this command. When our app is popular enough multiple instances of it will be created by Amazon. Operations like database bootstrapping should be executed only by the leader so that we don't have multiple instances repeating work. Notice the names of the commands. They are this way because the name determines the order in which they are executed and not their position in the file.

```
(rad)~/Programming/open/radremedy (master) wil
>>> eb start
The current branch "master" is not associated with an Elastic Beanstalk environment. Call "eb branch" to set up a new environment for this branch. 
Proceeding with default settings.
Starting application "radremedy".
Would you like to deploy the latest Git commit to your environment? [y/n]: y

Waiting for environment "radremedy-env" to launch.
2014-09-06 08:32:57	INFO	createEnvironment is starting.
2014-09-06 08:33:04	INFO	Using elasticbeanstalk-us-east-1-760183356722 as Amazon S3 storage bucket for environment data.
2014-09-06 08:33:21	INFO	Created load balancer named: awseb-e-4-AWSEBLoa-10HC0IC9C5U7L
2014-09-06 08:33:40	INFO	Created security group named: awseb-e-4una56gsrc-stack-AWSEBSecurityGroup-1EAN0X2CT2L9S
2014-09-06 08:33:45	INFO	Created Auto Scaling launch configuration named: awseb-e-4una56gsrc-stack-AWSEBAutoScalingLaunchConfiguration-11ZMQWBXYZ57R
2014-09-06 08:33:48	INFO	Created RDS database security group named: awseb-e-4una56gsrc-stack-awsebrdsdbsecuritygroup-1gh580z0bqb5m
2014-09-06 08:33:51	INFO	Creating RDS database named: aa14a8y18i4jj1r. This may take a few minutes.
2014-09-06 08:42:32	INFO	Created RDS database named: aa14a8y18i4jj1r
2014-09-06 08:43:54	INFO	Waiting for EC2 instances to launch. This may take a few minutes.
2014-09-06 08:43:54	INFO	Created Auto Scaling group named: awseb-e-4una56gsrc-stack-AWSEBAutoScalingGroup-1MN7EMNXKDUGG
2014-09-06 08:43:57	INFO	Created Auto Scaling group policy named: arn:aws:autoscaling:us-east-1:760183356722:scalingPolicy:b5b4296b-a364-4942-945a-c89cae96f241:autoScalingGroupName/awseb-e-4una56gsrc-stack-AWSEBAutoScalingGroup-1MN7EMNXKDUGG:policyName/awseb-e-4una56gsrc-stack-AWSEBAutoScalingScaleDownPolicy-116DYP18GY5S5
2014-09-06 08:43:57	INFO	Created Auto Scaling group policy named: arn:aws:autoscaling:us-east-1:760183356722:scalingPolicy:8f7d86ce-3d16-4848-8ca3-0beccae4f31e:autoScalingGroupName/awseb-e-4una56gsrc-stack-AWSEBAutoScalingGroup-1MN7EMNXKDUGG:policyName/awseb-e-4una56gsrc-stack-AWSEBAutoScalingScaleUpPolicy-JRCNHASLGBUI
2014-09-06 08:44:00	INFO	Created CloudWatch alarm named: awseb-e-4una56gsrc-stack-AWSEBCloudwatchAlarmHigh-1J7OFH1RSKNSG
2014-09-06 08:44:01	INFO	Created CloudWatch alarm named: awseb-e-4una56gsrc-stack-AWSEBCloudwatchAlarmLow-12EF80EDSZ3BT
```
* You can check the status of the application by running `eb status`.

* When something goes wrong you can try `greping` through the server logs with `eb logs`.
When a new version is ready to be deployed run `git aws.push`, the previous commands set this repository for you.

* Some of the application's configuration generated by `eb init` must be changed for example adding the right static directory:

```ini
[aws:elasticbeanstalk:container:python:staticfiles]
/static/=remedy/static/
```

Setting environment variables for production and account credentials ie. email:

```ini
[aws:elasticbeanstalk:application:environment]
RAD_PRODUCTION=1
```

We don't have to set the `RDS_*` database variables because Amazon will do this for us.

Another useful one is the key name, so that we can `ssh` to the instance.
```ini
[aws:autoscaling:launchconfiguration]
EC2KeyName=<keyname>
```

We already did this in our configurations.
