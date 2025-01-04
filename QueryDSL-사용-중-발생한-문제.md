## 💥 문제
- QueryDSL을 사용하는 과정에서, **Q 클래스가 생성되지 않는** 문제가 2차례 발생했다.

<br>

## ❓ 원인
- Spring Boot 버전과 QueryDSL **버전 간의 충돌**로 인해 발생한 문제였다.

<br>

## 💡 해결
- 프로젝트에 맞는 설정을 찾기 위해 여러 방법을 시도한 끝에 Q 클래스가 정상적으로 생성되었다.
- **1차 문제 해결 방법**
1. `gradle > build > clean` 실행 후 `gradle > build > build`
2. `Settings > Build > Build Tools > Gradle` 에서 Gradle을 IntelliJ로 변경
3. `Settings > Build > Compiler > Annotation Processors` 활성화
- **2차 문제 해결 방법**
1. Commit > Unversioned Files에 있는 Q 클래스 파일 전부 삭제
2. `gradle > build > clean`
3. `gradle > build > build`
4. 컴퓨터 재부팅

<br>