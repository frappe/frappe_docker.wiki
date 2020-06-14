## Setup DNS Configuration

Set DNS config such that site sub-domain and domain name you choose should resolve.

## Add user (run as root)

```sh
# adduser craft
# usermod -aG sudo craft
```

## Install docker (run as root)

```sh
# curl -fsSL https://get.docker.com -o get-docker.sh
# sh get-docker.sh
# usermod -aG docker craft
```

## Install Docker compose (run as root)

```sh
# curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
# chmod +x /usr/local/bin/docker-compose
```

## Clone frappe_docker (run as craft)

```sh
# su - craft
$ git clone https://github.com/frappe/frappe_docker.git
$ cd frappe_docker
```

## Setup Variables (run as craft)

Set these variables as per your need

- change required frappe/erpnext version
- set email address
- set mysql root password
- set site name
- set administrator password for site

```sh
$ cp env-production .env
$ sed -i -e "s/FRAPPE_VERSION=edge/FRAPPE_VERSION=v12.9.4/g" .env
$ sed -i -e "s/ERPNEXT_VERSION=edge/ERPNEXT_VERSION=v12.6.2/g" .env
$ sed -i -e "s/email@example.com/hello@myweb.com/g" .env
$ sed -i -e "s/erp.example.com/erp.myweb.com/g" .env
$ sed -i -e "s/ADMIN_PASSWORD=admin/ADMIN_PASSWORD=supersecret/g" .env
$ sed -i -e "s/MYSQL_ROOT_PASSWORD=admin/MYSQL_ROOT_PASSWORD=longsecretpassword/g" .env
```

## Start Services (run as craft)

```sh
docker-compose --project-name erpnext up -d
```

## Check for site creation

```
docker logs erpnext_site-creator_1 -f
```

visit `https://erp.myweb.com`
