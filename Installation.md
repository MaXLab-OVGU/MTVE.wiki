## Installation

The tutorial sets up the app on a server with domain name – videoapp.domain.com, with user – videoapp_user. 
Change the above two values from the locations below based on your setup. 

### Prerequisites

#### 1. Docker [(Reference)](https://docs.docker.com/engine/install/ubuntu/)
#### 2. MySQL [(Reference)](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04)

a. Follow the steps below to create user, database and grant access of that database to the user.

```
mysql -u root -p 
CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';
CREATE USER 'username'@'172.18.%' IDENTIFIED BY 'password';
CREATE USER 'username'@'172.17.%' IDENTIFIED BY 'password';
CREATE DATABASE database_name;
GRANT ALL PRIVILEGES ON database_name.* TO 'username'@'localhost';
GRANT ALL PRIVILEGES ON database_name.* TO 'username'@'172.18.%';
GRANT ALL PRIVILEGES ON database_name.* TO 'username'@'172.17.%';
FLUSH PRIVILEGES;
exit;
```
Note: Docker containers usually communicate over the default bridge networks (172.17.0.0/16, 172.18.0.0/16, etc.).
To allow containers to connect to MySQL, you need to grant access to these network ranges as well.

b. Configure MySQL to accept external connections

Edit MySQL configuration file (usually /etc/mysql/mysql.conf.d/mysqld.cnf or /etc/my.cnf), and set:
```
bind-address = 0.0.0.0
```

c. Allow MySQL port in the firewall
If you’re using UFW, run:
```
sudo ufw allow 3306
```

#### 3. SSL certificate [(Reference)](https://certbot.eff.org/instructions?ws=nginx&os=ubuntufocal)
[snapd](https://snapcraft.io/docs/installing-snapd) is preinstalled for Ubuntu 18.04 and above
```
sudo snap install core; sudo snap refresh core
sudo apt-get install python3-certbot-nginx
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
sudo certbot --nginx
sudo certbot renew --dry-run
```

#### 4. Setup Openvidu instance on a separate server [(Reference)](https://docs.openvidu.io/en/stable/deployment/ce/on-premises/)

### Clone the repo and start the application
Clone the repository in the appropriate directory
```
git clone https://github.com/MaXLab-OVGU/MTVE.git
```
Rename the `.env_template` to `.env` and fill out all the fields specified in the file.
Once the .env file is ready, start the container using the following commands-
```
docker compose up -d
```

### Setting up Transcription Utility
#### 1. Setup virtual environment
Create virtual env
```
cd ~/Project_Home/MTV-main/Transcription/
virtualenv transcription_env
```
Activate the virtual env
```
source transcription_env/bin/activate
```
Execute the below command to install all the requirements
```
pip install -r requirements.txt 
```
Install ffmpeg
```
sudo apt install ffmpeg 
```
#### 2. Steps to run the utility
- Place the required video files in the 'video_files' directory
- Run the 'run_transcription.sh' file to start the transcription process
- The results will be placed in the 'transcription_output' directory, in an excel file with the timestamp of the execution


## Limitations

### Transcription
The generated transcription output can contain errors regarding the correct sequence of conversations. This is caused by how the model determines the start and end time of each sequence. This can be fixed by manually going through the transcription and change the start time to the correct order and rearrange by start time. 

The transcription model is set to use German as default language. This can be changed in the `config.py ` located in the Transcription dictionary. The language can be set to a specific language or be detected dynamically. 

### Videocommunication

__Important:__ We are aware that one or more participants can be stuck on the waiting screen before the communication starts. This is caused by participants joining the room simultaneously. This can be fixed by refreshing the page for participants stuck on the waiting screen. This error can be bypassed by including short delays between participants, if the communication gets started automatically (see examples below).

The videocommunication can be set to different standard resolutions (640x480 to 3840x2160) and FPS (30 to 60). However, currently not every combination of resolution and FPS is possible. 60 FPS videos are only possible up to HD resolution (1280x720).

In order to locally download the individual recordings, the browser tab can not be closed before the videocommunication ended. 

