### crypto-config template 생성하기
  ```
  $ cd ~/work/src/github.com/hyperledger/fabric
  $ mkdir generated
  $ cd generated
  $ go run ../common/tools/cryptogen/main.go showtemplate > crypto-config.yaml
```

### docker network 만들기
```
$ docker network create qa-test-net
```