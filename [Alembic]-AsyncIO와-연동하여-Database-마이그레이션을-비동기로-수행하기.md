Alembic은 기본적으로 비동기 DB 마이그레이션을 지원하지 않는다.

예를 들어, 현재 자람 수강 API 프로젝트에서는 DB Migration 툴로 Alembic이 사용되고 있는 상황이고, Database는 MariaDB를 사용하고 있는데,
비동기 드라이버 aiomysql 를 사용하여 마이그레이션을 진행하려고 하는 경우, Greenlet 에러가 뜨거나 Alembic 라이브러리에서 비동기 마이그레이션 작업을 지원하지 않는다고 오류를 낼 것이다.

관련 링크(Alembic Repository 이슈 페이지) : [Link](https://github.com/sqlalchemy/alembic/issues/805#issuecomment-786732798)

때문에 프로젝트가 DB와 비동기 연결을 지원하는 프로젝트일 경우, Alembic을 통한 Migration에 대한 접근을 달리 해야한다.

우선, alembic이 프로젝트에 설치되었다면 다음 명령어를 통해 alembic init 작업을 한다.

`alembic init -t async migrations`

위 명령어에서 알 수 있듯이, async 라는 명령어 옵션을 넣어줌으로서 alembic이 DB migration 작업을 할 때 비동기 작업을 상정하고 마이그레이션을 수행할 수 있게 된다.

위 명령어를 통해 async init 작업을 마치면, 그 후 migration 작업은 기존 alembic 명령어와 동일하게 작업이 가능해진다.

참고 문서 : https://alembic.sqlalchemy.org/en/latest/cookbook.html#using-asyncio-with-alembic