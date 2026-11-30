# FastAPI 싱글턴 의존성 관리 — lru_cache · lifespan · DI 컨테이너

> 참조
> - [FastAPI — Lifespan Events](https://fastapi.tiangolo.com/advanced/events/)
> - [arq — Startup & Shutdown](https://arq-docs.helpmanual.io/)
> - [Architecture Patterns with Python (Cosmic Python) — 13. Dependency Injection (and Bootstrapping)](https://www.cosmicpython.com/book/chapter_13_dependency_injection.html) — `bootstrap.py`로 의존성 생성을 한곳에 모으는 구조

## 왜 싱글턴이 필요한가

`Depends()`의 캐시(`use_cache=True`)는 **한 요청 안에서만** 유효합니다. 요청이 바뀌면 의존성 함수가 다시 실행됩니다.

```python
def get_llm_client() -> AsyncAnthropic:
    return AsyncAnthropic()   # 요청마다 새 클라이언트 → 커넥션 풀 재사용 불가
```

HTTP 클라이언트, DB 엔진처럼 커넥션 풀을 가진 객체는 앱 전체에서 하나만 만들어 재사용해야 합니다. 스프링과 달리 FastAPI에는 싱글턴 스코프를 관리하는 DI 컨테이너가 없으므로 직접 구성해야 합니다.

## 싱글턴 구현 방식 3가지

1. **`@lru_cache`** — 의존성 함수의 결과를 프로세스 수명 동안 캐시
2. **lifespan + `app.state`** — 앱 시작 시 생성해 `app.state`에 보관하고, 종료 시 정리
3. **서드파티 DI 컨테이너** — dependency-injector, dishka 등으로 스프링처럼 스코프를 선언

| | ① `@lru_cache` | ② lifespan + `app.state` | ③ DI 컨테이너 |
|---|---|---|---|
| 생성 시점 | 첫 호출 시 | 앱 시작 시 | 설정에 따라 |
| 설정 오류 발견 | 첫 요청에서 | 앱 시작 시 | 설정에 따라 |
| 종료 처리 | 불가 | `yield` 뒤에서 | 지원 |
| FastAPI 밖(worker 등) | 그대로 호출 | 프로세스별로 따로 생성 | 프로세스별로 따로 생성 |
| 추가 라이브러리 | 없음 | 없음 | 필요 |
| 적합한 대상 | Settings | HTTP·DB·LLM 클라이언트 | 큰 서비스 계층 |

## 예제 구조

```
app/
├── config.py        # Settings
├── bootstrap.py     # 객체 생성 로직 (②, worker 공용)
├── main.py          # FastAPI app + lifespan
├── deps.py          # Depends용 함수
├── routers/chat.py
└── worker.py        # arq worker
```

---

## ① `@lru_cache`

인자 없는 함수에 `@lru_cache`를 붙이면 처음 한 번만 실행되고, 이후에는 같은 객체를 반환합니다.

**`app/config.py`**

```python
from functools import lru_cache
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    anthropic_api_key: str


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

**`app/deps.py`**

```python
from functools import lru_cache
from typing import Annotated

from anthropic import AsyncAnthropic
from fastapi import Depends

from .config import get_settings


@lru_cache
def get_llm_client() -> AsyncAnthropic:
    return AsyncAnthropic(api_key=get_settings().anthropic_api_key)


LLMClient = Annotated[AsyncAnthropic, Depends(get_llm_client)]
```

**`app/routers/chat.py`**

```python
from ..deps import LLMClient

@router.post("/chat")
async def chat(req: ChatRequest, client: LLMClient):
    ...
```

```
첫 요청:  get_llm_client() 실행 → 클라이언트 생성 → 캐시 저장
이후 요청: 캐시에서 같은 인스턴스 반환
```

**특징**
- 첫 호출 시 생성되므로, API 키 누락 같은 오류도 첫 요청에서야 드러납니다.
- 인자가 캐시 키가 되므로 인자 없는 함수로 만듭니다.
- 함수 실행 자체를 잠그지 않으므로, 캐시가 차기 전에 동시 요청이 오면 두 번 생성될 수 있습니다.
- 클라이언트를 닫을 지점이 없습니다.

---

## ② lifespan + `app.state`

앱 시작 시 만들고 종료 시 닫습니다. 스프링 빈의 생성과 `@PreDestroy`에 해당합니다.

**`app/bootstrap.py`** — 생성 로직 (API 서버와 worker가 공유). [Cosmic Python](https://www.cosmicpython.com/book/chapter_13_dependency_injection.html)의 composition root(bootstrap script) 개념을 따랐습니다.

```python
from anthropic import AsyncAnthropic
from .config import Settings


def build_llm_client(settings: Settings) -> AsyncAnthropic:
    return AsyncAnthropic(api_key=settings.anthropic_api_key)
```

**`app/main.py`** — 보관과 종료

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

from .bootstrap import build_llm_client
from .config import get_settings


@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.llm_client = build_llm_client(get_settings())   # 시작 시 생성
    yield
    await app.state.llm_client.close()                        # 종료 시 정리


app = FastAPI(lifespan=lifespan)
```

**`app/deps.py`** — `app.state`는 타입이 `Any`이므로 여기서 타입을 붙입니다

```python
from typing import Annotated

from anthropic import AsyncAnthropic
from fastapi import Depends, Request


def get_llm_client(request: Request) -> AsyncAnthropic:
    return request.app.state.llm_client


LLMClient = Annotated[AsyncAnthropic, Depends(get_llm_client)]
```

라우터 코드는 ①과 같습니다. `deps.py`만 바뀝니다.

---

## worker에서는 arq `ctx`

API 서버(`uvicorn app.main:app`)와 arq worker(`arq app.worker.WorkerSettings`)는 **별개의 프로세스**입니다. worker에서는 lifespan이 실행되지 않고 `Request`도 없으므로 `app.state`에 접근할 수 없습니다.

arq에는 lifespan에 해당하는 훅이 있고, `ctx` dict가 `app.state` 역할을 합니다.

| FastAPI | arq |
|---|---|
| lifespan `yield` 이전 | `on_startup` |
| lifespan `yield` 이후 | `on_shutdown` |
| `request.app.state.xxx` | `ctx["xxx"]` |

**`app/worker.py`**

```python
from .bootstrap import build_llm_client
from .config import get_settings


async def startup(ctx: dict) -> None:
    ctx["llm_client"] = build_llm_client(get_settings())


async def shutdown(ctx: dict) -> None:
    await ctx["llm_client"].close()


async def summarize(ctx: dict, text: str) -> str:
    client = ctx["llm_client"]
    ...


class WorkerSettings:
    functions = [summarize]
    on_startup = startup
    on_shutdown = shutdown
```

`main.py`와 `worker.py`가 같은 `build_llm_client`를 쓰므로 생성 로직이 중복되지 않고, 각 프로세스에 인스턴스가 하나씩 생깁니다.

> ①이라면 worker에서도 `get_llm_client()`를 호출하기만 하면 됩니다. `lru_cache`는 프로세스마다 따로 동작하기 때문입니다.

---

## ③ DI 컨테이너

스프링처럼 컨테이너에 객체와 스코프를 선언합니다. 대표적으로 [dependency-injector](https://python-dependency-injector.ets-labs.org/), [dishka](https://dishka.readthedocs.io/)가 있습니다.

**`app/container.py`** (dependency-injector)

```python
from anthropic import AsyncAnthropic
from dependency_injector import containers, providers


class Container(containers.DeclarativeContainer):
    wiring_config = containers.WiringConfiguration(modules=[".routers.chat"])

    config = providers.Configuration()
    llm_client = providers.Singleton(AsyncAnthropic, api_key=config.anthropic_api_key)
```

**`app/routers/chat.py`**

```python
from dependency_injector.wiring import Provide, inject

@router.post("/chat")
@inject
async def chat(
    req: ChatRequest,
    client: AsyncAnthropic = Depends(Provide[Container.llm_client]),
):
    ...
```

`@inject`, `Provide[...]` 같은 라이브러리 문법이 코드 전반에 퍼지므로, FastAPI에서는 ①·②로 충분한 경우가 많습니다. 객체 간 의존 관계가 복잡해질 때 검토합니다.

---

## 정리

| 대상 | 방식 |
|---|---|
| Settings처럼 가볍고 닫을 필요 없는 객체 | ① `@lru_cache` |
| HTTP·DB·LLM 클라이언트처럼 종료 처리가 필요한 객체 | ② lifespan + `app.state` |
| worker에서 쓰는 같은 객체 | arq `on_startup` + `ctx` |
| 의존 관계가 복잡한 서비스 계층 | ③ DI 컨테이너 |
