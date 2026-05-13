# 배운 점

> 관찰자 시점. Refine 데모 5종과 Node `crypto`/`web3` 실험에서 일반적으로 마주치는 함정과 패턴.

## Refine 데모 공통 함정

### dataProvider 의 형식이 백엔드 따라 다르다
Refine 의 dataProvider 인터페이스는 표준화되어 있지만, REST/GraphQL/Supabase/Strapi 등 각 어댑터마다 입력/출력 형식이 미세하게 다르다. 한 데모에서 다른 데모로 코드를 옮길 때 자주 깨지는 지점.

### authProvider 가 빠지면 모든 라우트가 public
`<Refine>` 에 `authProvider` 를 안 넣으면 인증 검사가 사라진다. 데모는 보통 public 이지만, 학습 단계에서 실수로 "왜 인증이 작동 안 하지?" 가 자주 발생.

### `liveProvider` 는 별도 의존성 + WebSocket
`real-time-cursors` 같은 데모는 Supabase realtime / Ably / Liveblocks 같은 외부 서비스가 필요. README 에 명시되어 있지 않으면 처음엔 실행 안 됨.

## node_lab 의 함정

### Node 18+ 에서 `crypto` 모듈 동작 변경
Node 16 → 18 → 20 으로 가며 `crypto.createCipher` 등 일부 API 가 deprecated 되거나 변경. 학습 자료를 따라가다 안 되면 보통 Node 버전 차이.

### `openssl` npm 패키지는 Node 의 built-in 이 아니다
`require('openssl')` 처럼 가져와도 사실 third-party 래퍼. 시스템 OpenSSL 바이너리에 의존하는 경우가 많아 환경에 따라 빌드 실패. 학습 단계에서는 가급적 Node built-in `crypto` 만 사용하는 쪽이 권장.

### `web3.js` v1 vs v4 API 차이가 크다
`new Web3()`, `web3.eth.Contract`, `web3.utils` 의 시그니처가 메이저 버전 사이에 깨졌다. 학습 자료의 작성 연도와 설치된 web3 버전이 어긋나면 거의 모든 호출에서 에러.

## 컬렉션 구조의 함정

### 각 sub-project 의 `node_modules` 가 따로 → 합치면 1GB+
**대안:** pnpm workspace, yarn workspace, npm workspace 로 `node_modules` 공유 가능. 학습용 컬렉션에선 도입 안 하는 게 일반적이지만, 디스크 압박이 있으면 transition 권장.

### 데모마다 다른 Node 버전을 요구할 수 있다
한 데모는 Node 18, 다른 데모는 Node 20 식. `nvm` + 각 디렉토리의 `.nvmrc` 가 사실상 표준.

### git 관리는 sub-project 단위가 일반적
학습 컬렉션을 통째로 한 git repo 로 두기보다, 데모별 독립 repo 가 권장. 본 컬렉션처럼 디렉토리만 묶어 두는 형태는 학습 메모용으로는 OK 이지만, 공유/유지보수에는 약하다.

## 일반화 가능한 교훈

1. **데모 컬렉션 = 의존성 폭탄.** 1.7GB 의 거의 전부가 `node_modules`. `.gitignore` 의 첫 줄을 반드시 `node_modules/` 로.
2. **각 데모의 README 를 먼저 본다.** 외부 서비스 의존(Supabase, Liveblocks 등) 이 있을 가능성이 높다.
3. **Node 와 web3 의 버전 매트릭스를 의식한다.** 학습 자료가 1~2년만 묵어도 호환성이 깨진다.

---

> TODO: 본 컬렉션의 각 데모에서 실제로 얻은 학습 포인트를 1인칭으로 추가.
