# AGENTS.md

Codex는 이 파일을, Claude Code는 `CLAUDE.md`(이 파일을 import)를 읽는다. 코드로 알 수 있는 내용은 적지 않는다.

## 명령어
- 백엔드 테스트: `cd backend && pytest tests/ -v`
- 프론트 테스트: `cd frontend && npm test` (vitest)
- 백엔드 실행: `cd backend && uvicorn app.main:app --reload --port 8000` (venv: `backend/.venv`)
- 프론트 실행: `cd frontend && npm run dev` (5173, `/api` → :8000 프록시)
- DB 마이그레이션: `cd backend && alembic upgrade head`
- 전체 스택: `docker compose up --build`

## 주의사항
- 공공데이터 API 키는 유형별로 분리돼 있다: `PUBLIC_DATA_API_KEY_{APT,SMALL,TOGETHER,OFFICE}`, `ONBID_API_KEY` (`backend/app/config.py` 기준).
- 데이터 파이프라인 순서: `scripts/collect_data.py` → `scripts/build_vectordb.py` → `scripts/fine_tune.py`(GPU 필요) → 서비스 기동.
- 새 PC/iCloud 세팅 안내는 `docs/dev-setup.md`.
