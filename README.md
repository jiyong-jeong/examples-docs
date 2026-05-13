# 학습 예제 모음 — Refine 해커톤 + Node 실험실

> 두 갈래 학습 자료를 한 디렉토리에 모은 컬렉션을 정리한 관찰자 시점 문서.
> - `node_lab/` — Node 환경에서 암호/web3 관련 기본 실험
> - `refine/` — Refine 프레임워크의 데모/해커톤용 예제 5종 (`hackathonize`, `job-posting-app`, `real-time-cursors`, `refeedback`, `refineflix`)

**카테고리:** 학습용 데모 컬렉션 (Node.js + Refine.dev)
**스택:** Node.js, web3.js, Refine.dev (React 기반)
**눈여겨볼 지점:**
- 한 디렉토리 안에 여러 독립 데모가 공존 — sub-project 패턴
- 각 데모가 각자의 `package.json` 을 가짐 (workspace 가 아니라 단순 병렬 구조)
- 용량이 1.7GB — 대부분 각 데모의 `node_modules/` 가 차지

## 목차

- [아키텍처](./ARCHITECTURE.md) — sub-project 별 역할과 공통 패턴
- [배운 점](./LESSONS.md) — Refine 데모와 Node 실험에서 자주 보이는 함정
- [스택](./STACK.md) — 두 갈래의 의존성과 도구

> 코드 자체는 용량 제약으로 보관 대상에서 제외되어 있다 (>1GB). 본 문서는 디렉토리 구조와 메타데이터에서 도출 가능한 관찰만 담는다.
