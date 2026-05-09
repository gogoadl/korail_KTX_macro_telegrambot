# 코레일 KTX 예매 텔레그램 챗봇

매진된 KTX 열차를 자동으로 모니터링하여 좌석이 나오면 예약해주는 텔레그램 봇입니다.

## 빠른 시작

```bash
# 프로젝트 클론
git clone https://github.com/GeunSam2/korail_KTX_macro_telegrambot.git
cd korail_KTX_macro_telegrambot

# 의존성 설치 및 실행
make setup       # 처음 한 번만 (pipenv 설치)
make install     # 패키지 설치
make run         # 실행
```

## 참고

- 본 서비스는 [carpedm20/korail2](https://github.com/carpedm20/korail2)를 기반으로 합니다.
- Dynapath 우회 패치가 적용된 [dhfhfk/korail2](https://github.com/dhfhfk/korail2/tree/bypassDynapath) fork를 패키지로 설치하여 사용합니다.

## 주의사항

1. 귀경길 기차 예매를 하지 못한 안타까운 영혼들을 위해 만든 프로그램이므로, 개인용 목적이 아닌 상업적 목적등으로 이용하는 것을 엄중히 금합니다.
2. 본 프로그램을 사용할 경우, 기본으로 설정된 1초에 1번 조회 요청에 대한 설정 값 이상으로 빠르게 설정하지 마십시오. 코레일 서버에 무리가 갈 뿐 아니라, 단위 시간내에 보다 빠른 값으로 조회를 요청할 경우, 계정이 정지될 수 있습니다.
3. 본 프로그램은 2026-04-08일 기준으로 정상 동작하지만, 사이트의 구성이나 변수명 변경등에 따라 언제든 동작하지 않을 수 있습니다.

## 설정법

### 로컬 개발 (macOS/Linux)

#### 방법 1: mise 사용 (권장)

```bash
# 1. mise 설치 (없는 경우)
brew install mise

# 2. 환경 변수 설정
cp .env.example .env
# .env 파일을 열어서 BOTTOKEN 등 실제 값으로 수정

# 3. mise 활성화 (자동으로 .env.default와 .env 로드)
mise trust
mise install

# 4. 의존성 설치 및 실행
pipenv install
pipenv run python src/app.py
```

**mise 환경변수 로딩 순서:**
1. `.env.default` - 기본값 (git에 커밋됨)
2. `.env` - 로컬 오버라이드 (git에 커밋되지 않음)

#### 방법 2: pipenv 직접 사용

```bash
# 1. 개발 환경 설정 (처음 한 번만)
make setup         # pipenv, pyenv 설치 (없는 경우)

# 2. 환경 변수 설정
export BOTTOKEN=your_telegram_bot_token

# 3. 의존성 설치
make install       # pipenv install 실행

# 4. 실행
make run           # 애플리케이션 실행

# 또는 쉘에 진입하여 실행
make shell         # pipenv shell 실행
python src/app.py
```

**사용 가능한 명령어:**
- `make help` - 사용 가능한 명령어 목록 확인
- `make setup` - 개발 환경 설정
- `make install` - 의존성 설치
- `make run` - 애플리케이션 실행
- `make shell` - pipenv shell 진입
- `make test` - 전체 테스트 실행
- `make requirements` - requirements.txt 생성

### WSL (Windows Subsystem for Linux)

Windows 환경에서 WSL을 통해 실행하는 방법입니다.

### Docker Compose

#### 배포용 (DockerHub 이미지 사용)

코드 수정 없이 바로 실행하는 경우입니다.

```bash
# 1. docker-compose.yml의 app 서비스가 image를 사용하는지 확인
#    image: geunsam2/korailbot:latest

# 2. 환경 변수 파일 설정
cp .env.example .env
# .env 파일에서 BOTTOKEN 값 수정

# 3. 실행 (Redis 포함 자동 실행)
docker-compose up -d

# 4. 로그 확인
docker-compose logs -f app

# 5. 종료
docker-compose down
```

#### 개발용 (로컬 코드 빌드)

`src/` 코드를 수정한 경우 로컬에서 직접 빌드하여 실행합니다.

```bash
# 1. docker-compose.yml의 app 서비스를 build 방식으로 변경
#    (image: 줄을 build: . 으로 교체)

# 2. 환경 변수 파일 설정
cp .env.example .env
# .env 파일에서 BOTTOKEN 값 수정

# 3. 로컬 코드로 빌드 후 실행
docker-compose up --build -d

# 4. 로그 확인
docker-compose logs -f app

# 코드 수정 후 재빌드
docker-compose down
docker-compose up --build -d
```

### 의존성 추가 시
```bash
# 1. Pipfile에 패키지 추가
pipenv install [패키지명]

# 2. requirements.txt 재생성 (Docker 배포용)
make requirements

# 3. 커밋
git add Pipfile Pipfile.lock requirements.txt
git commit -m "feat: Add new dependency"
```

### korail2 라이브러리 업데이트
```bash
# 최신 버전으로 업데이트
pipenv update korail2

# requirements.txt 재생성
make requirements
```

## 프로젝트 구조

```
src/
├── app.py                          # Flask 앱 진입점
├── config/                         # 설정 관리
├── models/                         # 데이터 모델
├── services/                       # 비즈니스 로직
├── storage/                        # 상태 관리
├── handlers/                       # 요청 처리
├── api/                            # API 엔드포인트
├── utils/                          # 유틸리티
└── telegramBot/                    # 레거시 코드

tests/                              # 테스트
```

## 기술 스택

- **Backend**: Flask, Flask-RESTful, Flask-CORS
- **Telegram**: python-telegram-bot
- **Korail API**: [dhfhfk/korail2](https://github.com/dhfhfk/korail2/tree/bypassDynapath)
- **Testing**: pytest
- **Deployment**: Docker
