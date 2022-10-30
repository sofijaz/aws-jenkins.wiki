### **Creating a key pair:**
* https://console.aws.amazon.com/ec2/ 
* under NETWORK & SECURITY, select Key Pairs
* select Create key pair
* name - descriptive name for the key pair. For File format, select the format in which to save the private key (ppk-PuTTY)
* select Create key pair
* file downloads automatically

### **Creating a security group:**
* open the Amazon EC2 console by selecting EC2 under Compute
* select Security Groups, and then select Create Security Group
* in Security group name, enter name and description
* you can use the default VPC

### **Under Inbound tab, add the rules:**
* Add Rule, and then select SSH from the Type list. Source, select Custom, and in the text box, enter the IP address (your public IP)
* Add Rule, and then select HTTP from the Type list, also put your public IP
* Add Rule, and then select Custom TCP Rule from the Type list. Under Port Range, enter 8080 and put your public IP
* Select Create

### **Launching an Amazon EC2 instance:**
* select EC2 under Compute, then Launch Instance
* choose Amazon Machine Image (AMI)
* choose an Instance Type page, the t2.micro instance is selected by default and it is within free tier, then select Review and Launch
* on the Configure Security Group page select an existing security group
* select the name of instance and security group that you created
* in the Select an existing key pair or create a new key pair dialog box, select Choose an existing key pair

### **Connecting to your Linux instance:**
* open Putty, under SSH - Auth, upload .ppk file
* under Session where you should put host, be aware of the prefix (ec2-user): ec2-user@public_dns_name
* public_dns_name you can see on your instance, Public IPv4 DNS

### **Downloading and installing Jenkins:**
* sudo yum update
* sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
* sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
* sudo yum upgrade
* sudo amazon-linux-extras install java-openjdk11
* sudo yum install jenkins
* sudo systemctl enable jenkins
* sudo systemctl start jenkins
* sudo systemctl status jenkins
* copy password for unlocking Jenkins

### **Configuring Jenkins:**
* connect to http://<your_server_public_DNS>:8080 from your browser (instance - public IP address)
* unlock Jenkins with pass that you coppied when installing Jenkins
* under Manage Plugins, install Amazon EC2 plugin
* under Manage Nodes and Clouds, Configure Clouds and choose Amazon EC2 instance