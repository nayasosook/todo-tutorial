# Todo Tutorial

[Claude Code Playbook](https://docs.claude-hunt.com) 강의에서 작은 할 일 앱을 직접 만들어 보며 Claude Code 쓰는 법을 배우는 연습용 저장소입니다.

## 관련 링크

- 강의 본문: https://docs.claude-hunt.com
- 수강생 결과물 공유: https://claude-hunt.com

## 기술 스택

- Next.js 16 (App Router, Turbopack)
- React 19
- Tailwind CSS v4
- shadcn/ui (radix-maia 스타일, taupe 베이스)
- TypeScript / ESLint / Prettier
- 패키지 매니저: bun
- 테스트: Vitest / Testing Library

## 시작하기

### 준비물

- [Git](https://git-scm.com)
- [Node.js](https://nodejs.org) (Next.js 16이 요구하는 최신 LTS 버전)
- [bun](https://bun.sh) 1.3.6 이상 (npm 대신 bun을 씁니다. `bun --version`으로 확인하세요.)

### 설치와 실행

```bash
git clone https://github.com/nayasosook/todo-tutorial.git
cd todo-tutorial
bun install
bun dev
```

터미널에 `✓ Ready`가 뜨면 [http://localhost:3000](http://localhost:3000) 을 여세요. "내 할 일" 화면이 보이면 성공입니다.

> 3000번 포트를 다른 프로그램이 쓰고 있으면 Next.js가 3001, 3002처럼 다른 포트로 자동 변경합니다. 터미널에 출력된 `Local:` 주소를 확인하세요. 포트를 직접 정하려면 `PORT=3010 bun dev`(PowerShell은 `$env:PORT=3010; bun dev`)로 실행합니다.

### 자주 쓰는 스크립트

```bash
bun run build      # 프로덕션 빌드
bun run start      # 빌드 결과 실행 (먼저 build 필요)
bun run lint       # ESLint
bun run typecheck  # tsc --noEmit
bun run test       # Vitest 테스트 실행
bun run format     # Prettier 포맷팅 (파일을 직접 수정합니다)
```

## 레슨별 시작 브랜치

레슨마다 시작 시점의 코드를 `lesson/<레슨 이름>` 브랜치로 제공합니다. 레슨 본문이 안내하는 브랜치로 바꾼 뒤 따라가세요.

```shell
git checkout lesson/claude-md
```

## 컴포넌트 추가

shadcn/ui 컴포넌트는 다음과 같이 추가합니다.

```bash
bunx --bun shadcn@latest add button
```

`components/ui` 디렉토리에 컴포넌트가 추가됩니다.

## 컴포넌트 사용

```tsx
import { Button } from "@/components/ui/button";
```
