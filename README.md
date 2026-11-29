# CheckIt Frontend

근로계약서 점검 서비스 **CHECKIT**의 웹 화면입니다. React 19 + TypeScript + Vite 8로 만들었습니다. 계약서 원본은 서버로 보내지 않고, 브라우저에서 글자를 읽고 개인정보를 가린 텍스트만 백엔드에 저장합니다.

## 실행 방법

Node.js 20.19 이상(권장 22)이 필요합니다. 모든 명령은 이 저장소 루트에서 실행합니다.

```bash
npm install
bash scripts/paddle-models.sh   # 처음 한 번: PaddleOCR 모델을 ONNX로 변환 (Python 3.11 필요, 약 75MB)
npm run dev
```

[http://localhost:5173](http://localhost:5173)에서 열립니다. 로그인·저장·분석을 쓰려면 백엔드(`CHECKIT_BE`)가 `localhost:8000`에서 실행 중이어야 하고, 백엔드 `.env`에 프론트 주소가 들어 있어야 합니다([백엔드 연동](docs/README-details.md#백엔드-연동)). 다른 백엔드 주소를 쓸 때만 `.env.example`을 `.env`로 복사해 `CHECKIT_API_PROXY_TARGET`을 바꿉니다.

빌드: `npm run build` · 검사: `npm run lint`

## 점검 흐름

```text
계약서 올리기 → 글자 읽기 → 원본과 비교·수정 → 개인정보 가리기·동의 → 저장 → 분석 → 리포트
(PDF·사진)     (브라우저)                         (브라우저)                (백엔드: 분류·법령 검색·Gemini)
```

| 단계 | 방법 |
| --- | --- |
| 글자 읽기 | PDF는 pdf.js로 글자를 그대로 꺼내고, 사진·스캔 페이지만 **PaddleOCR(ONNX, onnxruntime-web)**으로 인식합니다. WebGPU가 없으면 WebAssembly로 실행하고, HEIC는 JPG로 바꿔 읽습니다 |
| 비교·수정 | 원본과 한 줄씩 대조하고, 흐리게 읽힌 줄은 사용자가 확인해야 넘어갑니다 |
| 개인정보 가리기 | 정규식으로 주민등록번호·휴대전화·이메일(필수), 이름·상세 주소·계좌번호 등을 찾아 가립니다 |
| 분석·리포트 | 조건(기준 날짜, 근로자 수 등)을 입력해 분석을 시작하고 진행 상태를 보여준 뒤, 항목·근거 법령·원문 위치를 표시합니다 |

## 파일 구조

```text
CHECKIT_FE/
├── src/
│   ├── pages/           # 화면 (홈·로그인·글자 확인·개인정보 가리기·내 리포트·리포트·분석 진행)
│   ├── components/      # 헤더·푸터·확인 창 등 공통 컴포넌트
│   ├── upload/          # 파일 검사, PDF 글자 꺼내기, HEIC 변환, 개인정보 가리기
│   │   └── paddle/      # PaddleOCR 실행 (Web Worker)
│   ├── api/             # 백엔드 API 호출 (쿠키·CSRF·오류 문구)
│   ├── analysis/        # 분석 시작·진행 확인
│   ├── report/          # 분석 결과 → 화면 표시용 변환
│   ├── auth/            # 로그인 상태
│   ├── types/api.ts     # 백엔드 요청·응답 타입
│   └── mocks/           # 화면 확인용 예시 리포트
├── scripts/paddle-models.sh  # OCR 모델 변환
├── public/models/       # OCR 모델 파일 (git 제외)
├── docs/                # 상세 안내
├── vite.config.ts       # 개발 서버·/api 프록시
└── .env.example         # 프록시 대상 주소 양식
```

## 현재 구현 범위

회원 로그인(카카오·구글·이메일), 브라우저 글자 인식과 확인·수정, 개인정보 가리기, 계약서 저장·목록·삭제, 분석 실행과 리포트 화면이 동작합니다. 2026-11-25 가상 계약서와 실제 계약서로 업로드부터 리포트까지 확인했습니다. 분석은 Gemini 무료 사용량을 쓰며, 응답이 몰리면 실패할 수 있습니다. 배포 시 OCR 모델 파일 호스팅은 아직 정하지 않았습니다.

화면별 동작, OCR 세부 처리, 오류 문구, 분석용 백엔드 준비, 남은 작업은 [상세 안내](docs/README-details.md)에 있습니다.
