# 1. 보안 모듈 에러 수정 (Refactoring)
가장 먼저 해결했던 passlib 버전 충돌 오류 수정 건을 독립적인 커밋으로 만듭니다.

대상 파일: ``app/core/security.py`` (및 requirements.txt 등 패키지 파일)

커밋 메시지: refactor(security): passlib 제거 및 순수 bcrypt 라이브러리로 전환

상세 내용(선택): bcrypt 최신 버전 호환성 문제 해결을 위해 passlib 의존성 제거

# 2. 사용자 CRUD 기능 추가 (Feature)

대상 파일:

``app/schemas/user.py``

``app/repositories/user_repo.py``

``app/services/user_service.py``

``app/api/v1/users.py``




# 3. 앱 설정 및 코드 정리 (Chore / Fix)
 main.py에 새 라우터를 연결하고 지저분했던 import 구문을 정리

대상 파일: ``main.py`` (또는 app/main.py 등 실제 경로)

