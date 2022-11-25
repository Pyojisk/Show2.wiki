[stackoverflow 참조](https://stackoverflow.com/questions/57778865/select-query-shortcut-in-azure-data-studio-1-9-0, "stackoverflow") 
### 설정순서
```
 1. 프로시저 또는 Select 구문 준비
   ex1) proc_codeD
   ex2) select top 10 * from tbl_codeD
```
```
 2. 속성 세팅
  기본속성에는 보이지 않기 때문에 검색어로 속성을 추가해야 한다.
  검색어 - sql.query.shortcut5
  등록키워드 - Proc_CodeD
  windosw 10 - C:\Users\계정명\AppData\Roaming\azuredatastudio\User\settings.json
  MacOS - 
```
![Alt text](https://i.stack.imgur.com/Q77wt.png)
```
 3. keyboard shortcuts 세팅
  2번의 속성과 매핑함(ctrl+5)
  검색어 - workbench.action.query.shortcut5
```
![Alt text](https://i.stack.imgur.com/9C7CW.png)  

### settings.json 참고
```json
{
  [
   ...
    "sql.query.shortcut5": "proc_codeD",
   ...
  ]
}
```