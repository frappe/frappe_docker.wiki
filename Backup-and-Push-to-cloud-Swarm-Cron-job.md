Install [crazy-max/swarm-cronjob](https://github.com/crazy-max/swarm-cronjob) and then deploy following stack.

```yaml
version: "3.7"

services:
  backup:
    image: frappe/erpnext-worker:v12.10.1
    command: backup
    environment:
      - WITH_FILES=1
    volumes:
      - "sites-vol:/home/frappe/frappe-bench/sites"
    deploy:
      labels:
        - "swarm.cronjob.enable=true"
        - "swarm.cronjob.schedule=0 */3 * * *"
        - "swarm.cronjob.skip-running=true"
      replicas: 0
      restart_policy:
        condition: none
    networks:
      - frappe-network

  push-backup:
    image: frappe/erpnext-worker:v12.10.1
    command: push-backup
    environment:
      - BUCKET_NAME=backups
      - REGION=region
      - ACCESS_KEY_ID=access_id_from_provider
      - SECRET_ACCESS_KEY=secret_access_from_provider
      - ENDPOINT_URL=https://region.storage-provider.com
      - BUCKET_DIR=frappe-bench
    volumes:
      - "sites-vol:/home/frappe/frappe-bench/sites"
    deploy:
      labels:
        - "swarm.cronjob.enable=true"
        - "swarm.cronjob.schedule=30 */3 * * *"
        - "swarm.cronjob.skip-running=true"
      replicas: 0
      restart_policy:
        condition: none
    networks:
      - frappe-network

volumes:
  sites-vol:
    external: true
    name: frappe-bench-v12_sites-vol

networks:
  frappe-network:
    external: true

```

Note:
- In Above stack, `backup` runs every 3 hours and `push-backup` runs 30 min after every `backup` job.
- Change image and tag version as per need.
- Change environment variables as per the bucket credentials.
- Change cron string(s) as per need.
