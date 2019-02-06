# Basic deploy strategy using Docker, Git hooks, nginx and FCGI Wrap

This is a basic strategy, intended to be used for a quick demonstration or when time constraints do not allow to implement a better strategy like Jenkins.

The server where this strategy was implemented was running `CentOS 7.6`, some commands may require updated instructions for other Linux distributions.

## Instructions

1. Create a user that will host all the projects (not just `conference-server`), we will be using `ksquare` in the examples. You can generate a user with the following commands:
	```bash
	sudo groupadd ksquare
	sudo useradd -g ksquare -m -d /home/ksquare -c "ksquare" -s /bin/bash ksquare
	```

2. Add the public SSH Key to [Deploy keys](/ksquarelabsmx/conference-server/settings/keys) with read-only access. You can generate and display the SSH key with the following commands:
	```bash
	sudo -i -u ksquare -- ssh-keygen -t rsa -f /home/ksquare/.ssh/id_rsa -N ''
	sudo -i -u ksquare -- cat /home/ksquare/.ssh/id_rsa.pub
	```

3. Install Docker, you can install it with the following commands:
	```bash
	sudo yum -y install docker-ce
	sudo systemctl start docker
	sudo systemctl enable docker
	sudo usermod -a -G docker ksquare
	sudo -i -u ksquare -- crontab -e
		MAILTO=""
		0 3 * * * /usr/bin/docker system prune -f
	```

4. Install `docker-compose`, you can install it following the instructions from their [latest release](https://github.com/docker/compose/releases/latest).

5. You will find instances of `___REPLACE_WITH_DOMAIN___`, you should get a domain and configure it to point to the server that will host this project, as an alternative, you can register a free one at [Freenom](https://www.freenom.com), just remember that it expires after one year and you'll need to renew it days before it expires.

6. You will find instances of `___REPLACE_WITH_SECRET___`, you should generate a unique secret every time; you can use the following command to generate secrets:
	```bash
	printf "%s\n" $(openssl rand -base64 32 | tr -dc 0-9A-Za-z | head -c 40)
	```

7. You will find instances of `___REPLACE_WITH_FRONTEND_PORT___`, you can generate a random port with the following command:
	```bash
	echo $(($RANDOM % 55535 + 10000))
	```

8. Install nginx, you can install it with the following commands:
	```bash
	sudo yum -y install nginx
	sudo sed -i -E "s/user .+;/user ksquare ksquare;/" /etc/nginx/nginx.conf
	sudo chown -R ksquare:ksquare /var/lib/nginx
	sudo nano /etc/nginx/conf.d/___REPLACE_WITH_DOMAIN___.conf
		server {
			listen 80;
			listen [::]:80;
			server_name ___REPLACE_WITH_DOMAIN___;

			access_log  /home/ksquare/logs/___REPLACE_WITH_DOMAIN___/access.log;
			error_log   /home/ksquare/logs/___REPLACE_WITH_DOMAIN___/error.log;

			location / {
				proxy_pass http://localhost:___REPLACE_WITH_FRONTEND_PORT___/;
				proxy_set_header X-Real-IP $remote_addr;
			}

			location ~ ^/___REPLACE_WITH_SECRET___(/.+\.sh)$ {
				root /home/ksquare/scripts/___REPLACE_WITH_DOMAIN___;
				fastcgi_param SCRIPT_FILENAME $document_root$1;
				fastcgi_param BASH_ENV /home/ksquare/.bashrc;
				include fastcgi_params;
				fastcgi_pass unix:/var/run/fcgiwrap.socket;
			}
		}
	sudo mkdir -p /home/ksquare/logs/___REPLACE_WITH_DOMAIN___ /home/ksquare/scripts/___REPLACE_WITH_DOMAIN___
	sudo service nginx restart
	```

9. Install FCGI Wrap, you can install it with the following commands:
	```bash
	sudo yum -y install fcgiwrap spawn-fcgi
	sudo nano /etc/sysconfig/spawn-fcgi
		FCGI_SOCKET=/var/run/fcgiwrap.socket
		FCGI_PROGRAM=/usr/sbin/fcgiwrap
		FCGI_USER=ksquare
		FCGI_GROUP=ksquare
		FCGI_EXTRA_OPTIONS="-M 0700"
		OPTIONS="-u $FCGI_USER -g $FCGI_GROUP -s $FCGI_SOCKET -S $FCGI_EXTRA_OPTIONS -F 1 -P /var/run/spawn-fcgi.pid -- $FCGI_PROGRAM"
	sudo chkconfig --levels 235 spawn-fcgi on
	sudo /etc/init.d/spawn-fcgi start
	```

10. Switch to the `ksquare` user:
	```bash
	sudo su ksquare
	```

11. Clone the project and keep track of the path where it was created, to replace the instances of `___REPLACE_WITH_PATH___`, you should also replace the instances of `___REPLACE_WITH_PROJECT_NAME___`:
	```bash
	git clone git@github.com:ksquarelabsmx/conference-server.git
	```

12. Update the `.bashrc` file from the `ksquare` user with the environment variables from `.env.example`

13. Create the `FCGI Wrap` scripts that will run whenever GitHub triggers an `push` event.
	```bash
	nano /home/ksquare/scripts/___REPLACE_WITH_DOMAIN___/___REPLACE_WITH_PROJECT_NAME___-receive-event.sh
		#!/usr/bin/env bash

		# Repository location
		WORKING_DIR=___REPLACE_WITH_PATH___
		LOG_FILE=/home/ksquare/logs/___REPLACE_WITH_DOMAIN___/___REPLACE_WITH_PROJECT_NAME___-receive-event.log
		SCRIPTS_PATH=$(pwd)

		# FastCGI output
		printf "Content-Type: text/plain\r\n\r\n"
		printf "\n================================================================================\n" >> $LOG_FILE
		echo "Receive \`push\` event from GitHub on `date`..." | tee -a $LOG_FILE
		echo "================================================================================" >> $LOG_FILE
		cd "$WORKING_DIR"
		touch ._updateReceived
		if [ ! -f ._builInProgress ] ; then
			"$SCRIPTS_PATH/___REPLACE_WITH_DOMAIN___/___REPLACE_WITH_PROJECT_NAME___-start-build.sh" &>> $LOG_FILE &
		fi
	chmod +x /home/ksquare/scripts/___REPLACE_WITH_DOMAIN___/___REPLACE_WITH_PROJECT_NAME___-receive-event.sh
	nano /home/ksquare/scripts/___REPLACE_WITH_DOMAIN___/___REPLACE_WITH_PROJECT_NAME___-start-build.sh
		#!/usr/bin/env bash
		if [ ! -d .git ] ; then
			echo "ERROR: This script should not be called directly." >&2
			exit 1;
		fi

		touch ._builInProgress
		while [ -f ._updateReceived ] ; do
			/usr/local/bin/docker-compose down
			git clean -fdX && git clean -fd
			touch ._builInProgress
			git fetch
			git reset --hard origin/master
			/usr/local/bin/docker-compose up --build
		done
		rm ._buildInProgress
	chmod +x /home/ksquare/scripts/___REPLACE_WITH_DOMAIN___/___REPLACE_WITH_PROJECT_NAME___-start-build.sh
	```

14. Create a [Webhook](/ksquarelabsmx/conference-server/settings/hooks) that triggers "Just the `push` event", use the following template for the URL:
	```
	http://___REPLACE_WITH_DOMAIN___/___REPLACE_WITH_SECRET_FROM_NGINX_CONF___/___REPLACE_WITH_PROJECT_NAME___-receive-event.sh
	```

15. Merge a test PR and check if there were errors in `/home/ksquare/logs/___REPLACE_WITH_DOMAIN___/___REPLACE_WITH_PROJECT_NAME___-receive-event.log`.
