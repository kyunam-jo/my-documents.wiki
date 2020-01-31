## Docker-compose
### 1. docker-compose 설치
```
$ sudo curl -L "https://github.com/docker/compose/releases/download/1.21.0/docker-compose-$(uname -s)-$(uname -m)" \
-o /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose
$ sudo chown jeff /usr/local/bin/docker-compose (?)
```
### 2. wordpress yml 파일
**작성시 주의사항**
* :(semicolon) 앞은 공백없이 뒤는 공백 1개
* 들여쓰기 간격 중요

```
$ vi docker-compose.yml
version: '2'
services:
    db:
        image: mysql:5.7
        volumes:
            - ./mysql:/var/lib/mysql
        restart: always
        environment:
            MYSQL_ROOT_PASSWORD: wordpress
            MYSQL_DATABASE: wordpress
            MYSQL_USER: wordpress
            MYSQL_PASSWORD: wordpress
    wordpress:
        image: wordpress:latest
        volumes:
            - ./wp:/var/lib/html
        ports:
            - "8000:80"
        restart: always
        environment:
            WORDPRESS_DB_HOST: db:3306
            WORDPRESS_DB_PASSWORD: wordpress
```
### 3. db
```
(wordpress db container에 들어가서)
# mysql -uroot -p
Mysql> create database empdb;
Mysql> show databases;
Mysql> grant all privileges on empdb.* to emp_admin@localhost identified by 'docker_4U' with grant option;
Mysql> flush privileges;
Mysql> exit;
# apt update && apt install git
# git clone https://github.com/datacharmer/test_db.git
# cd test_db
# mysql -u emp_admin -p empdb
Mysql> status;
Mysql> source employees.sql
Mysql> show tables;
Mysql> select * from dept_emp;
```

### 4. Guessbook yml 파일
```
version: '3'
services:
    mongodb:
        image: mongo:4
        ports:
            - "27017:27017"
        restart: always
    backend:
        image: dbgurum/doc-kor:devbackend_v1
        ports:
            - "8887:8887"
        environment:
            PORT: "8887"
            GUESTBOOK_DB_ADDR: "mongodb:27017"
        restart: always
    frontend:
        image: dbgurum/doc-kor:devfrontend_v1
        ports:
            - "8888:8888"
        environment:
            PORT: "8888"
            GUESTBOOK_API_ADDR: "backend:8887"
        restart: always
```
```
# mongo
> show databases;
> show tables;
> db
messages
> db.messages.find()
{ "_id" : ObjectId("5e329a432ad15a3b7ac8d54e"), "name" : "test", "body" : "123", "__v" : 0 }
```