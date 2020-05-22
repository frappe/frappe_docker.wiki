Clone frappe_docker and switch directory.

```sh
git clone https://github.com/frappe/frappe_docker.git
cd frappe-bench
```

Symlink commands which run in docker-bench in native frappe-bench

```sh
ln -s ~/frappe_docker/build/common/commands ~/frappe-bench/commands
```

Activate frappe-bench python environment

```sh
. ./env/bin/activate
```

Change to sites directory

```sh
cd sites
```

Rename existing site(s)

```
mv site1.local erp.example.com
```

Run backup command

```sh
WITH_FILES=1 python ../commands/backup.py
```

Set required env variables

```sh
export BUCKET_NAME=bucket-name
export BUCKET_DIR=my-backups
export ACCESS_KEY_ID=access_key
export SECRET_ACCESS_KEY=secret_key
export ENDPOINT_URL=https://cloud.url
export REGION=s3-region
```

Run push backup command

```sh
python ../commands/push_backup.py
```
