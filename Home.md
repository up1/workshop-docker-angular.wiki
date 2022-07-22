## Steps

1. Pull Base Image :: [NodeJS](https://hub.docker.com/_/node)

```
$docker pull node:16-alpine3.15
```

2. Create Dockerfile
```
FROM node:16-alpine3.15 AS step1
WORKDIR /work
COPY . .
RUN npm install
RUN npm run build #/work/dist/demo-angular

FROM nginx:1.23.1
COPY --from=step1 /work/dist/demo-angular /usr/share/nginx/html

```

3. Create image
```
$docker image build -t test:2.0 .
```

4. Start container
```
$docker container run -p 9999:80 test:2.0
```

## Working with database
```
$docker container run -d \
	-e MYSQL_RANDOM_ROOT_PASSWORD=yes \
	-e MYSQL_DATABASE=demo \
    -e MYSQL_USER=user \
	-e MYSQL_PASSWORD=pass \
    -v xyz:/var/lib/mysql \
	mysql:8.0.29
```