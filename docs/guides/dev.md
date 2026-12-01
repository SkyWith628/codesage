# 개발 가이드

README에서 옮겨 온 실행·구조 정보입니다.

## Docker로 한 번에 띄우기

```bash
cp .env.example .env
docker compose up -d            # api + worker + redis + postgres
python scripts/send_fake_pr.py --diff samples/buggy_login.py.diff
docker compose logs -f worker   # 리뷰 결과 확인
```

## 테스트

```bash
pip install -r requirements.txt   # 가상환경 안에서
pytest -q                         # 55 passed
```

ruff 테스트는 `requirements.txt`에 고정된 ruff 0.8.4가 `PATH`에서 먼저 잡혀야 통과합니다. 전역에 다른 버전의 ruff가 있으면 가상환경을 활성화하세요.

## 리뷰 정책 예시

코드 수정 없이 [`config/codesage.yaml`](../../config/codesage.yaml)만 바꿉니다.

```yaml
review:
  focus: [security, bug, performance, style]  # 중점 관점
  ignore: ["*.lock", "dist/**"]               # 리뷰 제외 파일
  min_severity: "warning"                      # 사소한 코멘트 끄기
  max_comments: 20                             # PR당 코멘트 상한
  guidelines: |                                # 팀 컨벤션 자연어 주입
    - 모든 함수에 type hint 사용
    - DB 쿼리는 parameterized query 사용
```

사용하는 모델은 이 파일이 아니라 환경변수 `REVIEW_MODEL`(기본 `gemini-2.5-flash`)로 정합니다.

## 폴더 구조

```
codesage/
├── app/
│   ├── api/          # webhook 수신, health
│   ├── core/         # 설정, 보안(HMAC)
│   ├── queue/        # producer(등록) / worker(처리)
│   ├── review/       # 리뷰 엔진 6단계
│   ├── integrations/ # GitHub API 클라이언트·App 인증
│   ├── models/       # Pydantic 스키마 + ORM
│   └── db/           # 세션/영속화
├── config/codesage.yaml
├── scripts/send_fake_pr.py
├── samples/          # 시연용 diff
├── tests/
├── docker-compose.yml
└── Dockerfile
```
