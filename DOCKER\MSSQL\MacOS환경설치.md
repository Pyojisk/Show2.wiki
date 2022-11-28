### Container 
```
container version : mcr.micorsoft.com/azure-sql-edge:latest
CPU : M1,ARM
설치기준일 : 2022/11/28

* 참고
container version : mcr.micorsoft.com/mssql/server:2019-latest(추정됨)
CPU : x64
```
### Compose Container 환경파일 생성
```
목적 : Docker 로딩시 초기화 작업
경로 : /docker/mssql/docker-compose.yaml
확인방법 : bat docket-compose.yaml
```
### Compose.yaml
```
version: "3.9"

services:
    # Database instance
    mssql:
      image: mcr.microsoft.com/azure-sql-edge:latest
      user: root
      container_name: events_mssql
      hostname: events_mssql
      ports:
        - 1433:1433
      volumes:
        - events_mssql:/var/opt/mssql
      environment:
        - ACCEPT_EULA=Y
        - MSSQL_SA_PASSWORD=Passw@rd
        - MSSQL_COLLATION=Korean_Wansung_CI_AS
```
