1 - Define environmet vars:
export SERVER_NAME={server name}
export SERVER_TYPE=dev
export SERVER_OS=linux
export LOG_PATH=/var/log/ott-editor/
export CERTS_PATH=/home/ubuntu/certs/
export FTPROOT_PATH=/home/ubuntu/uploaded/
export WORKAREA_PATH=/home/ubuntu/workarea/
export TOOLS_PATH=/home/ubuntu/tools/
export MAIN_STORAGE=/home/ubuntu/contents/
export LOGFILE_ROOT=/var/log/ott/liveStream/
export UPLOAD_FILES=/home/ubuntu/uploaded/
export ENV={environment name}

 

define this vars in /etc/environment file:
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin"
SERVER_NAME=ingest-new-python-dev
SERVER_TYPE=dev
SERVER_OS=linux
LOG_PATH=/var/log/ott/
CERTS_PATH=/home/ubuntu/certs/
FTPROOT_PATH=/home/ubuntu/uploaded/
WORKAREA_PATH=/home/ubuntu/workarea/
TOOLS_PATH=/home/ubuntu/tools/
MAIN_STORAGE=/home/ubuntu/contents/
LOGFILE_ROOT=/var/log/ott/liveStream/
UPLOAD_FILES=/home/ubuntu/uploaded/
ENV=[environment name]

2 - Mount media:
sudo mount /dev/disk/by-id/scsi-0QEMU_QEMU_HARDDISK_30592446 /home/ubuntu/storage

3 - init virtual environment:
virtualenv -p python3 editorvod
cd editorenv/
source bin/activate
pip install django==2.2.28
django-admin startproject editor
cd editor
python [manage.py](http://manage.py/) startapp app
python3 [manage.py](http://manage.py/) makemigrations
python3 [manage.py](http://manage.py/) migrate
pip install celery==5.2.7

4 -job initializers:
add [these](http://bssazuredevops:8080/tfs/BssCollection/OTT.NXG/_git/OTT.Editor?path=%2Fscripts%2Frun&version=GBmaster) files to /home/ubuntu/editor/scripts/run/ 

5 - set cron job:
in console type crontab -e
add these lines to crontab:
`@reboot /home/ubuntu/scripts/run/init.sh
@reboot /home/ubuntu/scripts/run/run_celery_scheduler.sh`

![cron](https://drive.google.com/file/d/180m-BALo5MzVgEj_DacRZWbQhWEHifAc/view?usp=drive_link)
6 - Install [RabbitMq](https://www.rabbitmq.com/install-debian.html#installation-methods)

7 - pip install flower
