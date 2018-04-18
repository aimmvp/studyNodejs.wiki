1. Docker run command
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

2. Web Application v2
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