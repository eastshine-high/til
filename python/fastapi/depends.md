# FastAPI 의존성 주입(Depends) — 동작 원리부터 테스트까지

> 참조
> - [FastAPI — Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/)
> - [FastAPI — Dependencies with yield](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/)
> - [FastAPI — Advanced Dependencies (yield 동작의 버전별 변화)](https://fastapi.tiangolo.com/advanced/advanced-dependencies/)
> - [FastAPI — Testing Dependencies with Overrides](https://fastapi.tiangolo.com/advanced/testing-dependencies/)
> - 관련 노트: [싱글턴 의존성 관리 — lru_cache · lifespan · DI 컨테이너](./singleton-dependency.md)

## 한 줄 정의

`Depends(func)`는 **"이 파라미터 값은 요청이 들어올 때 `func`를 호출해서 얻어 와라"** 라는 선언입니다.

스프링 DI와 가장 큰 차이는 **주입되는 것이 "미리 만들어 둔 객체"가 아니라 "요청마다 호출한 함수의 반환값"** 이라는 점입니다.

| | Spring | FastAPI |
|---|---|---|
| 등록하는 것 | 빈(객체) | 함수 (또는 호출 가능한 클래스) |
| 언제 만들어지나 | 컨테이너 기동 시 (싱글톤 기본) | **요청이 올 때마다** 함수 호출 |
| 스코프 관리 | 컨테이너가 관리 (singleton, prototype, request…) | 없음. 기본은 사실상 request 스코프 |
| 주입 지점 | 생성자, 필드, 세터 | 경로 함수(엔드포인트)와 다른 의존성 함수의 **파라미터** |
| 선언 방법 | `@Component`, `@Bean` | `Depends(func)` |

그래서 "앱 전체에서 하나"인 객체가 필요하면 직접 만들어야 합니다 → [싱글턴 노트](./singleton-dependency.md)

---

## 1. 왜 쓰나 — 엔드포인트마다 반복되는 코드 걷어내기

의존성 없이 쓰면 이렇게 됩니다.

```python
@router.get("/me")
def read_me(authorization: str = Header()):
    token = authorization.removeprefix("Bearer ")
    user = decode_token(token)          # 엔드포인트마다 복붙
    if user is None:
        raise HTTPException(401)
    return user
```

인증, DB 세션, 페이징 파라미터, 설정 읽기 같은 공통 로직을 함수로 빼고, 필요한 곳에서 "이거 주세요"라고 선언만 합니다.

```python
@router.get("/me")
def read_me(user: Annotated[User, Depends(get_current_user)]):
    return user
```

---

## 2. 동작 원리 — FastAPI는 시그니처를 읽는다

FastAPI는 앱이 시작될 때 각 경로 함수의 **시그니처(파라미터 이름, 타입 힌트, 기본값)** 를 분석해서 "이 엔드포인트를 실행하려면 무엇이 필요한가"를 트리로 만들어 둡니다.

핵심은 **의존성 함수도 경로 함수와 똑같은 규칙으로 파라미터를 해석한다**는 점입니다. 그래서 의존성 함수도 query, path, header, body를 받을 수 있고, 다른 의존성을 받을 수도 있습니다.

### 예제

**`app/deps.py`**

```python
from typing import Annotated

from fastapi import Depends, Header, HTTPException
from sqlalchemy.orm import Session

from .db import SessionLocal


def get_db():                                       # (A) 요청마다 세션 하나
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()


DbDep = Annotated[Session, Depends(get_db)]


def get_current_user(
    db: DbDep,                                      # (A)에 의존
    authorization: Annotated[str, Header()],        # 헤더에서 직접 읽음
) -> User:
    user = find_user_by_token(db, authorization.removeprefix("Bearer "))
    if user is None:
        raise HTTPException(status_code=401)
    return user


CurrentUser = Annotated[User, Depends(get_current_user)]
```

**`app/routers/orders.py`**

```python
from ..deps import CurrentUser, DbDep


@router.get("/orders")
def list_orders(user: CurrentUser, db: DbDep, limit: int = 20):
    return order_service.list_orders(db, user.id, limit)
```

### 요청이 들어오면 일어나는 일

```
GET /orders?limit=10   Authorization: Bearer abc

1. list_orders의 의존성 트리를 펼친다
       list_orders
       ├── user  ← get_current_user
       │          ├── db  ← get_db
       │          └── authorization ← Header
       ├── db    ← get_db          (같은 함수 → 캐시된 값 재사용)
       └── limit ← query
2. 잎부터 실행: get_db() → yield 직전까지 실행해 세션 획득
3. get_current_user(db=세션, authorization="Bearer abc")
4. list_orders(user=..., db=같은 세션, limit=10)
5. 응답 전송
6. get_db의 yield 뒤(finally) 실행 → 세션 close
```

- 의존성에서 `HTTPException`을 던지면 경로 함수는 **실행되지 않습니다.** 인증 실패를 이렇게 처리합니다.
- 의존성 함수가 받는 query/header 파라미터는 **OpenAPI 문서에도 자동으로 나타납니다.** `/docs`에서 `/orders`에 `Authorization` 헤더 입력칸이 생기는 이유입니다.

---

## 3. `Annotated` 별칭 — 권장 작성법

```python
# 옛 방식 — 기본값 자리에 Depends
def list_orders(user: User = Depends(get_current_user)): ...

# 권장 — Annotated + 별칭
CurrentUser = Annotated[User, Depends(get_current_user)]
def list_orders(user: CurrentUser): ...
```

- 타입(`User`)과 주입 방법(`Depends(...)`)을 한 이름에 묶어 **모든 라우터가 같은 별칭을 공유**합니다.
- 이 별칭은 테스트의 override와도 관련이 있습니다 (→ 8번의 함정).

---

## 4. 의존성의 종류

### 4-1. 일반 함수 (`return`)

값을 계산해서 돌려주기만 합니다. 페이징 파라미터 묶기, 현재 유저 조회 등.

```python
def pagination(page: int = 1, size: int = 20) -> dict:
    return {"offset": (page - 1) * size, "limit": size}
```

### 4-2. 클래스

FastAPI는 **"호출 가능한 것"** 이면 무엇이든 의존성으로 씁니다. 클래스도 호출하면 인스턴스가 나오므로 의존성이 됩니다. `__init__`의 파라미터가 query로 해석됩니다.

```python
class Pagination:
    def __init__(self, page: int = 1, size: int = 20):
        self.offset = (page - 1) * size
        self.limit = size


PageDep = Annotated[Pagination, Depends()]   # 타입과 같으면 Depends() 안을 비워도 됨
```

### 4-3. `yield` 의존성 — 준비하고, 끝나면 정리

`return` 대신 `yield`를 쓰면 **yield 앞은 준비, yield 뒤는 정리**가 됩니다. DB 세션, 파일, 락처럼 "쓰고 나면 닫아야 하는 것"에 씁니다. Python의 `with` 문을 FastAPI가 대신 열고 닫아 준다고 보면 됩니다.

```python
def get_db():
    db = SessionLocal()
    try:
        yield db          # ← 여기서 경로 함수로 넘어감
    finally:
        db.close()        # ← 요청 처리 후 실행
```

#### 정리 코드는 언제 실행되나 (버전 주의)

| FastAPI 버전 | yield 뒤 코드 실행 시점 |
|---|---|
| ~ 0.105.x | 응답 전송 후 (백그라운드 태스크가 끝난 뒤) |
| 0.106.0 ~ 0.117.x | 경로 함수가 끝난 직후, **응답 전송 전** |
| 0.118.0 이후 기본값 | **응답 전송 후** |
| 0.121.0 이후 `Depends(get_db, scope="function")` | 경로 함수가 끝난 직후, **응답 전송 전** |

기본값(`scope="request"`)이 "응답 전송 후"라는 점이 실무에서 중요합니다.

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
        db.commit()       # ⚠️ 기본값에서는 응답이 이미 나간 뒤 실행
    except Exception:
        db.rollback()
        raise
    finally:
        db.close()
```

이렇게 짜면 **커밋이 실패해도 클라이언트는 이미 200을 받은 상태**입니다. 해결 방법은 둘 중 하나입니다.

- 커밋은 서비스나 경로 함수 안에서 명시적으로 하고, 의존성은 세션을 열고 닫기만 한다 (가장 흔함)
- 0.121.0 이상이면 `Depends(get_db, scope="function")`으로 응답 전에 정리 코드를 실행한다

#### `except`로 잡았으면 다시 `raise`

경로 함수에서 난 예외는 yield 지점으로 되던져집니다. `except`에서 잡고 다시 던지지 않으면 FastAPI가 예외를 알 수 없어 에러 처리가 꼬입니다. **롤백 같은 정리만 하고 반드시 `raise`** 합니다. 정리만 필요하면 `finally`만 쓰는 것이 가장 안전합니다.

---

## 5. 캐시 — "한 요청 안에서 한 번만"

같은 요청의 의존성 트리에 같은 함수가 여러 번 나와도 **한 번만 실행되고 결과를 공유**합니다 (`use_cache=True`가 기본값).

위 예제에서 `get_current_user`도 `get_db`를 받고 `list_orders`도 `get_db`를 받지만, 세션은 하나만 만들어집니다. 그래서 **같은 요청 안에서는 모두 같은 트랜잭션**에 참여합니다.

```python
Depends(get_db)                    # 기본: 요청 안에서 캐시
Depends(get_db, use_cache=False)   # 쓸 때마다 새로 실행 (거의 쓸 일 없음)
```

⚠️ 이 캐시는 **요청이 끝나면 사라집니다.** 다음 요청에서는 다시 실행됩니다. 요청 사이에 객체를 재사용하려면 `@lru_cache`나 lifespan을 써야 합니다 → [싱글턴 노트](./singleton-dependency.md)

| | `Depends` 캐시 | `@lru_cache` | lifespan + `app.state` |
|---|---|---|---|
| 범위 | **요청 하나** | 프로세스 수명 | 프로세스 수명 |
| 예 | DB 세션, 현재 유저 | Settings | DB 엔진, HTTP·LLM 클라이언트 |

---

## 6. `def` vs `async def` 의존성 — 실행되는 곳이 다르다

경로 함수와 같은 규칙입니다.

| 의존성 정의 | 실행 위치 | 블로킹 코드(`requests`, 동기 DB 드라이버, `time.sleep`) |
|---|---|---|
| `def` | **스레드풀**에서 실행 | 괜찮음 (스레드 하나만 막힘) |
| `async def` | **이벤트 루프**에서 직접 실행 | ❌ 이벤트 루프 전체가 멈춤 → 모든 요청이 느려짐 |

- 동기 SQLAlchemy 세션을 쓰는 `get_db`는 `def`로 둡니다. `async def`로 바꾸면 안 됩니다.
- `async def` 의존성에서는 `await` 가능한 라이브러리(`httpx.AsyncClient`, `AsyncSession` 등)만 씁니다.
- `def` 의존성은 **여러 스레드에서 동시에 실행될 수 있습니다.** `@lru_cache` 싱글턴이 첫 요청이 몰릴 때 두 번 생성될 수 있는 이유가 이것입니다.
- `async def` 함수에 `@lru_cache`를 붙이면 객체가 아니라 **코루틴 객체가 캐시**됩니다. 두 번째 호출부터 이미 끝난 코루틴을 다시 await하게 되어 `RuntimeError`가 납니다. 싱글턴용 `@lru_cache` 함수는 `def`로 만듭니다.

---

## 7. 붙일 수 있는 위치 — 값이 필요 없을 때

인증 확인처럼 **반환값은 필요 없고 실행만 되면 되는** 의존성은 `dependencies=[...]`에 넣습니다.

```python
# 엔드포인트 하나
@router.delete("/orders/{id}", dependencies=[Depends(require_admin)])
def delete_order(id: int): ...

# 라우터 전체
router = APIRouter(prefix="/admin", dependencies=[Depends(require_admin)])

# 앱 전체
app = FastAPI(dependencies=[Depends(verify_api_key)])
```

스프링으로 치면 인터셉터나 Security 필터 체인의 일부를 선언적으로 거는 것과 비슷합니다. 다만 의존성은 **라우팅이 끝난 뒤 특정 엔드포인트에 대해서** 실행되고, 미들웨어는 **모든 요청에 대해** 라우팅 전에 실행된다는 차이가 있습니다.

| | 의존성 (`dependencies=[...]`) | 미들웨어 |
|---|---|---|
| 적용 범위 | 엔드포인트, 라우터, 앱 단위로 선택 | 모든 요청 |
| 경로 파라미터·바디 접근 | 가능 | 불가 (원시 요청만) |
| OpenAPI 반영 | 반영됨 | 안 됨 |
| 예 | 인증, 권한, 테넌트 확인 | 로깅, CORS, 요청 ID, 응답 시간 측정 |

---

## 8. 테스트 — `dependency_overrides`

### 기본 사용법

`app.dependency_overrides`는 **"원래 함수 → 대신 호출할 함수"** 딕셔너리입니다. 테스트에서 DB, 외부 API, 인증을 바꿔 끼웁니다.

**`tests/conftest.py`**

```python
import pytest
from fastapi.testclient import TestClient

from app.deps import get_current_user, get_db
from app.main import app


@pytest.fixture
def client():
    app.dependency_overrides[get_db] = lambda: test_session
    app.dependency_overrides[get_current_user] = lambda: User(id=1, name="tester")
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()     # ⚠️ 다음 테스트에 새지 않게 반드시 정리
```

- override 함수도 의존성이라 `yield`를 쓰거나 다른 의존성을 받을 수 있습니다.
- `get_current_user`를 바꾸면 그 아래 의존성(`get_db`, `Header`)은 **아예 실행되지 않습니다.** 트리째로 갈아 끼우는 것입니다.
- `app` 객체가 모듈 전역이므로 `clear()`를 빠뜨리면 다른 테스트 파일까지 영향을 받습니다.

### 함정: 래퍼 함수를 끼우면 override가 안 먹는다

override의 키는 **`Depends()`에 넘긴 바로 그 함수 객체**입니다.

```python
# app/routers/chat.py
def _llm_dep() -> LLMClient:            # 라우터 안에 만든 래퍼
    return get_llm_client()             # 그냥 일반 함수 호출

@router.post("/chat")
async def chat(client: Annotated[LLMClient, Depends(_llm_dep)]): ...
```

```python
# tests/
app.dependency_overrides[get_llm_client] = lambda: MockLLMClient()   # ❌ 효과 없음
app.dependency_overrides[_llm_dep] = lambda: MockLLMClient()         # ✅
```

FastAPI가 아는 의존성은 `_llm_dep`뿐입니다. 그 안에서 `get_llm_client()`를 직접 호출하는 건 평범한 파이썬 호출이라 가로챌 수 없습니다. 래퍼가 라우터마다 있으면 override도 라우터 수만큼 해야 합니다.

→ 해결: 래퍼를 만들지 말고 **`deps.py`의 `Annotated` 별칭 하나를 모든 라우터가 공유**합니다.

```python
# app/deps.py
LLMDep = Annotated[LLMClient, Depends(get_llm_client)]
```

### 함정: lifespan은 `with` 안에서만 돈다

```python
with TestClient(app) as client:   # ✅ lifespan 실행 → app.state.llm_client 생성됨
    client.post("/chat", ...)

client = TestClient(app)          # ❌ lifespan 안 돎
client.post("/chat", ...)         #    → app.state.llm_client 없음 → AttributeError (override 안 했다면)
```

lifespan + `app.state`로 싱글턴을 만든 경우, 테스트에서는 `with TestClient(app)`로 쓰거나 `get_llm_client`를 override합니다.

### `@lru_cache` 싱글턴과 테스트

- 라우터 테스트는 위처럼 `dependency_overrides[get_llm_client]`로 바꾸면 캐시와 무관합니다.
- 다만 테스트에서 **환경변수를 바꾼 뒤 `get_settings()`를 직접 다시 읽어야 한다면** `get_settings.cache_clear()`가 필요합니다. 첫 호출 때 캐시된 `Settings`가 계속 반환되기 때문입니다. 이 Settings로 만든 다른 `@lru_cache` 객체(`get_llm_client`)도 같이 `cache_clear()` 해야 합니다.

---

## 9. 서비스 계층에는 `Depends`를 퍼뜨리지 않는다

`Depends`는 **FastAPI가 경로 함수를 호출할 때만** 동작합니다. 서비스 함수에 `Depends`를 써도 아무도 해석해 주지 않습니다.

```python
# ❌ 서비스에서 Depends — worker나 CLI에서 호출하면 Depends 객체가 그대로 들어옴
def list_orders(db: Session = Depends(get_db)): ...

# ✅ 경로 함수가 주입받아 인자로 넘긴다
@router.get("/orders")
def list_orders_api(db: DbDep, user: CurrentUser):
    return order_service.list_orders(db, user.id)

# app/services/order_service.py — FastAPI import 없음
def list_orders(db: Session, user_id: int) -> list[Order]: ...
```

- **경로 함수(엔트리포인트)까지만 `Depends`**, 그 아래는 평범한 인자 전달입니다.
- 서비스는 FastAPI 없이 테스트할 수 있고, arq worker에서도 그대로 호출할 수 있습니다.
- 스프링의 생성자 주입 대신 **함수 인자로 명시적으로 넘기는** 것이 파이썬 쪽 관례입니다.

---

## 10. 프로세스와 워커 — "하나"의 범위

```bash
uvicorn app.main:app --workers 4
# 또는
gunicorn app.main:app -k uvicorn.workers.UvicornWorker -w 4
```

워커 4개 = **메모리를 공유하지 않는 프로세스 4개**입니다.

- `@lru_cache`, `app.state`로 만든 "싱글턴"은 **워커마다 하나씩, 총 4개** 생깁니다. 커넥션 풀 크기를 정할 때 `풀 크기 × 워커 수`로 계산해야 하는 이유입니다.
- 요청 스코프 의존성(DB 세션 등)은 워커와 상관없이 요청마다 만들어집니다.
- arq worker 같은 별도 프로세스에서는 FastAPI 앱도 lifespan도 없으므로 `Depends`가 동작하지 않습니다 → [싱글턴 노트의 worker 섹션](./singleton-dependency.md)

---

## 정리

| 하고 싶은 것 | 방법 |
|---|---|
| 공통 로직을 엔드포인트에 주입 | `Annotated[T, Depends(func)]` 별칭을 `deps.py`에 두고 공유 |
| 쓰고 나서 닫아야 하는 자원 (요청 단위) | `yield` 의존성 + `finally` |
| 정리 코드를 응답 전에 실행 | 커밋은 서비스에서 명시적으로, 또는 `Depends(..., scope="function")` (0.121.0+) |
| 반환값 없이 검사만 | `dependencies=[Depends(...)]` (엔드포인트·라우터·앱) |
| 앱 전체에서 하나만 | `@lru_cache` 또는 lifespan + `app.state` → [싱글턴 노트](./singleton-dependency.md) |
| 테스트에서 교체 | `app.dependency_overrides[원래함수] = 대체함수`, 끝나면 `clear()` |
| 블로킹 코드를 쓰는 의존성 | `def`로 정의 (스레드풀) |

---

## 면접에서 이렇게 답한다

**Q. `Depends`는 어떻게 동작하나요?**
FastAPI가 시작할 때 경로 함수 시그니처를 분석해 의존성 트리를 만들고, 요청이 오면 잎부터 함수를 호출해 그 반환값을 파라미터로 넣어 줍니다. 의존성 함수도 경로 함수와 같은 규칙으로 query, header, body, 다른 의존성을 받을 수 있습니다. 같은 요청 안에서 같은 의존성은 한 번만 실행되고 결과를 공유합니다.

**Q. 스프링 DI와 무엇이 다른가요?**
스프링은 컨테이너가 객체를 미리 만들어 스코프를 관리하지만, FastAPI의 `Depends`는 요청마다 함수를 호출하는 방식이고 스코프 관리 컨테이너가 없습니다. 그래서 싱글턴이 필요한 객체는 `@lru_cache`나 lifespan + `app.state`로 직접 구성합니다.

**Q. `yield` 의존성은 언제 쓰나요?**
DB 세션처럼 요청이 끝나면 정리해야 하는 자원에 씁니다. yield 앞에서 준비하고 뒤에서 정리합니다. 0.118.0 이후 기본값에서는 정리 코드가 응답 전송 후에 실행되므로, 커밋을 정리 코드에 두면 커밋 실패가 클라이언트에 전달되지 않습니다. 그래서 커밋은 서비스에서 명시적으로 하거나 `scope="function"`을 씁니다.

**Q. 테스트에서 의존성은 어떻게 바꾸나요?**
`app.dependency_overrides`에 원래 함수를 키로, 대체 함수를 값으로 넣습니다. 키는 `Depends()`에 넘긴 함수 객체 자체라서, 래퍼 함수를 거치면 안쪽 함수는 바꿀 수 없습니다. 그래서 `Annotated` 별칭 하나를 공유합니다. 테스트가 끝나면 `clear()`로 정리합니다.

**Q. `async def` 의존성에서 동기 DB 드라이버를 쓰면?**
`async def`는 이벤트 루프에서 직접 실행되므로 블로킹 호출이 루프 전체를 멈춰 모든 요청이 느려집니다. 동기 드라이버를 쓰는 의존성은 `def`로 정의해 스레드풀에서 돌게 합니다.

**Q. 워커를 4개 띄우면 싱글턴은 몇 개인가요?**
4개입니다. 워커는 별도 프로세스라 메모리를 공유하지 않으므로, `lru_cache`나 `app.state`로 만든 객체가 워커마다 하나씩 생깁니다. 커넥션 풀 크기도 워커 수를 곱해서 잡아야 합니다.
