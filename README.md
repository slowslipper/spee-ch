# Spee-ch
TTS API 서비스입니다. 어드민 패널과 REST API로 구성되어 있습니다.

## 프로젝트 구조

```
spee-ch/
├── admin/          # React 기반 어드민 패널 (CSR)
│   ├── src/        # React 소스 코드
│   ├── package.json
│   └── README.md
├── api/            # Python 기반 REST API
│   ├── app/        # FastAPI 애플리케이션
│   ├── requirements.txt
│   └── README.md
├── .env            # 환경 변수 (루트 디렉토리, gitignore)
├── env.example     # 환경 변수 예제
├── firebase.json   # Firebase 설정 (Hosting, Firestore)
├── .firebaserc     # Firebase 프로젝트 ID 설정
├── firestore.rules # Firestore 보안 규칙
├── firestore.indexes.json # Firestore 인덱스 설정
├── FIRESTORE_DEPLOY.md # Firestore 배포 가이드
├── FIRESTORE_SCHEMA.md # Firestore 스키마 문서
└── README.md       # 이 파일
```

## 구성 요소

### Admin (어드민 패널)

- **기술 스택**: React 18, TypeScript, Vite, Firebase
- **배포**: Firebase Hosting
- **위치**: `admin/` 디렉토리

자세한 내용은 [admin/README.md](./admin/README.md)를 참고하세요.

### API (REST API)

- **기술 스택**: Python, FastAPI, Firebase Remote Config
- **위치**: `api/` 디렉토리
- **인증**: Firebase Remote Config를 통한 API 인증 토큰 관리

자세한 내용은 [api/README.md](./api/README.md)를 참고하세요.

## 시작하기

### 1. 환경 변수 설정

**중요**: 모든 환경 변수는 루트 디렉토리의 `.env` 파일에서 관리합니다.

1. Firebase Console에서 Service Account JSON 파일 다운로드
   - Firebase Console → 프로젝트 설정 → 서비스 계정
   - "새 비공개 키 생성" 클릭
   - 다운로드한 JSON 파일을 루트 디렉토리에 저장 (예: `firebase-service-account.json`)

2. 루트 디렉토리에 `.env` 파일 생성:
   ```bash
   cp env.example .env
   ```

3. `.env` 파일 수정:
   ```bash
   # Firebase Service Account JSON 파일 경로
   FIREBASE_SERVICE_ACCOUNT_PATH=./firebase-service-account.json
   
   # Firebase 클라이언트 설정 (Firebase Console에서 확인)
   FIREBASE_API_KEY=your-api-key
   FIREBASE_MESSAGING_SENDER_ID=your-sender-id
   FIREBASE_APP_ID=your-app-id
   
   # API 서버 설정
   API_HOST=0.0.0.0
   API_PORT=8000
   API_DEBUG=false
   ```

**참고**: `FIREBASE_PROJECT_ID`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_STORAGE_BUCKET`는 JSON 파일에서 자동으로 읽어옵니다.

### 2. 의존성 설치

**Admin:**
```bash
cd admin
npm install
```

**API:**
```bash
cd api
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. 개발 서버 실행

**Admin:**
```bash
cd admin
npm run dev
```

**API:**
```bash
cd api
python -m app.main
```

## 환경 변수 로드 방식

### Admin (Vite)
- 루트 `.env` 파일의 `FIREBASE_SERVICE_ACCOUNT_PATH`에서 JSON 파일 경로 읽기
- Firebase JSON 파일에서 `project_id` 추출하여 자동으로 환경 변수 생성
- `.env`의 직접 설정이 우선순위가 높음
- `FIREBASE_*` 변수를 `VITE_FIREBASE_*`로 자동 변환

### API (Python)
- 루트 `.env` 파일 로드
- Firebase JSON 파일에서 `project_id` 추출하여 자동으로 환경 변수 생성
- `.env`의 직접 설정이 우선순위가 높음

## 배포

### Firebase Hosting (Admin)

1. **Firebase CLI 설치** (처음 한 번만)
   ```bash
   npm install -g firebase-tools
   ```

2. **Firebase 로그인**
   ```bash
   firebase login
   ```

3. **Firebase 프로젝트 설정**
   - `.firebaserc` 파일에서 프로젝트 ID를 실제 Firebase 프로젝트 ID로 변경

4. **Admin 빌드**
   ```bash
   cd admin
   npm run build
   ```

5. **배포**
   ```bash
   # 루트 디렉토리에서 실행
   firebase deploy --only hosting
   ```

### Firestore 규칙 배포

```bash
# 루트 디렉토리에서 실행
firebase deploy --only firestore:rules
```

또는 전체 배포:

```bash
firebase deploy
```

자세한 내용은 [FIRESTORE_DEPLOY.md](./FIRESTORE_DEPLOY.md)를 참고하세요.
