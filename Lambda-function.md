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
--------------------------------------------------------------------

* code for stopping:

[lambda - stopping instance.txt](https://github.com/sofijaz/aws-jenkins/files/9896430/lambda.-.stopping.instance.txt)
	
* code for starting: (another Lambda function)

[lambda - starting insance.txt](https://github.com/sofijaz/aws-jenkins/files/9896432/lambda.-.starting.insance.txt)
