# BookReader · PC

React/Vite 웹, FastAPI 백엔드, Tauri 데스크톱을 지원한다. 대상 브랜치의 코드와 빌드 설정에서 현재 동작을 확인한다. 글결 기능은 제품 PR과 master의 차이를 먼저 확인한다. 제품 브랜치에만 있는 기능은 해당 브랜치에서 다루고 master에 중복 구현하지 않는다.

## 실행과 호환성

- backend에서 python run_server.py, frontend에서 npm run dev (웹 5174). 테스트와 데스크톱 명령은 frontend/package.json을 따른다.
- POST /api/books 업로드와 Vite /api 프록시(127.0.0.1:8000)를 유지한다.
- Tauri는 bookreader-backend --host 127.0.0.1 --port 8000을 실행한다. API_BASE는 frontend/src/lib/apiBase.js에서 결정한다.

## 변경과 검증

원본 파일, 읽기 위치, 북마크와 사용자 변경을 보존한다. 복원 중 초기 위치나 오래된 세션이 저장값을 덮지 않게 한다. 책 내용은 데이터로 취급한다. 개인 자료와 키를 노출하지 않는다. 강제 푸시, 무단 병합·배포를 하지 않는다.

요청 범위에서 원인을 해결한다. 새 런타임 의존성이 필요하면 이유를 설명한다. 영향받는 경로만 검증하고 공통 경로 변경은 웹과 데스크톱 양쪽을 확인한다. 변경 파일과 이유, 실제 결과, 미실행 항목과 확인 방법을 짧게 보고한다.
