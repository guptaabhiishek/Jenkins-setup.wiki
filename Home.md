Spin up AWS instance

Install required software
SSH to new Jenkins server and run SWB Jenkins Software script(Note:- Docker install commands are commented)
Jenkins Jobs/Plugins/Configuration Migration from existing server (optional)
# ON THE ORIGINAL JENKINS SERVER
ssh ORIGINAL_SERVER_USER@ORIGINAL_JENKINS_SERVER (e.g. abhishekg@10.25.47.184)
cd /var/lib/jenkins/
tar zcf /tmp/jenkins_config.tar.gz *.xml userContent/ plugins/ jobs/*/config.xml
exit
# ON YOUR WORKSTATION
scp ORIGINAL_SERVER_USER@ORIGINAL_JENKINS_SERVER:/tmp/jenkins_config.tar.gz .   (e.g.  scp 10.25.47.184 :/tmp/jenkins_config.tar.gz .)
scp jenkins_config.tar.gz NEW_SERVER_USER@NEW_JENKINS_SERVER_IP:/tmp/
# ON THE NEW JENKINS SERVER
ssh NEW_SERVER_USER@NEW_JENKINS_SERVER_IP
cd /var/lib/jenkins
sudo tar xvzf /tmp/jenkins_config.tar.gz
sudo chown -R jenkins:jenkins .
sudo service jenkins restart
exit

Verify configurations/Jobs/Plugins on NEW JENKINS SERVER
Set Next Build Number
See you original job number and set next job number accordingly on new server so that your artifact wouldn't get overridden if artifact version based on build number in artifactory.

Setup Jenkins Slave
Step 1: Add the node to Jenkins
First we need to create a new 'node' on our 'master' Jenkins server.
Login to Jenkins
Click Manage Jenkins
Click Manage Nodes
Click New Node
Provide a Node name (or copy an existing node and modify) (I try to use server names for identification)
Select Dumb Slave
Click OK
Provide a description
Set remote root directory. This is the directory on the slave that Jenkins will use for it's workspace
Set label for identification 
Usage - set to Only build jobs with label restrictions matching this node or select utilise this node as much as possible 
Launch method - Launch slave agents via Java Web Start
Availabiltiy - default
Set any environment or tool locations (if needed)
R&D UK Exp > SWB-Jenkins Setup > image2016-3-10 15:7:39.png
Now we need to access the remote box and setup the 'slave'. Note - the slave machine will need to have a current JAVA install.
If slave( e.g. http://10.25.46.17:8080/computer/SWB_Jenkins_Slave/) is not connected to master jenkins instance then it will show following spage on slave node selection on master jenkins server. Or click bring this node back online button to see this page.
Step 2: Create an user for run Jenkins-Slave process on slave machine
ssh 10.25.47.184
sudo bash
useradd  -d /srv/jenkins-slave jenkins-slave
Step 3: Create folder for Jenkins slave process and set owner
mkdir -p /srv/jenkins-slave
chown jenkins-slave:jenkins-slave /srv/jenkins-slave

Step 4: Link slave to master
R&D UK Exp > SWB-Jenkins Setup > image2016-3-10 15:11:49.png
Now SSH to slave machine and run below command as root (make sure you are in sudoer list)
ssh 10.25.47.184
sudo bash
curl -s -o slave.jar http://10.25.46.17:8080/jnlpJars/slave.jar
java -jar slave.jar -jnlpUrl http://10.25.46.17:8080/computer/SWB_Jenkins_Slave/slave-agent.jnlp &
Go back to master server and referesh slave node page (e.g. http://10.25.46.17:8080/computer/SWB_Jenkins_Slave). It should show connected. (Note:- it showing that slave run out of disk space so clear up space (smile) )
R&D UK Exp > SWB-Jenkins Setup > image2016-3-10 15:22:45.png
Useful Commands
Get Job
curl -X GET http://10.25.47.184:8080/job/Service%20Workbench%20Build/config.xml -o swb_build_jenkins_job_config.xml
Or run below script to get all jobs
#!/bin/bash
#IFS for jobs with spaces.
SAVEIFS=$IFS
IFS=$(echo -en "\n\b")
for i in $(java -jar jenkins-cli.jar -s http://10.25.47.184:8080/ list-jobs);
do
  java -jar jenkins-cli.jar -s http://10.25.47.184:8080/ get-job ${i} > ${i}.xml;
done
IFS=$SAVEIFS

Note:- download jenkins-cli.jar ( http://10.25.46.17:8080/jnlpJars/jenkins-cli.jar)
Create Job from config.xml
curl -X POST "http://10.25.46.17:8080/createItem?name=StagingPublish" --data-binary "@Service Workbench Staging Publish.xml" -H "Content-Type: text/xml"
Jenkins CLI
download jenkins-cli.jar ( http://10.25.46.17:8080/jnlpJars/jenkins-cli.jar)
Helps to access jenkins from shell/terminal. See what you can do with below help command:
java -jar jenkins-cli.jar -s http://10.25.46.17:8080/ help
e.g. list install plugins 
java -jar jenkins-cli.jar -s http://10.25.46.17:8080/ list-plugins
install a plugin on new jenkins server from the above list:
java -jar jenkins-cli.jar -s http://10.25.46.17:8080/ install-plugin github
Restart Jenkins
java -jar jenkins-cli.jar -s http://10.25.46.17:8080/ restart