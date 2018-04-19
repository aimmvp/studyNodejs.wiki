##. Docker run command
```
docker run [OPTIONS] IMAGE[LTAG|@DIGEST][COMMAND][ARG...]
```
 ### Options
   * -d : detached mode 흔히 말하는 백그라운드 모드 
   * -p : 호스트와 컨테이너의 포트연결(포워딩) 
   * -v : 호스트와 컨테이너의 디렉토리 연결(마운트, volume)
   * -e : 컨테이너 내에서 사용할 환경변수 설정(environment)
   * --name : 컨테이너 이름 설정 
   * --rm : 프로세스 종료시 컨테이너 자동 제거 
   * -it : -i와 -t를 동시에 사용한 것으로 터미널 입력을 위한 옵션 
   * --network : 네트워크 연결 

### sample
```
$ docker run ubuntu:16.04
$ docker run --rm -it ubuntu:16.04 /bin/sh
```

##. Web Application v2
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
##. Web Aplication v3 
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
##. Redis
 - Redis : 메모리기반의 다양한 기능을 가진 스토리지 
 ```
 docker run --name=redis -d -p 1234:6179 redis
 ```

##. MySQL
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
##. exec
 - ```run``` 명령어와 달리 실행중인 도커 컨테이너에 접속할 때 사용 
 - ssh server등을 설치해도 되지만 보안등의 이유로 차단되는 경우도 많음 

##. ps
 - Container 목록 확인하기
 - 중지된 컨테이너도 확인하려면 -a 옵션을 붙인다.
 ```
 docker ps
 docker ps -a
 ```
##. stop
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