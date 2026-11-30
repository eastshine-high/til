# Alembic

- Alembic은 SQLAlchemy 개발자(Mike Bayer)가 만든 **데이터베이스 마이그레이션 도구**이다.
- 코드에서 모델(테이블 구조)을 바꿨을 때, 실제 DB 스키마도 **버전별로 안전하게** 바꿔준다.
- Django의 `migrations`, 자바의 Flyway·Liquibase와 비슷한 역할이다.

[https://alembic.sqlalchemy.org/](https://alembic.sqlalchemy.org/)

## 왜 필요한가

- SQLAlchemy의 `create_all()`은 테이블이 없을 때 새로 만드는 것만 한다.
- 운영 중인 DB에 컬럼을 추가하거나 바꾸려면 변경 이력을 관리하는 도구가 필요하다.
- 즉, **SQLAlchemy로 모델을 정의하고, Alembic으로 그 변경을 DB에 반영**한다.

## 핵심 개념

- **리비전(revision)**: 마이그레이션 하나하나가 파일로 저장되고, 각각 `upgrade()`와 `downgrade()` 함수를 가진다.
- **버전 체인**: 각 리비전은 `down_revision`으로 이전 리비전을 가리켜 연결 리스트처럼 이어진다.
- **`alembic_version` 테이블**: DB에 현재 어느 리비전까지 적용됐는지 기록된다.
- **autogenerate**: SQLAlchemy 모델과 실제 DB를 비교해서 마이그레이션 코드 초안을 자동으로 만든다.

## 기본 사용법

```bash
pip install alembic
alembic init alembic              # 설정 파일(alembic.ini)과 폴더 생성
# alembic.ini에 sqlalchemy.url 설정
# env.py에 target_metadata = Base.metadata 지정 (autogenerate에 필요)

alembic revision --autogenerate -m "add users table"
alembic upgrade head              # 최신 리비전까지 적용
alembic downgrade -1              # 한 단계 되돌리기
alembic current                   # 현재 리비전 확인
alembic history                   # 이력 보기
```

## 마이그레이션 파일 예시

```python
def upgrade():
    op.create_table(
        "users",
        sa.Column("id", sa.Integer, primary_key=True),
        sa.Column("email", sa.String(255), nullable=False, unique=True),
    )

def downgrade():
    op.drop_table("users")
```

## 주의할 점

- **autogenerate를 믿지 말고 검토한다**: 컬럼 이름 변경은 삭제 후 추가로 인식되고, 일부 타입 변경이나 서버 기본값은 놓칠 수 있다.
- **SQLite**: `ALTER`를 제한적으로만 지원해서 `batch_alter_table`을 써야 하는 경우가 있다.
- **head가 여러 개 생길 때**: 여러 브랜치에서 동시에 마이그레이션을 만들면 head가 갈라진다. `alembic merge`로 합친다.
- **비동기 환경**: FastAPI처럼 async를 쓰면 `alembic init -t async`로 async 템플릿을 사용할 수 있다.
