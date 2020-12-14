### Research into the Cloud Access security broker
The cloud access security broker was the service primarily used for the monitoring of the services. Unfortunately due to limitations of the AWS marketplace, I was unable to go this route and began to work on the creation of an interconnected web of AWS services to create a proper monitoring service. 
### Implementation of the EC2 environments
Launched an Ubuntu 18.04 free tier .t2 instance from the AWS console. This was configured with the VPC of vpc-2b04fd56. This allows the instances to passively ping to maintain connection and to communicate through their security group. The environment communications were escencial for initial configuration and for the consistent traffic.

Launched an Windows server 2019 free tier .t2 instance from the AWS console. This was configured with the VPC of vpc-2b04fd56.
### Implementation of the Cloudwatch console
Created the Network in for ubuntu
Created the Network in for windows
Created the Network out for ubuntu
Created the Network out for windows
Created the CPU utilization for ubuntu
Created the CPU utilization for the windows server
Added max read data for both systems
Added max write for both systems
These log alarms were all set to static and were checked for the security group Default_CloudWatch_Alarms_Topic group, which forwards logs to my email for analysis. These were set slightly above their normal operating thresholds looking for exceeding data.
### Implemented the Cloudtrail service
This service was configured with the management-events log group, which points to both the EC2 and the CloudWatch services. This allowed for the implementation of the advanced monitoring. The advanced monitoring looks for error and malware flags which automatically show up in the dashboard environment.


Video: https://drive.google.com/file/d/1aIu-Or5UdTG4PKzCRHznjxrrvjudJaFH/view?usp=sharing