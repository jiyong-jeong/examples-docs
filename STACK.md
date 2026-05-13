# 스택

## node_lab

- **Node.js** (버전 미명시)
- 의존성: `crypto` (Node built-in 또는 npm wrapper), `openssl` (npm), `web3` v1.10.x

학습 목적이라 의존성은 단순. 다만 `crypto` npm 패키지는 Node built-in 과 이름이 같아 혼동 주의.

## refine/<demo>/

- **Refine.dev** — admin/CRUD 화면을 데이터 프로바이더 + 페이지 컴포넌트만 작성하면 자동 생성하는 React 프레임워크
- **React 18+**
- **TypeScript** (대부분의 Refine 템플릿이 TS 기본)
- **Vite** 또는 **Next.js** — 데모마다 다름
- **Ant Design / Material UI / Chakra UI 등 UI 라이브러리** — Refine 은 UI 중립이라 데모마다 선택이 다를 수 있음

### Refine 의 핵심 의존성 카테고리

| 카테고리 | 패키지 |
|---|---|
| Core | `@refinedev/core` |
| Router | `@refinedev/react-router-v6` |
| Data | `@refinedev/simple-rest`, `@refinedev/supabase`, `@refinedev/strapi`, ... |
| Auth | provider 직접 작성 또는 `@refinedev/<vendor>` |
| UI | `@refinedev/antd`, `@refinedev/mui`, `@refinedev/chakra-ui`, ... |
| Live | `@refinedev/supabase` (realtime), Liveblocks, Ably 등 |

각 데모가 어느 조합을 골랐는지는 `package.json` 으로만 식별 가능.

## 런타임 의존

데모 종류에 따라 다음 중 일부가 필요할 수 있다:
- Supabase 프로젝트 (URL + anon key)
- Liveblocks 계정 (real-time-cursors)
- Strapi 인스턴스 (자체 호스팅 또는 cloud)

## 개발 명령 골격

각 sub-project 에서 일반적으로:

```bash
cd <demo>
npm install  # 또는 yarn / pnpm install
npm run dev  # Vite/Next dev server
npm run build
```

## 참고

- Refine 공식: https://refine.dev
- 각 데모는 Refine 공식 hackathon 또는 templates 에서 fork/clone 된 것일 가능성이 높다 — 그 경우 원본의 README 와 라이선스를 함께 확인.
