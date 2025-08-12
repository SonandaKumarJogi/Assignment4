Step 1: Launch an EC2 Instance

Log in to the AWS Console.
Navigate to EC2 > Launch Instance.
Choose an Amazon Machine Image (AMI):
Ubuntu Server 22.04 LTS or Amazon Linux 2
Select an instance type (e.g., t2.medium).
Launch with an existing or new key pair (for SSH).
Wait for the instance to initialize."aws-ci-setup file"

Step 2: Install Jenkins on EC2

#SSH into the instance:
ssh -i your-key.pem ubuntu@your-ec2-public-ip

      
# Update and install Java
sudo apt update
sudo apt install openjdk-17-jdk -y

# Add Jenkins repo and key
wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian binary/ > /etc/apt/sources.list.d/jenkins.list'

# Install Jenkins
sudo apt update
sudo apt install jenkins -y

# Start Jenkins
sudo systemctl enable jenkins
sudo systemctl start jenkins

Step 3: Access Jenkins Web Interface
Go to your browser:
http://your-ec2-public-ip:8080

Retrieve the admin password:
sudo cat /var/lib/jenkins/secrets/initialAdminPassword

Paste the password in the Jenkins setup page.
Install Suggested Plugins.
Create an admin user and complete setup.
Step 4: Configure Jenkins
Install Git Plugin (if not already installed).

Step 4: Configure Git and other tools in:

Jenkins > Manage Jenkins > Global Tool Configuration

Step 5: Create a New Jenkins Job (Pipeline)

Go to New Item > Pipeline.
Name the job, select Pipeline, click OK.
In the pipeline config:
Under Pipeline Definition, choose Pipeline script from SCM (if using Git).
Enter your GitHub repo URL and credentials.
Define the script path.

Example Jenkinsfile:
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/your-username/sample-app.git'
            }
        }

        stage('Build') {
            steps {
                sh 'echo "Building..."'
            }
        }

        stage('Test') {
            steps {
                sh 'echo "Running Tests..."'
            }
        }

        stage('Deploy') {
            steps {
                sh 'echo "Deploying..."'
            }
        }
    }
}

Step 6: Trigger Pipeline
Click Build Now on your job.
Monitor output in Console Output.
Optionally, set up webhooks from GitHub for automatic trigger on push.