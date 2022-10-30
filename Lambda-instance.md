* go to search, type Roles and choose Roles under IAM
* create a new role
* choose AWS service, then Lambda
* policies - next
* Role name, create a role
* click on role, create inline policy
* choose a service, find EC2
* Actions - start and stop, 2 actions
* Resources, Specific, add ARN, region, account, instance id
* Review the policy, add a name: Test-start-stop

* find Lambda function
* author from scratch
* enter name, code python 3.7
* Change default execution role
* Use an existing role, choose role you created 
* paste code for stopping:

import boto3\
region = 'eu-central-1'                                           # choose your region\
instances = ['i-12345cb6de4f78g9h', 'i-08ce9b2d7eccf6d26']        # copy instance ID (only i-numbers, not the name in brackets)\
ec2 = boto3.client('ec2', region_name=region)

def lambda_handler(event, context):\
    ec2.stop_instances(InstanceIds=instances)\
    print('stopped your instances: ' + str(instances))
	
--------------------------------------------------------------------
* paste code for starting: (another Lambda function)

import boto3\
region = 'eu-central-1'                                           # choose your region\
instances = ['i-12345cb6de4f78g9h', 'i-08ce9b2d7eccf6d26']        # copy instance ID (only i-numbers, not the name in brackets)\
ec2 = boto3.client('ec2', region_name=region)

def lambda_handler(event, context):\
    ec2.start_instances(InstanceIds=instances)\
    print('started your instances: ' + str(instances))