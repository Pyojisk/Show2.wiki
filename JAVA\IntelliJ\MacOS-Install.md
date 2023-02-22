### IntelliJ(단독프로그램) 설치 순서(2023-02-07기준)
```
 1. brew 를 사용한 설치
   1.1 IntelliJ(단독프로그램)는 pkg 파일로 다운 설치후 라이센스 등록 후 설치 완료한다.
   1.2 라이센스위치 : hera.interpark.com
 2. opensdk 설치
   2.1 저장소 확인 : brew tab → 대부분의 경우 처음 설치하므로 저장소 설정 되어 있지 않음.
   2.2 저장소 추가 : brew tap adoptopenjdk/openjdk
   2.3 cask 가 없다면 설치 : brew install cask
   2.4 OpenJDK 8 과 11 을 설치 : brew install --cask adoptopenjdk8
   2.5 OpenJDK 8 과 11 을 설치 : brew install --cask adoptopenjdk11
     * 둘중 하나만 설치 해도 되지만 버전별 프로젝트가 대부분이므로 두개 모두설치한다
       "szSeat" 프로젝트는 11을 사용한다.
   2.6 OpenJDK 8 과 11 을 설치 : brew install --cask adoptopenjdk11
   2.7 버전확인 
    java -version(설치 후 각각확인해야 버전별로 볼 수 있음)
	openjdk version "1.8.0_292"
	openjdk version "1.11.11+9"
    % /usr/libexec/java_home -V(V는 대문자, 모든 버전별로 볼 수 있음)
 3. gradle 설치
   3.1 프로젝트 예제(szSeat)의 버전은 6.4.1 최초 개발
   3.2 특정버전 설치 : brew install gradle@6
 4. IntelliJ Import Project
   4.1 Import Project
   4.2 Import Project Dialog 선택 → Import project form external model → Gradle
    * 참조 : https://scala-cli.virtuslab.org/docs/cookbooks/intellij/
```

### IntelliJ(JetBrains ToolBox) 설치 순서(2023-02-07기준)
```
```

### 오류Q&A
```
Q) jasypt, dbcp2 모듈 gradle인식 불가
A1) build.gradle 파일에서 implementation 주석(파일변경) 후 다시 복원후 위치에서 gradle Refresh 진행
      상단 메뉴바 View > Tool Windows > Gradle 프로젝트명을 마우스 우클릭하여, Refresh Gradle Dependenies
```

```
Q) intellij java:cannot find symbol  ...
A1) lombok plug-in 설치가 안된경우 lombok 설치
	상단 메뉴바 IntelliJ > Preferences... > Plugins > lombok(검색) > install
A2) build.gradle 파일에서 lombok 관련된 compileOnly, annotationProcessor 위치에서 gradle Refresh 진행
      상단 메뉴바 View > Tool Windows > Gradle 프로젝트명을 마우스 우클릭하여, Refresh Gradle Dependenies
A3) gradle Refresh 진행
      상단 메뉴바 View > Tool Windows > Gradle 프로젝트명을 마우스 우클릭하여, Refresh Gradle Dependenies
```

```
Q) intellij Profile 설정 불가
A1)상단 메뉴바 View > Tool Windows > Gradle > Task > application > bootRun 선택
      Run/Debug Configurations 구성이 변경된 후 VM options(windows는 가능함)는 정상 동작하지 않으므로 
      Arguments 항목에 -Pprofile=dev 설정한다.
```