java -version	//Make sure you have java installed 
ls /usr/lib/jvm/java-8-openjdk-amd64/jre //confirm jre Path
  
sudo groupadd tomcat8		//create tomcat8 group
sudo useradd -s /bin/false -g tomcat8 -d /usr/share/tomcat8 tomcat8  //create tomcat8 user with tomcat8 group and /usr/sahre/tomcat8 as home dir

wget http://www-eu.apache.org/dist/tomcat/tomcat-8/v8.5.15/bin/apache-tomcat-8.5.15.tar.gz
tar -xvzf apache-tomcat-8.5.15.tar.gz 
 
sudo mv apache-tomcat-8.5.15 /usr/share/tomcat8
cd /usr/share/

sudo chgrp -R tomcat8 tomcat8/ -R
sudo chown -R tomcat8 tomcat8/ -R
sudo chmod -R 755 tomcat8/  

Create a systemd Service File
sudo nano /etc/systemd/system/tomcat.service

## start
[Unit]
Description=Apache Tomcat Web Server
After=network.target

[Service]
Type=forking

Environment=JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre
Environment=CATALINA_PID=/usr/share/tomcat8/temp/tomcat.pid
Environment=CATALINA_HOME=/usr/share/tomcat8
Environment=CATALINA_BASE=/usr/share/tomcat8
Environment='CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC'
Environment='JAVA_OPTS=-Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom'

ExecStart=/usr/share/tomcat8/bin/startup.sh
ExecStop=/usr/share/tomcat8/bin/shutdown.sh

User=tomcat8
Group=tomcat8
UMask=0007
RestartSec=15
Restart=always

[Install]
WantedBy=multi-user.target

## end

sudo systemctl daemon-reload
sudo systemctl start tomcat
sudo systemctl status tomcat
sudo systemctl enable tomcat

sudo nano  tomcat-users.xml   //add user with proper role


sudo service tomcat restart
  
sudo apt-get install nginx
cd /etc/nginx/sites-enabled/
sudo nano default 
location / {
	proxy_pass http://127.0.0.1:8080/;	//update root location path, pass the control to tomcat
}
Client_max_body_size 200M;   // approximate size of your war file,increate the post body data size to allow jenkins to upload war file wiiht put any error

sudo service nginx restart

