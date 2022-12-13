In the process of deploying the project to the AWS, I followed the below steps.

1. Open an account at AWS and create an EC2 instance.
1. Install docker on the instance using the commands below. I used Putty program to connect to the instance by SSH, the instructions are given at the connect to instance part on AWS.


``sudo apt-get update``

``sudo apt-get install \``
    ``apt-transport-https \``
    ``ca-certificates \``
    ``curl \``
    ``gnupg-agent \``
    ``software-properties-common``

``curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -``

``sudo apt-get install docker-ce docker-ce-cli containerd.io``

``apt-cache madison docker-ce``

``sudo apt-get install docker-ce docker-ce-cli containerd.io``

``sudo apt install docker.io``


3. After installing Docker on the instance, I completely moved my project folder to the instance using Filezilla program and using docker-compose build and up functions were enough to complete the project building process. 
4. You can access your website from the "Public IPv4 address" that is given in the instance details on AWS. 







