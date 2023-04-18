Welcome to the kinesis-gui wiki!

# how to run

### set aws credentials  

기본적으로 aws access key를 사용하고 있어 미리 설정이 필요합니다. 
이미 설정되어 있는 경우 2. 으로 넘어가 주세요

1. 사용하시는 OS에 따라 하위 경로에 credentials 파일을 생성합니다  
mac: ~/.aws/credentials  
window: C:\Users\\{USERNAME}\\.aws\credentials  

2. 하기 예제 파일처럼 credentials 파일에 AWS 키를 채워넣습니다. 

default profile을 사용하기 때문에 반드시 default로 설정되어 있어야 합니다.

ex )
```
[default]  
aws_access_key_id={your key id}  
aws_secret_access_key={your access key}
```

참조: https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html  

### run jar file

1. 최신 실행 파일인 [kinesis-gui-0.0.1-SNAPSHOT.jar](https://github.com/yukyongsoo/kinesis-cli/releases/download/0.0.1-SNAPSHOT/kinesis-gui-0.0.1-SNAPSHOT.jar) 파일을 다운로드 받습니다. 
2. 해당 os의 cli에서 ``` java -jar {jar file path} --server.port=xxxx``` 를 통해 실행합니다  
2.1 이 때 --server.port=xxxx 옵션을 생략하는 경우 기본 포트는 `8080`입니다

### run browser

1. 정상적으로 실행이됬다면 브라우저로 서버를 실행한 포트로 접속합니다 
2. ex) http://localhost:8080 

# FAQ

1. APM 용도로 사용할 수 있나요?  
아니요. 개발자가 이벤트 검색 및 키네시스 정상 적재 확인 및 기타 용도임으로 상시 구동하는 APM 용도로는 적합하지 않습니다

2. event viewer에서 최대 기록가능한 로우수는 몇 개 입니까?  
현재는 성능 상의 이유로 30000개로 고정하고 있습니다. 다만 추후 기능 변경으로 변경될 수 있습니다

3. KCL(kinesis client library) 처럼 dynamo db 권한이 필요한가요?  
아니요. amazon-kinesis-client 를 사용하여 불필요합니다

4. 이벤트가 분명히 존재하는데 보이지 않아요.  
현재는 이벤트 데이터 특정 형식을 지켜야하기 때문에 콘솔로그에서 에러가 발생하지 않는지 확인해주세요.  
추후에 기능추가로 schema less를 지원할 예정입니다

5. Json 말고는 현재 이벤트 형식이 지원되는게 있나요?  
아니요. 현재는 json type만 지원하지만 추후 확장 예정입니다

# upcoming feature

1. monitor consumer metric
2. login by profile to selected
3. support schema less json event data
4. support avro type event data