Because elastic beanstalk web server tier not assumed to run long-running workers, we decided to move celery workers to separate server. For supervising celery we will use systemd units. There is good article on digital ocean site about basics of systemd units usage.

## New project initialization

Current workflow for project initialization is splitted in 2 parts:

### First part is project checkout:

For each project, we will create separate user, under this user celery will be run, for security reasons, we will create it with disabled password:
```
sudo adduser --disabled-password --group project_name
```
Because user won’t have password, we will add our public key to user’s authorized_keys file:
```
sudo -u project_name mkdir /home/project_name/.ssh/
sudo -u project_name nano /home/prorject_name/.ssh/authorized_keys
```
Next, login to server as newly created user(all other commands will be provided assuming that you logged in as this user) and generate ssh key pair. This keypair will be used to checkout source from git repository(add it via repository ui):
```
ssh-keygen
```
Create directories  for celery environments using git clone:
```
git checkout path-to-project-repository environment_name
```
Create virtualenv directory for used environment:
```
mkdir ~/venvs/
virtualenv -p python3.6 ~/venvs/environment_name
```
Install requirements:
```
~/venvs/environment_name/bin/pip install -r ~/environment_name/requirements.txt
```
### Second part is systemd celery service setup:

Currently for managing celery workers, we’re suggesting systemd. For each created user, user-specific unit files will be used.

Create templates for celery services:

Worker(`.config/systemd/user/celery-worker-project_name@.service`):
```
[Unit]
Description=Celery worker daemon for %i environment(%u project)
PartOf=celery-%u@%i.target

[Service]
Type=simple
ExecStart=/home/%u/venvs/%i/bin/celery -A %u.celery  worker -n %u-worker-%i
Restart=on-failure
EnvironmentFile=/home/%u/%i/.env
WorkingDirectory=/home/%u/%i/
CPUAccounting=1
CPUQuota=50%
```
Flower(`.config/systemd/user/celery-flower-project_name@.service`):
```
[Unit]
Description=Celery flower daemon for %i environment

[Service]
Type=simple
ExecStart=/home/%u/venvs/%i/bin/flower -A %u.celery --address=0.0.0.0
Restart=always
EnvironmentFile=/home/%u/%i/.env
WorkingDirectory=/home/%u/%i/

[Install]
WantedBy=basic.target
```
Beat(`.config/systemd/user/celery-beat-project_name@.service`):
```
[Unit]
Description=Celery beat daemon for %i environment
PartOf=celery-%u@%i.target
[Service]
Type=simple
ExecStart=/home/%u/venvs/%i/bin/celery -A %u.celery  beat
Restart=on-failure
EnvironmentFile=/home/%u/%i/.env
WorkingDirectory=/home/%u/%i/
```
Target file(`celery-project_name@.target`), used for running and stopping all described earlier services:
```
[Unit]
Description=All celery infrastructure for %u(%i envirionment)
Requires=celery-worker-%u@%i.service
Requires=celery-beat-%u@%i.service

[Install]
WantedBy=basic.target
```
Reload systemd configuration:
```
systemctl --user daemon-reload
```
Enable service:
```
systemctl --user enable celery-cakeiteasy@environment_name.target
```
And start services:
```
systemctl --user start celery-project_name@environment_name.target
```
To see logs emited by running services, add user to group systemd-journal : sudo usermod -a -G systemd-journal project_name and then use journalctl -f command to see all logs and use journalctl --user --user-unit celery-worker to see current user’s unit logs.