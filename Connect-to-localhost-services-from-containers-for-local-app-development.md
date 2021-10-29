Note: This is required only for Linux docker host due to https://github.com/docker/for-linux/issues/264

Local deployment takes care of quickly setting up a working frappe site. It can be used to build applications that depend on Frappe/ERPNext Rest API. All the requests from locally developed application can be made on erpnext sites served as *.localhost from containers.

There is a challenge when services from container try to connect to app running on localhost. They connect to `localhost`. One such example is Frappe Webhooks. During development of an app that catches frappe webhook, POST requests made from container need to reach app being developed locally.

Add the following docker-compose-localizer.yml to your services with `-f`:

```yaml
version: '3'

services:
  localizer:
    image: registry.gitlab.com/castlecraft/docker-craft/localizer:latest
    environment:
      - API_PORT=3000
    restart: on-failure
```

Example command:

With docker-compose

```sh
# Start services
docker-compose \
    --project-name <project-name> \
    -f installation/docker-compose-common.yml \
    -f installation/docker-compose-erpnext.yml \
    -f development/docker-compose-localizer.yml \
    --project-directory installation up -d

# Publish port
docker-compose \
    --project-name <project-name> \
    -f installation/docker-compose-common.yml \
    -f installation/docker-compose-erpnext.yml \
    -f development/docker-compose-localizer.yml \
    --project-directory installation run --publish 80:80 -d erpnext-nginx
```

Or with docker run

```sh
docker run -d \
  --name localizer \
  -e API_PORT=8800 \
  --restart=on-failure \
  --network frappe_docker_devcontainer_default \
  registry.gitlab.com/castlecraft/docker-craft/localizer:latest
```

This will start a service called `localizer`. It will relay request from container port `8080` to localhost on any port set in `API_PORT`.

Now you can set Webhook URL to `http://localizer:8080/path/to/dev/app/endpoint` and it will relay requests

### Not using separate container

Add following to frappe container from the `.devcontainer/docker-compose.yml`:

```yaml
...
    extra_hosts:
      app1.localhost: 172.17.0.1
      app2.localhost: 172.17.0.1
...
```

This is makes the domain names `app1.localhost` and `app2.localhost` connect to docker host and connect to services running on localhost.
