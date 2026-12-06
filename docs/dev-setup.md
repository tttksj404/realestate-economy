# 개발 환경 세팅 (새 PC / iCloud 동기화)

> 기존 CLAUDE.md에서 옮긴 사람용 안내입니다.

## 새 PC 세팅 (iCloud 동기화 후)

```powershell
# Windows
cd C:\Users\{USER}\iCloudDrive\realestate-economy
powershell -ExecutionPolicy Bypass -File setup.ps1
```

```bash
# Mac
cd ~/Library/Mobile\ Documents/com~apple~CloudDocs/realestate-economy
bash setup.sh
```

이것만 하면 Python venv + Node modules + Docker 인프라 + DB 마이그레이션까지 완료.

### Claude Code 메모리 동기화 (선택)

```powershell
# Windows — 메모리가 iCloud를 통해 PC 간 공유됨
powershell -ExecutionPolicy Bypass -File setup-claude-memory.ps1
```

```bash
# Mac
bash setup-claude-memory.sh
```

## iCloud로 동기화되는 것 / 안 되는 것

### 동기화됨 (코드 + 설정)
- 모든 소스 코드 (backend/, frontend/)
- `.env` (API 키 포함 — 기기 간 공유)
- `docker-compose.yml`, `Dockerfile`
- `setup.ps1`, `setup.sh` (부트스트랩)
- `AGENTS.md`, `CLAUDE.md`

### 동기화 안 됨 (기기별 재생성 필요 → setup 스크립트가 처리)
- `backend/.venv/` (Python 가상환경)
- `frontend/node_modules/`
- Docker volumes (postgres_data, chromadb_data 등)
- `.git/` (GitHub에서 별도 관리)
