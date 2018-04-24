# Docker Container 실행하기

## Docker run command
```
docker run [OPTIONS] IMAGE[LTAG|@DIGEST][COMMAND][ARG...]
```
 - https://docs.docker.com/engine/reference/commandline/run/#options
 ### Options
   * -d : detached mode 흔히 말하는 백그라운드 모드 
   * -p : 호스트와 컨테이너의 포트연결(포워딩) 
   * -v : 호스트와 컨테이너의 디렉토리 연결(마운트, volume)
   * -e : 컨테이너 내에서 사용할 환경변수 설정(environment)
   * --name : 컨테이너 이름 설정 
   * --rm : 프로세스 종료시 컨테이너 자동 제거 
   * -i : Keep STDIN open even if not attached(interactive)
   * -t : Allocate a pseudo-TTY(tty)
   * -it : -i와 -t를 동시에 사용한 것으로 터미널 입력을 위한 옵션 
   * --network : 네트워크 연결 

### sample
```
$ docker run ubuntu:16.04
$ docker run --rm -it ubuntu:16.04 /bin/sh
```

## Web Application v2
 - 호스트 포트를 4568로 바꾸고 2번 태그 이미지를 사용 
 - -e 옵션으로 환경변수 설정 
 - PARAM_NAME : 본인의 이름이나 별명 입력
 - 접속기록을 https://workshop-docker-kr.herokuapp.com/ 에 남김  
```
docker run -d \
   -p 4568:4567 \
   -e ENDPOINT=https://workshop-docker-kr.herokuapp.com/ \
   -e PARAM_NAME=haha \
   subicura/docker-workshop-app:2
```
## Web Aplication v3 
 - PARAM_MESSAGE 추가 
 - image TAG 확인하기 
 - 언어나 환경 상관없이 port, PARAMETER 변수등만 알면 
 ``` 
   docker run -d \
   --rm \
   -p 4568:4567 \
   -e ENDPOINT=https://workshop-docker-kr.herokuapp.com/ \
   -e PARAM_NAME=haha \
   -e PARAM_MESSAGE=SalaryDay
   subicura/docker-workshop-app:3
 ```
## Redis
 - Redis : 메모리기반의 다양한 기능을 가진 스토리지 
 ```
 docker run --name=redis -d -p 1234:6179 redis
 ```

## MySQL
 - https://hub.docker.com 에서 mysql 검색하여 옵션 확인 가능 
 - MYSQL_ALLOW_EMPTY_PASSWORD : Set to yes to allow the container to be started with a blank password for the root user
 - MySQL 실행하기 
 ```
 docker run -d -p 3306:3306 \
   -e MYSQL_ALLOW_EMPTY_PASSWORD=true \
   --name mysql \
   mysql:5.7 
 docker exec -it mysql mysql
 ```
 - database 생성 
 ```
 mysql > create database wp CHARACTER SET utf8;
 ```
 - wp 계정에 권한부여하기 
 ```
 mysql > grant all privileges on wp.* to wp@'%' identified by 'wp';
 mysql > flush privileges;
 mysql > quit
 ```
## exec
 - ```run``` 명령어와 달리 실행중인 도커 컨테이너에 접속할 때 사용 
 - ssh server등을 설치해도 되지만 보안등의 이유로 차단되는 경우도 많음 

## ps
 - Container 목록 확인하기
 - 중지된 컨테이너도 확인하려면 -a 옵션을 붙인다.
 ```
 docker ps
 docker ps -a
 ```
## stop
 - 실행중인 container 중지하기
 - 띄어쓰기를 통해 여러개를 동시에 중지할 수 있음. 
 - ```docker ps``` 로 확인한 CONTAINER ID 의 앞에 3~4 글자나 NAME 을 이용하여 중지 가능 
 ```
 docker stop [OPSTIONS] CONATAINER [CONTAINER...]
 ```
## rm
 - 종료된 컨테이너를 완전히 제거함
 - stop 을 통하여 중지해도 삭제되지는 않음 
 - ```docker ps -a``` 로 확인한 CONTAINER ID 의 앞에 3~4 글자나 NAME 을 이용하여 삭제  가능 
 ```
 docker rm [OPTIONS] CONTAINER [CONTAINER...]
 ```
## logs
 - 컨테이너 로그 보기 
 - -f : Follow log output(새로 생성되는 로그 확인 )
 - --tail : 로그 끝의 몇 줄 확인 가능 
 ```
 docker logs [OPTIONS] CONTAINER
 ``` 
## images
 - Docker 가 다운로드한 이미지 목록 보기
 ```
 docker images [OPTIONS] [REPOSITORY[:TAG]]
 ```
## pull
 - Docker 이미지 다운로드 
 - docker run명령어를 입력하면 이미지가 없을때 자동으로 다운 받음 
 - 같은 태그지만 이미지가 업데이트 도니 경우는 pull 명령어를 통해 새로 다운받을 수 있음 
 ```
 docker pull [OPTIONS] NAME[:TAG|@DIGEST]
 ``` 
 ```
 docker pull ubuntu:16:04
 ```
## rmi
 - docker image 삭제하기 
 - 컨테이너가 실행중인 이미지는 삭제되지 않음
 ```
 docker rmi [OPTIONS] IMAGE [IMAGE...]
 ```
## network create
 - docker container끼리 통신할 수 있는 가상 네트워크를 만듬
 ```
 docker network create [OPTIONS] NETWORK
 ```
 - ```app-network```라는 이름으로 네트워크 만들기
 ```
 docker network create app-network
 ```
## network connect
 - 기존에 생성된 컨테이너에 네트워크를 추가함 
 ```
 docker network connect [OPTIONS] NETWORK CONTAINER
 ```
 - mysql container 에 ```app-network``` 네트워크를 추가 
 ```
 docker network connect app-network mysql
 ```

 ## run with network
  - DB IP 대신 container name 을 이용하여 network 내의 컨테이너에 바로 접근 가능
  - 하나의 컨테이너는 여러개의 network에 속할 수 있으며 ```Docker Swarm``` 같은 클러스터에서  편리하게 사용 가능 
  ```
  docker run -d -p 8000:80 --network=app-network \
         -e WORDPRESS_DB_HOST=mysql \
         -e WORDPRESS_DB_NAME=wp \
         -e WORDPRESS_DB_USER=wp \
         -e WORDPRESS_DB_PASSWORD=wp \
         wordpress
  ``` 
## volume mount(-v)
 - host의 특정 directory 를 컨테이너의 directory 와 연결 
 - container 중지 시 모든 데이터가 삭제 되기 때문에 저장이 필요한 데이터는 반드시 host 와 연결
 ``` docker -v ``` 옵션 사용 
## docker-compose.yml
 - 기존 컨테이너 삭제 
 ```
 docker ps
 docker stop [CONTAINER]
 docker rm [CONTAINER]
 ```
 - yml 파일 작성 
 - 환경변수 및 필요 설정을 변수로 입력 
```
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
      - ./wp:/var/www/html
    ports:
      - "8000:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_PASSWORD: wordpress
```
  - docker-compose 실행 
  ```
  $ docker-compose up
  ```
  - docker-compose 파일명이 다를 경우 ```-f``` 옵션 사용 
  ```
  $ docker-compose -f test.yml up
  ```

# 이미지 만들고 배포하기
 - base image 로 Ubuntu 를 사용하고 Git 을 설치한 이미지 만들기 
 ## Git 설치하기
 ```
 $ docker run -it ubuntu:latest /bin/bash
 # apt-get update
 # apt-get install git
 # git version
 ```
 ### 이미지 만들기 
 ```
 $ docker ps
 $ docker commit [CONTAINER] [IMAGE NAME:TAG]
 $ docker commit 92a ubuntu:git
 $ docker images | grep git
 ```
 ### 새로 만든 이미지로 들어가기
 ```
 $ docker run -it ubuntu:git bash
 # git version
 ```
 ### Dockerfile 로 이미지 만들기 
 - Dockerfile 만들기 
 - 앞에서 했던 작업들을 파일로 만듬
 ```
 FROM ubuntu:latest

 RUN apt-get update
 RUN apt-get install -y git
 ```
 - dockerfile Build 
   * ```-t``` : 이미지 이름 
   * ```.``` : 현재 위치의 Dockerfile 을 이용해서 이미지 만들기 
    ```
    $ docker build -t ubuntu:git02 .
    ```
 - Test
  ```
  $ docker run -it ubuntu:git02 bash
  ```
 - 주요 명령어 
  * FROM : 베이스 이미지 지정 ``` FROM ubuntu:16.04```
  * ADD :파일 추가 ```ADD <현재 디렉토리 아래 추가할 파일><image 안에 파일이 추가될 경로>``` ex) ```ADD data.txt /tmp/data.txt```
  * RUN : 명령어 실행 ```RUN <명령어>```  ex) ```RUN apt-get install -y git```
  * WORKDIR : 작업 디렉터리 변경 ex) ```WORKDIR /tmp```
  * ENV : 환경변수 기본값 지정 ex) ```ENV AWESOME_VAR FOOBAR```
  * EXPOSE : 컨테이너로 실행 시 노출시킬 포트(-p 옵션도 사용해야 함) ```EXPOSE <포트>``` 
  *  CMD : 이미지의 기본 실행 명령어 지정 ```CMD <명령어>```

# 도커 이미지 자동배포
## Jenkins 실행하기
### Jenkins 실행
 - 기본 Jenkins 프로젝트에 docker 와 docker-compose 가 설치된 도커 이미지 사용 
```
docker run -u root --rm -p 8080:8080 --name jenkins \
           -v $(데이터 디렉토리):/var/jenkins_home \
           -v /var/run/docker.sock:/var/run/docker.sock \
           subicura/jenkins:2
```
 - 데이터 디렉토리 : /Users/${USER}/jenkins
 - http://localhost:8080 접속해서 확인