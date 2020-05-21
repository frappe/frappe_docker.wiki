### Before we begin

It is assumed that following is in production.

- Kubernetes or Docker Swarm.
- Cron Job that takes periodic files and database backup and push it to s3 compatible object storage.

This how-to will show how you can test things locally using docker commands.
Translate it to Kubernetes Jobs and resources as required.


### Steps

1. Clone frappe_docker and switch to directory.
```sh
git clone https://github.com/frappe/frappe_docker.git
cd frappe_docker
```

2. Change environment file, set version to latest stable. e.g. v12.
```sh
cp env-example .env
sed -i -e "s/edge/v12/g" .env
```

3. Start ERPNext Services
```sh
docker-compose \
    --project-name frappebench00 \
    -f installation/docker-compose-common.yml \
    -f installation/docker-compose-erpnext.yml \
    -f installation/erpnext-publish.yml \
    up -d
```

4. Restore backup from cloud
```sh
docker run \
    -e MYSQL_ROOT_PASSWORD=admin \
    -e BUCKET_NAME=my-bucket \
    -e BUCKET_DIR=my-backups \
    -e ACCESS_KEY_ID=my_s3_access_key \
    -e SECRET_ACCESS_KEY=my_s3_secret_key \
    -e ENDPOINT_URL=https://s3.url \
    -e REGION=us-east-1 \
    -v frappebench00_sites-vol:/home/frappe/frappe-bench/sites \
    --network frappebench00_default \
    frappe/erpnext-worker:v12 restore-backup
```

Note: Set ENV variables as per your S3 credentials, bucket name, bucket directory and endpoint url.

5. Run Migration
```sh
docker run \
    -e "MAINTENANCE_MODE=1" \
    -v frappebench00_sites-vol:/home/frappe/frappe-bench/sites \
    --network frappebench00_default \
    frappe/erpnext-worker:v12 migrate
```

6. Rename sites to have suffix `.localhost` for trying out locally

```sh
docker exec -it frappebench00_erpnext-python_1 bash

root@747fcbf988:/home/frappe/frappe-bench/sites# mv erp.site.com erp.site.localhost
```

Visit `http://erp.site.localhost` to try out the update
