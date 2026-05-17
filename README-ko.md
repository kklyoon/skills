<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# 진짜 엔지니어를 위한 스킬 (Skills For Real Engineers)

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

제가 매일 진짜 엔지니어링 작업을 할 때 사용하는 에이전트 스킬 모음입니다 - 분위기로 코딩하는(vibe coding) 것이 아닙니다.

실제 애플리케이션을 개발하는 것은 어렵습니다. GSD, BMAD, Spec-Kit 같은 접근법들은 전체 프로세스를 담당함으로써 도움을 주려고 합니다. 하지만 그렇게 하면 개발자의 통제권을 빼앗아가고, 그 과정에서 발생한 버그를 해결하기 어렵게 만듭니다.

이 스킬들은 작고, 조정하기 쉬우며, 조합 가능하도록 설계되었습니다. 모든 모델과 함께 작동합니다. 수십 년간의 엔지니어링 경험에 기반을 두고 있습니다. 마음껏 활용해 보시고, 여러분만의 것으로 만들어보세요. 즐거운 코딩 되시길 바랍니다.

이 스킬들의 변경 사항이나 제가 만드는 새로운 스킬에 대한 소식을 받아보고 싶으시다면, 60,000명 이상의 다른 개발자들과 함께 제 뉴스레터를 구독해보세요:

[뉴스레터 구독하기](https://www.aihero.dev/s/skills-newsletter)

## 빠른 시작 (30초 설정)

1. skills.sh 인스톨러를 실행합니다:

```bash
npx skills@latest add mattpocock/skills
```

2. 원하는 스킬과 설치할 코딩 에이전트를 선택하세요. **반드시 `/setup-matt-pocock-skills`를 선택해야 합니다**.

3. 에이전트에서 `/setup-matt-pocock-skills`를 실행합니다. 다음 작업을 수행합니다:
   - 어떤 이슈 트래커(GitHub, Linear 또는 로컬 파일)를 사용할지 묻습니다.
   - 트리아지 시 적용할 라벨이 무엇인지 묻습니다(`/triage`는 라벨을 사용합니다).
   - 생성되는 문서들을 어디에 저장할지 묻습니다.

4. 끝 - 이제 사용할 준비가 되었습니다.

## 이 스킬들이 존재하는 이유

Claude Code, Codex 등 기타 코딩 에이전트들을 사용할 때 자주 겪게 되는 실패 패턴들을 고치기 위해 이 스킬들을 만들었습니다.

### #1: 에이전트가 내가 원하는 대로 동작하지 않음

> "자신이 정확히 무엇을 원하는지 아는 사람은 아무도 없다"
>
> David Thomas & Andrew Hunt, [실용주의 프로그래머](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**문제점**. 소프트웨어 개발에서 가장 흔한 실패 패턴은 방향성의 불일치(misalignment)입니다. 여러분은 개발자가 자신이 원하는 것을 안다고 생각합니다. 하지만 막상 만들어진 것을 보면 그들이 여러분을 전혀 이해하지 못했음을 깨닫게 됩니다.

AI 시대에도 이는 마찬가지입니다. 여러분과 에이전트 사이에 소통의 간극이 존재합니다. 이를 해결하는 방법은 **심층 인터뷰(grilling session)**입니다 - 에이전트가 여러분이 만들고자 하는 것에 대해 아주 상세한 질문을 하도록 유도하는 것입니다.

**해결책**:

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md) - 코딩 외의 목적에 사용
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) - [`/grill-me`](./skills/productivity/grill-me/SKILL.md)와 같지만, 더 많은 유용한 기능이 추가됨(아래 참조)

이것들은 제 가장 인기 있는 스킬입니다. 작업을 시작하기 전에 에이전트와 방향성을 맞추고, 여러분이 만들고자 하는 변화에 대해 깊이 생각하게 해줍니다. 변경 사항을 적용하려 할 때 _매번_ 사용하세요.

### #2: 에이전트가 너무 장황함

> 유비쿼터스 언어를 사용하면 개발자 간의 대화와 코드의 표현이 모두 동일한 도메인 모델에서 파생됩니다.
>
> Eric Evans, [도메인 주도 설계(Domain-Driven-Design)](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**문제점**: 프로젝트 초기에, 개발자들과 그들이 소프트웨어를 만들어주는 사람들(도메인 전문가들)은 보통 다른 언어를 사용합니다.

저는 에이전트들을 사용할 때도 동일한 긴장감을 느꼈습니다. 에이전트들은 보통 프로젝트에 투입되어 작업하면서 은어들을 파악하도록 요구받습니다. 그래서 단어 1개면 될 것을 20개씩 사용하게 됩니다.

**해결책**은 공유된 언어를 사용하는 것입니다. 이는 에이전트가 프로젝트에서 사용되는 은어들을 해독하는 데 도움을 주는 문서입니다.

<details>
<summary>
예시
</summary>

제 `course-video-manager` 저장소의 [`CONTEXT.md`](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md) 예시입니다. 어느 것이 읽기 쉬운가요?

- **적용 전**: "코스 내 섹션에 있는 레슨이 '실제화'될 때 (즉, 파일 시스템에 자리가 주어질 때) 문제가 있습니다"
- **적용 후**: "구체화(materialization) 캐스케이드에 문제가 있습니다"

이런 간결함은 세션이 거듭될수록 빛을 발합니다.

</details>

이는 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md)에 내장되어 있습니다. 일종의 심층 인터뷰 세션이지만, AI와 공유할 언어를 구축하고 ADR(아키텍처 결정 기록)에 설명하기 어려운 결정 사항들을 문서화하는 데 도움을 줍니다.

이것이 얼마나 강력한지 설명하기 어려울 정도입니다. 아마도 이 저장소에서 가장 멋진 기법일지도 모릅니다. 한번 시도해 보시고 확인해 보세요.

> [!TIP]
> 공유된 언어는 장황함을 줄이는 것 외에도 많은 이점을 제공합니다:
>
> - 공유된 언어를 사용하여 **변수, 함수, 파일의 이름이 일관성 있게 지정됩니다.**
> - 결과적으로 에이전트가 **코드베이스를 탐색하기 쉬워집니다.**
> - 에이전트가 더 간결한 언어에 접근할 수 있으므로 **생각하는 데 사용하는 토큰 소모가 줄어듭니다.**

### #3: 코드가 작동하지 않음

> "항상 작고 의도적인 단계를 거쳐야 합니다. 피드백 속도가 곧 당신의 속도 제한입니다. 너무 큰 작업은 절대 맡지 마세요."
>
> David Thomas & Andrew Hunt, [실용주의 프로그래머](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**문제점**: 여러분과 에이전트가 무엇을 구축할지 의견을 맞췄다고 가정해 봅시다. 에이전트가 _여전히_ 형편없는 결과물을 내놓는다면 어떻게 될까요?

이때 피드백 루프를 살펴봐야 합니다. 자신이 생성한 코드가 실제로 어떻게 실행되는지에 대한 피드백이 없으면, 에이전트는 눈을 감고 비행하는 것과 같습니다.

**해결책**: 정적 타입 체크, 브라우저 액세스, 자동화된 테스트 등 일반적인 피드백 루프 단계가 필요합니다.

자동화된 테스트의 경우 Red-Green-Refactor 루프가 중요합니다. 에이전트가 먼저 실패하는 테스트를 작성한 다음, 해당 테스트를 고치는 과정을 말합니다. 이는 에이전트에게 훨씬 나은 코드를 생성할 수 있는 일관된 수준의 피드백을 제공하는 데 도움이 됩니다.

저는 모든 프로젝트에 적용할 수 있는 **[`/tdd`](./skills/engineering/tdd/SKILL.md) 스킬**을 만들었습니다. 이는 Red-Green-Refactor를 장려하고 좋은 테스트와 나쁜 테스트의 기준에 대한 충분한 가이드를 제공합니다.

디버깅을 위해 저는 디버깅 모범 사례를 간단한 루프로 구성한 **[`/diagnose`](./skills/engineering/diagnose/SKILL.md)** 스킬도 만들었습니다.

### #4: 진흙 구슬(Ball Of Mud)을 만들어버림

> "_매일_ 시스템 설계에 투자하세요."
>
> Kent Beck, [익스트림 프로그래밍 (Extreme Programming Explained)](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> "최고의 모듈은 심오(deep)합니다. 간단한 인터페이스를 통해 많은 기능에 접근할 수 있게 해줍니다."
>
> John Ousterhout, [소프트웨어 설계의 철학 (A Philosophy Of Software Design)](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**문제점**: 에이전트와 함께 빌드한 대부분의 앱은 복잡하고 변경하기 어렵습니다. 에이전트는 코딩 속도를 기하급수적으로 높일 수 있지만 동시에 소프트웨어의 엔트로피도 가속화하기 때문입니다. 코드베이스는 전례 없는 속도로 복잡해집니다.

**해결책**: AI 기반 개발에 대한 완전히 새로운 접근 방식이 필요합니다. 바로 코드 설계에 관심을 갖는 것입니다.

이는 이 스킬 세트의 모든 계층에 내장되어 있습니다:

- [`/to-prd`](./skills/engineering/to-prd/SKILL.md)는 PRD를 작성하기 전에 현재 수정 중인 모듈이 무엇인지 질문합니다.
- [`/zoom-out`](./skills/engineering/zoom-out/SKILL.md)은 에이전트에게 시야를 넓혀 전체 시스템의 맥락에서 코드를 설명하도록 지시합니다.

무엇보다 가장 중요한 것은, [`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md)가 진흙 구슬처럼 엉망이 된 코드베이스를 복구하는 데 도움을 준다는 점입니다. 저는 며칠에 한 번씩 코드베이스에서 이 스킬을 실행하는 것을 권장합니다.

### 요약

소프트웨어 엔지니어링의 기본은 그 어느 때보다 중요합니다. 이 스킬들은 이러한 기본기를 반복 가능한 모범 사례로 압축하여, 여러분 커리어 최고의 앱을 개발하는 데 도움을 주고자 하는 제 노력의 결정체입니다. 즐거운 코딩 되시길 바랍니다.

## 참고 문서 (Reference)

### 엔지니어링 (Engineering)

코딩 작업에 매일 사용하는 스킬들입니다.

- **[diagnose](./skills/engineering/diagnose/SKILL.md)** — 까다로운 버그와 성능 저하를 위한 체계적인 진단 루프: 재현 → 최소화 → 가설 설정 → 측정 → 수정 → 회귀 테스트.
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)** — 기존 도메인 모델에 맞춰 계획을 점검하고, 용어를 다듬으며, `CONTEXT.md`와 ADR을 인라인으로 업데이트하는 인터뷰 세션.
- **[triage](./skills/engineering/triage/SKILL.md)** — 트리아지(triage) 역할의 상태 머신을 통해 이슈를 분류.
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)** — `CONTEXT.md`의 도메인 언어와 `docs/adr/`의 결정 사항을 바탕으로 코드베이스에서 심화할 수 있는 기회 탐색.
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)** — 다른 엔지니어링 스킬들이 사용하는 저장소별 설정(이슈 트래커, 트리아지 라벨 어휘, 도메인 문서 레이아웃) 구성.
- **[tdd](./skills/engineering/tdd/SKILL.md)** — Red-Green-Refactor 루프를 통한 테스트 주도 개발. 한 번에 하나의 수직 슬라이스(vertical slice)로 기능을 빌드하거나 버그를 수정.
- **[to-issues](./skills/engineering/to-issues/SKILL.md)** — 계획, 명세 또는 PRD를 수직 슬라이스를 사용하여 독립적으로 처리 가능한 GitHub 이슈로 분할.
- **[to-prd](./skills/engineering/to-prd/SKILL.md)** — 현재 대화 컨텍스트를 PRD로 변환하여 GitHub 이슈로 제출.
- **[zoom-out](./skills/engineering/zoom-out/SKILL.md)** — 에이전트에게 시야를 넓혀 익숙하지 않은 코드 섹션에 대해 더 넓은 문맥이나 상위 수준의 관점을 제공하도록 지시.
- **[prototype](./skills/engineering/prototype/SKILL.md)** — 설계를 구체화하기 위한 일회성 프로토타입 빌드 — 상태/비즈니스 로직 질문을 위한 실행 가능한 터미널 앱, 또는 단일 라우트에서 전환 가능한 여러 급진적으로 다른 UI 변형.

### 생산성 (Productivity)

코드에 국한되지 않은 일반적인 워크플로우 도구입니다.

- **[caveman](./skills/productivity/caveman/SKILL.md)** — 초압축 커뮤니케이션 모드. 완전한 기술적 정확성을 유지하면서 불필요한 말을 줄여 토큰 사용량을 약 75% 감소.
- **[grill-me](./skills/productivity/grill-me/SKILL.md)** — 의사 결정 트리의 모든 분기가 해결될 때까지 계획이나 설계에 대해 끊임없이 인터뷰 받기.
- **[handoff](./skills/productivity/handoff/SKILL.md)** — 다른 에이전트가 작업을 계속할 수 있도록 현재 대화를 핸드오프(handoff) 문서로 압축.
- **[write-a-skill](./skills/productivity/write-a-skill/SKILL.md)** — 적절한 구조, 점진적인 정보 제공, 번들된 리소스를 갖춘 새로운 스킬 생성.

### 기타 (Misc)

자주 사용하지 않지만 가지고 있는 도구들입니다.

- **[git-guardrails-claude-code](./skills/misc/git-guardrails-claude-code/SKILL.md)** — 위험한 git 명령어(push, reset --hard, clean 등)가 실행되기 전에 차단하는 Claude Code 훅 설정.
- **[migrate-to-shoehorn](./skills/misc/migrate-to-shoehorn/SKILL.md)** — 테스트 파일의 `as` 타입 단언문을 @total-typescript/shoehorn으로 마이그레이션.
- **[scaffold-exercises](./skills/misc/scaffold-exercises/SKILL.md)** — 섹션, 문제, 해설, 설명이 포함된 연습 문제 디렉토리 구조 생성.
- **[setup-pre-commit](./skills/misc/setup-pre-commit/SKILL.md)** — lint-staged, Prettier, 타입 체크 및 테스트를 수행하는 Husky pre-commit 훅 설정.
