# 시스템 구성도

## Server System Construction
![](https://raw.githubusercontent.com/SweetCase-Cobalto/cloudmodular/main/readme-asset/uml0.png)

### Layer 5 - Application Layer
가장 최상위에 있는 계층으로 클라이언트로부터 요청을 직접 받고 HTTP형식으로 결과값을 클라이언트에게 전달합니다. FastAPI의 API Router가 이 Layer에 해당이 됩니다.
```python
@staticmethod
@auth_router.post(
    path='/token',
    status_code=status.HTTP_201_CREATED)
async def get_token(request: Request):
    try:
        req = await request.json()
    except Exception:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="요청 데이터가 없습니다.")
    ... 생략 ...
```

### Layer 4 - Frontend Manager Layer
Application Layer에서 받아온 요청에 첫 번 째로 대응합니다. Application Layer에서 받아온 Request data를 그대로 받아 이와 관련된 작업을 진행한 후 결과값을 Application에 전달합니다. 예제코드의 ```DataManger```가 이에 포함됩니다.

```python
@storage_router.post(
    path='',
    status_code=status.HTTP_201_CREATED,
    response_model=List[DataInfoRead])
async def create_data(
    request: Request, 
    user_id: int, 
    data_id: int, 
    files: Optional[List[UploadFile]] = None,
):
    # ... 생략 ...
    try:
        # 파일 업로드 또는 디렉토리 생성
        created_datas = DataManager().create(
            token, user_id,
            data_id, files, dirname
        )
    except PermissionError as e:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail='접근 권한이 없습니다.')
    # ... 생략 ...
```

### Layer 3 - Backend Manager Layer

Front Manage Layer의 작업을 보조해주는 역할을 합니다. 주로 세부적인 작업이 필요한 경우에 사용이 되며 Frontend Manager는 하나의 요청에 대한 여러 개의 작업을 수행해야 하는 경우 여러 개의 Backend Manager를 생성해서 작업합니다.

예를 들어 파일 혹은 디렉토리를 삭제해야 하는 경우, 파일일 경우와 디렉토리일 경우에 대해 다르게 접근해야 합니다. 이때 Frontend Manager(StorageManager는) 파일이면 File관련 BackendManager를, 디렉토리면 Directory관련 BackendManager를 생성하여 작업합니다.

```python
class DataManager(FrontendManager):
    # ... 생략 ...

    def destroy(self, token: str, user_id: int, data_id: int):
        # ... 생략 ...
        try:
            # 검색
            target: Optional[DataInfo] = \
                DataDBQuery().read(user_id=user_id, data_id=data_id)
            if not target:
                raise DataNotFound()
            elif target.is_dir: # 디렉토리인 경우
                DataDirectoryCRUDManager().destroy(user_id, data_id)
            else: # 파일인 경우
                DataFileCRUDManager().destroy(user_id, data_id)
        except Exception as e:
            raise 
```

### Layer 2 - Query Layer

여기서부터 직접적으로 리소스에 접근합니다.DB 또는 Storage에 대한 쿼리를 수행하거나, JWT Read/Write 같은 Raw한 작업을 수행할 때 사용합니다.

### Layer 1 - System Layer

어플리케이션이 원만하게 작동을 하는데 사용되는 Layer 입니다. 어플리케이션 안에서 작동되는 데이터 흐름 또는 신호를 제어합니다.
* RDB Connection System
    * DB Connection Instance를 제공해 줍니다.
    * 여러 트래픽이 동시에 많은 Instance를 생성하는 것을 막기 위해 하나의 Instance만 미리 생성한 다음, 필요한 요청에 따라 생성된 Instance만 할당해 줍니다.
    * DatabaseGenerator를 이용해 특정 코드 삽입 없이 여러 형태의 RDB를 연결할 수 있습니다.
* BootLoader
    * 어플리케이션을 부팅할 때 사용됩니다.
    * RDB에 마이그레이션을 진행하거나 실행 전, Admin의 상태를 확인합니다.

### Layer X - Base Layer
* 서드 파티 또는 리소스 레이어 입니다. FastAPI, SQLAlchemy와 RDB, Storage가 있습니다.


## ER Model
![](https://raw.githubusercontent.com/SweetCase-Cobalto/cloudmodular/main/readme-asset/db.png)

* User
    * 사용자 정보 입니다.
    * storageSize는 한 사용자가 사용할 수 있는 최대 용량 입니다.
        * Recursive한 Directory 용량 측정의 성능 고려로 인해 v0.1.0-alpha 버전 까지는 추가가 안된 기능이나, 조만간 추가될 예정입니다.
* DataInfo
    * 생성된 파일 또는 디렉토리에 대한 정보 입니다.
    * ```is_dir```은 디렉토리 여부 입니다.
* DataShared
    * 데이터 공유 관련된 테이블 입니다.
    * ```is_active```는 공유가 활성화 된 여부를 의미하며 ```true```가 되어도 공유 기간이 지나면 어플리케이션은 ```false```로 인식합니다.
    * 공유 기간이 지난지 확인하는 방법은 공유가 시작된 날짜인 ```share_started```와 ```.env```에서 생성된 공유 길이를 이용해서 계산합니다.
* DataTag
    * 특정 데이터에 대한 태그를 다는 데 사용됩니다. 현재 버전에서는 API만 구현되어 있고 Web Service에서는 지원하지 않지만, 차후에 지원될 예정입니다.