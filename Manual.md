# main view

![mainView](https://user-images.githubusercontent.com/6404546/232234947-d5e7b49c-cb6b-4234-91e6-4274bd17c115.PNG)

1. stream list: 현재 권한을 가진 스트림 리스트를 불러옵니다.  
1.1 필요한 권한: kinesis:ListStreams
2. event view: 이벤트 tailing 화면으로 진입합니다  
2.1 필요한 권한: kinesis:ListShards, kinesis:GetShardIterator, kinesis:GetRecords, kinesis:PutRecord
3. monitor view: 모니터링 화면으로 진입합니다.  
3.1 필요한 권한: cloudwatch:ListMetrics
4. content view: 선택된 event or monitor view가 보이는 공간입니다.

# event view

해당 스트림의 이벤트를 준 실시간으로 추적하고 기타 편의 기능을 제공합니다 

## toolbar  

![toolbar](https://user-images.githubusercontent.com/6404546/232234964-a771d852-feba-417f-bbba-1e3584a8e5d8.PNG)

1. `add record`의 버튼을 이용하여 등록할 이벤트를 문자열 형태로 표현하여 입력합니다

2. 입력된 문자열을 해당 스트림에 이벤트로 기록합니다

3. 특정 날짜, 시간 이후의 이벤트를 전부 검색합니다.  
3.1 현재 시간까지 도달한 경우 계속 추적합니다  
3.2 `trim horizon` 기능과 함께 사용 할 수 없습니다

4. 체크되어있는 경우 스트림이 현재 기록하는 제일 처음부터 검색합니다
4.1. 현재 시간까지 도달한 경우 계속 추적합니다  
4.2. 체크가 해제되는 경우 현재 시간부터 다시 추적을 시작합니다  

5. 현재 검색된 내용을 CSV 파일로 다운로드 합니다

## table column  

![column](https://user-images.githubusercontent.com/6404546/232234978-513c0538-b303-45a9-8678-e92af066ab7a.PNG)

1. RecordTime: 키네시스에 실제로 등록된 시간을 의미합니다
2. Time: 이벤트가 기록하고 있는 생성 시간을 의미합니다
3. shardId: 이벤트가 기록된 샤드 
4. Seq: 해당 이벤트의 seq (local unique id) 를 의미합니다
5. eventType: 이벤트에 기록된 type입니다
6. source: 어떤 어플리케이션으로부터 생성 되었는지 의미합니다
7. data: 해당 이벤트 데이터를 `toString()` 으로 표현한 형태입니다

## 컬럼 검색

각 컬럼 아래에 존재하는 입력폼을 통해 검색된 이벤트에 대해 필터링 할 수 있습니다 
기본적으로 like 검색으로 해당 문자열이 존재하는 경우 전부 대상으로 인식합니다 

### Data field 조합 검색

연산자 조합을 통하여 여러 조건이 필요한 경우 지정할 수 있습니다
공백을 허용하지 않으며 `검색어{연산자}검색어` 형태로 연속해서 입력해야 합니다

1. `&` 연산자: 두 조건을 모두 만족하는 경우 표기 대상으로 인식합니다. ex) `aa&bb`
2. `|` 연산자: 두 조건 중 하나를 만족하는 경우 표기 대상으로 인식합니다. ex) `aa|bb`

# monitor view

cloud watch에 등록된 메트릭 중 스트림과 관련된 메트릭을 수집하여 보여줍니다  
관련 권한이 없거나 데이터가 없는 경우 데이터가 표기되지 않습니다

![monitorView](https://user-images.githubusercontent.com/6404546/232234985-9794659e-f247-4fa5-ac5c-e180877115a3.PNG)
