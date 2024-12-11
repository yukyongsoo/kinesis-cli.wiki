# main view

![home](https://user-images.githubusercontent.com/6404546/233090954-9a7e5e17-9d46-4c83-9238-08526f493df9.PNG)

1. stream list: 가장 왼쪽의 Navigation Bar로써 현재 권한을 가진 스트림 리스트를 불러옵니다.  
1.1 필요한 권한: kinesis:ListStreams
2. event view: 상단 탭을 통해 이벤트 tailing 화면으로 진입합니다  
2.1 필요한 권한: kinesis:ListShards, kinesis:GetShardIterator, kinesis:GetRecords, kinesis:PutRecord
3. monitor view: 상단 탭을 통해 모니터링 화면으로 진입합니다.  
3.1 필요한 권한: cloudwatch:ListMetrics
4. content Part: event view, monitor view의 선택에 따라 컨텐츠가 보여지는 영역입니다

# stream list

![스크린샷 2023-04-17 오후 4 49 43](https://user-images.githubusercontent.com/6404546/232420511-1b2bd261-f5cd-4e5d-bdf3-e528119f0b20.png)

검색할 스트림을 입력한 후 Enter 키를 통해 해당 단어가 들어간 스트림을 검색할 수 있습니다  

# event view

해당 스트림의 이벤트를 준 실시간으로 추적하고 기타 편의 기능을 제공합니다 

## toolbar  
![스크린샷 2024-12-11 오후 4 51 45](https://github.com/user-attachments/assets/01f9f2d1-45aa-4c18-9354-2f9dab542f32)

1. add record: 신규로 스트림에 레코드를 저장하기 위한 다이아로그를 보여줍니다.  
1.1 see [Add Record Dialog](#add-record-dialog)  

2. after time: 특정 날짜, 시간 이후의 이벤트를 전부 검색합니다.  
2.1 현재 시간까지 도달한 경우 계속 추적합니다  
2.2 `trim horizon` 기능과 함께 사용 할 수 없습니다

3. trim horizon: 체크되어있는 경우 스트림이 현재 기록하는 제일 처음부터 검색합니다
3.1. 현재 시간까지 도달한 경우 계속 추적합니다  
3.2. 체크가 해제되는 경우 현재 시간부터 다시 추적을 시작합니다  

4. tailing: 새로운 이벤트가 그려질 때 그리드의 스크롤을 가장 밑으로 계속 이동하여 추적에 용이하게 해줍니다

5. 현재 검색된 이벤트 내용을 CSV 파일로 다운로드 합니다.  
이 때 필터링을 적용한 경우 필터링된 event만 다운로드 합니다

### Add Record Dialog

![스크린샷 2024-12-11 오후 4 53 30](https://github.com/user-attachments/assets/d50db1ca-8fdb-4722-8cf3-deb6913c5a4e)

1. text Area: json 등 다양한 포맷의 문자열 데이터를 입력하여 전송할 수 있습니다
2. send Button: 텍스트 창의 데이터를 현재 선택된 키네시스 스트림으로 전송한다
3. Pretty Json Button: Json 포맷인 경우 읽기 좋도록 텍스트를 정렬한다 
3.1. 올바르지 않은 Json 포맷이면 에러 알림을 보여준다
4. Close Button: 입력 창 닫기

5. 다이아로그 상단을 누른뒤 위치를 이동 할 수 있다
6. 다이아로그 오른쪽 하단 끝에 이동하여 마우스 모양이 바뀌게 되면 창 크기를 조절할 수 있다

## table column description

![column](https://user-images.githubusercontent.com/6404546/233092885-da2c6ca4-ddfe-4d57-9200-e1a7d8d73f50.png)

1. RecordTime: 키네시스에 실제로 등록된 시간을 의미합니다
3. shardId: 이벤트가 기록된 샤드 
4. Seq: 해당 이벤트의 seq (local unique id) 를 의미합니다
7. data: 해당 이벤트 raw 데이터를 `toString()` 으로 표현한 형태입니다

### 컬럼 검색

각 컬럼 아래에 존재하는 입력폼을 통해 검색된 이벤트에 대해 필터링 할 수 있습니다 
기본적으로 like 검색으로 해당 문자열이 존재하는 경우 전부 대상으로 인식합니다 

#### Data field 조합 검색

연산자 조합을 통하여 여러 조건이 필요한 경우 지정할 수 있습니다
공백을 허용하지 않으며 `검색어{연산자}검색어` 형태로 연속해서 입력해야 합니다

1. `&` 연산자: 두 조건을 모두 만족하는 경우 표기 대상으로 인식합니다. ex) `aa&bb`
2. `|` 연산자: 두 조건 중 하나를 만족하는 경우 표기 대상으로 인식합니다. ex) `aa|bb`

## raw data view

![스크린샷 2023-04-17 오후 4 49 15](https://user-images.githubusercontent.com/6404546/232420710-122bf8e2-d351-4bd2-9e6e-f6a6f4ea5051.png)

검색된 개별 이벤트 중 하나를 클릭하는 경우 등장합니다

1. header(title): 현재 이벤트의 시퀀스 값을 나타냅니다
2. content: 현재 이벤트의 raw data를 나타냅니다
3. copy button: 이벤트의 raw data를 클립보드로 복사합니다
4. cancel button: 현재 창을 닫습니다. 바깥 범위 중 아무곳을 클릭해도 동일한 동작을 합니다

# monitor view

cloud watch에 등록된 메트릭 중 스트림과 관련된 메트릭을 수집하여 보여줍니다  
관련 권한이 없거나 데이터가 없는 경우 데이터가 표기되지 않습니다

![monitorView](https://user-images.githubusercontent.com/6404546/232234985-9794659e-f247-4fa5-ac5c-e180877115a3.PNG)
