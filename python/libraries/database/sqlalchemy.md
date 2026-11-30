# SQLAlchemy

- SQLAlchemy는 파이썬에서 가장 널리 쓰이는 **데이터베이스 툴킷이자 ORM(Object-Relational Mapper)** 이다.
- PostgreSQL, MySQL, SQLite, Oracle, MS SQL Server 등 여러 DB를 **같은 방식의 파이썬 코드로** 다룰 수 있게 해준다.
- 자바로 치면 JDBC + Hibernate(JPA)를 합친 위치에 있다.

[https://docs.sqlalchemy.org/](https://docs.sqlalchemy.org/)

## 두 개의 층

- **Core**: SQL을 파이썬 표현식으로 작성하는 저수준 층이다. 커넥션 관리, 트랜잭션, SQL 생성을 담당한다.
- **ORM**: 테이블을 파이썬 클래스로, 행(row)을 객체로 다루게 해주는 고수준 층이다.
- ORM이 부담스러운 부분은 Core로 내려가거나 `text("SELECT ...")`로 SQL을 그대로 실행할 수 있어서, ORM과 raw SQL을 섞어 쓰기 자연스럽다.

## 기본 사용법 (2.0 스타일)

```python
from sqlalchemy import create_engine, String, select
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, Session

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50))

engine = create_engine("sqlite:///app.db", echo=True)  # echo=True: 실행되는 SQL을 로그로 출력
Base.metadata.create_all(engine)  # 테이블이 없으면 생성

with Session(engine) as session:
    session.add(User(name="동호"))  # INSERT
    session.commit()

    users = session.scalars(select(User).where(User.name == "동호")).all()  # SELECT
```

> 1.x와 2.0은 문법 차이가 크다. `session.query(User)`는 구버전 스타일, `select(User)`는 2.0 스타일이다.

> `create_all()`은 **없는 테이블을 새로 만드는 것**만 한다. 이미 있는 테이블의 변경은 [Alembic](https://github.com/eastshine-high/til/blob/main/python/libraries/database/alembic.md)이 맡는다.

## ORM vs SQL 직접 사용

| | ORM | SQL 직접 사용 |
| --- | --- | --- |
| 주 사용처 | 웹 서비스 CRUD | 데이터 분석, 배치, 복잡한 집계 |
| 장점 | 생산성, 타입 힌트·자동완성, 마이그레이션 도구 연동, SQL 인젝션 방지 | 실행되는 SQL을 완전히 통제, 윈도우 함수·복잡한 조인 표현이 쉬움 |
| 단점 | 생성되는 SQL이 감춰짐, N+1 문제, 메모리 사용량 | 반복 코드가 많고 모델과 쿼리가 따로 놂 |

## N+1 문제

- Hibernate에서 겪는 문제가 그대로 나타난다.
- 게시글 100개를 조회한 뒤 각 글의 작성자에 접근하면 쿼리가 1 + 100번 나간다.
- `selectinload`, `joinedload` 같은 로딩 옵션으로 연관 객체를 미리 가져와서 해결한다.

```python
from sqlalchemy.orm import selectinload

posts = session.scalars(select(Post).options(selectinload(Post.author))).all()
```

## 메모리 사용량

ORM은 같은 데이터를 다뤄도 raw SQL보다 메모리를 더 쓴다.

- **객체 생성 비용**: 행마다 매핑된 객체와 상태 추적용 `InstanceState`가 만들어진다. 파이썬은 객체 하나의 기본 오버헤드가 커서 튜플이나 Row보다 몇 배 무겁다.
- **Identity map**: Hibernate의 1차 캐시처럼 Session 안에서 같은 PK의 객체를 하나로 유지한다.
- **변경 추적**: dirty checking을 위해 속성의 변경 히스토리를 들고 있다.
- **관계 로딩**: eager loading을 걸면 연관 객체까지 한꺼번에 메모리에 올라온다.

> Hibernate와 다른 점: SQLAlchemy의 identity map은 기본적으로 **약한 참조(weak reference)** 로 객체를 들고 있다. 변경이 없는 객체는 코드에서 참조를 놓으면 GC가 수거할 수 있다. 다만 수정됐거나 pending 상태인 객체는 flush 전까지 강하게 잡혀 있다.

### 대량 처리할 때

```python
# 1. yield_per로 나눠서 스트리밍 (Hibernate의 ScrollableResults, fetch size와 비슷)
for user in session.scalars(select(User).execution_options(yield_per=1000)):
    ...

# 2. 엔티티 대신 컬럼만 조회 → ORM 객체가 아닌 가벼운 Row로 받음 (DTO 프로젝션과 같은 발상)
rows = session.execute(select(User.id, User.name)).all()

# 3. 필요한 컬럼만 로딩
from sqlalchemy.orm import load_only
session.scalars(select(User).options(load_only(User.id, User.name)))

# 4. 배치 단위로 Session 정리 (Hibernate의 flush() + clear()와 같은 패턴)
session.commit()
session.expunge_all()

# 5. 대량 INSERT는 객체 대신 dict 리스트로
from sqlalchemy import insert
session.execute(insert(User), [{"name": "a"}, {"name": "b"}])
```

- 웹 요청처럼 요청 하나에 Session 하나를 짧게 쓰는 경우에는 메모리 차이가 크게 문제되지 않는다.
- 수만, 수십만 건을 다루는 배치나 리포트에서만 위 방법이나 Core, raw SQL로 빼는 것이 보통이다.

## 어디에 쓰이나

- **웹 프레임워크의 DB 계층**: FastAPI, Flask에서 주로 사용한다. Flask-SQLAlchemy, SQLModel도 SQLAlchemy 기반이다.
- **pandas**: `read_sql`, `to_sql`이 SQLAlchemy 엔진을 받는다.
- **데이터 파이프라인, 스크립트**에서의 DB 접근.
