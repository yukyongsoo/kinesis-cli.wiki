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

# upcoming feature

1. view raw event data
2. monitor consumer metric
3. login by profile to selected
4. stream list search