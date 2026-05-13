# 아키텍처

## 두 갈래의 학습 그룹

### `node_lab/` — Node 암호 + web3 실험실

```
node_lab/
├── package.json    deps: crypto, openssl, web3
├── sign.js         서명/검증 실습 추정
├── check.json      입력 데이터 또는 fixture
└── node_modules/
```

목적은 단순:
- Node 의 `crypto` 모듈과 `openssl` 바인딩으로 키/서명 실험
- `web3.js` 로 이더리움 RPC 노출 → 트랜잭션 서명, ABI 인코딩 등을 직접 호출하며 학습

### `refine/` — Refine.dev 해커톤 데모 5종

```
refine/
├── README.MD                 hackathon 안내
├── hackathonize/             해커톤 운영용 admin
├── job-posting-app/          채용 공고 CRUD
├── real-time-cursors/        실시간 커서 (멀티유저 컬래버레이션)
├── refeedback/               피드백 수집
└── refineflix/               동영상 카탈로그 (Netflix-like)
```

각 sub-project 가 독립된 Refine 앱:

```
<demo>/
├── package.json
├── public/
└── src/
    ├── App.tsx          Refine 의 <Refine> 컴포넌트 셋업
    ├── pages/           route 별 페이지 (CRUD list/show/create/edit)
    └── providers/       data / auth / live provider
```

## Refine 의 공통 구조

```
┌─────────────────────────────┐
│         <Refine>            │ ← top-level. dataProvider 주입
└─────────────────────────────┘
        │
        ├── dataProvider     resource ↔ REST/GraphQL
        ├── authProvider     login/logout, token 관리
        ├── liveProvider     실시간 (real-time-cursors 데모에서 사용)
        ├── notificationProvider
        └── routerProvider   React Router v6 통합
```

Refine 데모들의 공통 패턴은 "provider 만 갈아 끼우면 다른 백엔드/스택으로 옮겨도 똑같이 동작" 하는 추상화.

## node_modules 폭주 구조

```
examples/
├── node_lab/node_modules/       수백 MB (web3 transitive deps)
└── refine/
    ├── hackathonize/node_modules/
    ├── job-posting-app/node_modules/
    ├── real-time-cursors/node_modules/
    ├── refeedback/node_modules/
    └── refineflix/node_modules/  ← 합쳐서 1GB 이상
```

이런 패턴이 1.7GB 의 출처 — 코드는 작지만 의존성 트리가 거대.
