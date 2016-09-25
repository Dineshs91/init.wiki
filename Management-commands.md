# Nginx

**Configuration files**

1. include /etc/nginx/conf.d/*.conf
2. include /etc/nginx/sites-enabled/* (This is where custom `server` blocks could be found)

**Log files**

1. /var/log/nginx/error.log

| Command | Description |
|---------|-------------|
| `sudo nginx -t` | Validate the nginx configuration |
| `sudo service nginx restart` | Restart nginx |
| `sudo service nginx reload` | Reloads the latest configuration changes |

# Rabbitmq
| Command | Description |
|---------|-------------|
| `sudo rabbitmq-server` | Start rabbitmq server. |
| `sudo rabbitmqctl list_queues`| List all queues with the message count. |
| `sudo rabbitmqctl list_queues name messages consumers` | List all queues with messages along with the no. of consumers. |
| `sudo rabbitmqctl status` | Status of the queue. |
| `watch -n 3 sudo rabbitmqctl list_queues` | Use linux's `watch` cmd to display status which updates periodically |

**_Warning_**:
Do not use these commands, if you don't know what you are doing.

| Commands | Description |
|----------|-------------|
| `sudo rabbitmqctl stop_app` | Stop rabbitmq server. |
| `sudo rabbitmqctl reset` | Reset all the conf and settings. |
| `sudo rabbitmqctl start_app` | Start the server back. |
| `sudo rabbitmqctl purge_queue celery` | Purge/remove all messages from queue named `celery` |

# Celery
| Command | Description |
|---------|-------------|
| `celery -A blog status` | Status of celery workers |
| `celery -A blog inspect stats` | Stats |
| `celery -A blog inspect active` | Inspect active task |
| `celery -A blog worker` | Start a worker |

**_Warning_**:
There is no undo for `purge` operation, and messages will be permanently deleted!
Don't use it, if you don't know what you are doing.

| Command | Description |
|---------|-------------|
| `celery -A blog purge` | Purge the queue |

# Postgres
| Command (local) | Command (staging)  | Description |
|---------|-------------|------------|
| `dropdb development` | `sudo -u postgres dropdb staging` | Delete database |
| `createdb development` | `sudo -u postgres createdb staging` | Create database |
| `pg_dump development > dump.sql` | `pg_dump staging > dump.sql` | Take a dump of specified db |
| `psql development < dump.sql` | `psql staging < dump.sql` | Import dump into db |
