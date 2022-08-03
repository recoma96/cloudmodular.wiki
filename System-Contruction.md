# 시스템 구성도

## System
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
Application Layer에서 받아온 요청에 첫 번 째로 대응합니다.

### Layer 3 - Backend Manager Layer

Front Manage Layer의 작업을 보조해주는 역할을 합니다.

### Layer 2 - Query Layer

### Layer 1 - System Layer

### Layer X - Base Layer


## ER
![](https://raw.githubusercontent.com/SweetCase-Cobalto/cloudmodular/main/readme-asset/db.png)