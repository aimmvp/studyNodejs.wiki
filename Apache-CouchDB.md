https://blog.naver.com/gkenq/10184892501
https://ko.wikipedia.org/wiki/%EC%B9%B4%EC%9A%B0%EC%B9%98DB
http://couchdb.apache.org
http://docs.couchdb.org/en/2.0.0/config/

* 관계형DB 와의 차이점
  - Document 지향 NoSQL DB 구조를 갖추고 있으며, 데이터를 JSON 형식으로 한 문서안에 저장
  - Javascript를 쿼리 언어로 사용(MapReduce 사용) 하며, API를 위해 HTTP 사용
* 카우치DB와 MongoDB 와의 차이점
  - CouchDB : HTTP/REST 프로토콜을 사용함으로 별도의 드라이버 불필요  // MongoDB : 별도의 드라이버(Driver) 필요
  - CouchDB : 모든 정보를 문서형태로 저장 // MongoDB : 문서저장소를 관리하는 계층을 줌
  - CouchDB : 쿼리를 View에 대해서만 가능하며, Map-Reduce 함수를 기반으로 작동하며 태생적으로 느림
    // MongoDB : Query 를 사용하여 문서를 빠르게 검색 가능
* CouchDB Docker image 를 Daemon으로 실행
  ```
  docker run -itd \
  --name $name \
  --network="$docker_network" \
  -p $port:5984 \
  -e COUCHDB_USER=admin \
  -e COUCHDB_PASSWORD=admin!@34 \
  -v `pwd`/../provision/production/couchdb/$name/data:/opt/couchdb/data \
  -v `pwd`/../provision/production/couchdb/$name/var/log:/opt/couchdb/var/log \
  hyperledger/fabric-couchdb:$TAG
  ```
* CouchDB Manage Page URL
  - http://[IP]:[PORT]/_utils

* CouchDB 관련 설정
  - peers/run-peer.sh
  ```
  docker run -itd \
  --name ${name} \
  --network="${docker_network}" \
      ...
  -e CORE_LEDGER_STATE_STATEDATABASE=CouchDB \
  -e CORE_LEDGER_STATE_COUCHDBCONFIG_COUCHDBADDRESS=${couchdb}:5984 \
  -e CORE_LEDGER_STATE_COUCHDBCONFIG_USERNAME=admin \
  -e CORE_LEDGER_STATE_COUCHDBCONFIG_PASSWORD=admin!@34 \
  -e CORE_LEDGER_STATE_HISTORYDATABASE=true \
  ```

* chaincode 에서 state 저장 / 조회하기
  - 저장하기 ( https://fabric-shim.github.io/ChaincodeStub.html#putState__anchor )
  ```
  stub.putState(id, values)
  ```
  - 조회하기 ( https://fabric-shim.github.io/ChaincodeStub.html#getState__anchor )
  ```
  stub.getState(id)
  ```
