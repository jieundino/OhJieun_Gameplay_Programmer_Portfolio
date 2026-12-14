# 오지은 | Gameplay Programmer

**Unity/C# · 게임 플레이 시스템 · AI 보조 개발**

Unity/C#으로 퍼즐 입력과 판정, 상태 관리, 데이터 기반 이벤트, 저장·복원 시스템을 개발하고 팀 게임 두 편의 출시를 경험했습니다. 최근에는 AI 코딩 도구를 활용한 전투 스킬 프로토타입과 QA 도구를 제작하고, AI 서비스의 데이터 정제 및 배포를 담당했습니다.

[Notion 포트폴리오](https://rich-ulna-bb7.notion.site/Gameplay-Programmer-Portfolio-a5cdb6505b7c8384866b0146f6e5171a) · [프로젝트별 기여 범위](./01_Project_Contribution.md) · [소스코드 인덱스](./02_SourceCode_Index.md)

## 게임 개발

| 프로젝트 | 담당 작업 | 코드 및 결과물 |
| --- | --- | --- |
| **Unity Skill Logic Prototype** (2026.07) | 개인 학습 프로젝트. 스킬 데이터와 실행 상태 분리, 대상·사거리·쿨타임 판정. 강의와 AI 코드 생성·수정 도움을 받아 구현하고 Unity에서 직접 테스트. | [코드](./05_SourceCode/00_UnitySkillLogicPrototype/) · [기술 노트](./03_Technical_Notes/00_UnitySkillLogicPrototype_Architecture_Verification.md) · [시연](https://youtu.be/QM03HsZIwEM) |
| **필연과 우연** (2024.03–2026.01) | 6인 팀 / 클라이언트·시스템 프로그래머. 퍼즐 입력 및 배치 판정, 행동력·날짜 전환, SFX 채널 관리. | [코드](./05_SourceCode/01_Fate_RuntimeSystems/) · [플레이 영상](https://youtu.be/kjaH9fDRmMo) · [STOVE](https://store.onstove.com/ko/games/102828) |
| **네 발자국** (2025.03–2026.02) | 4인 팀 / 메인 클라이언트 프로그래머 및 초기 콘셉트 기획. CSV 이벤트, 대사 큐, 저장·복원, 플레이 로그 수집 및 재전송. | [코드](./05_SourceCode/02_FourFootsteps_DataDrivenSystems/) · [플레이 영상](https://youtu.be/013OU2ZJlbk) · [STOVE](https://store.onstove.com/games/103726) |
| **Hey Cheese!** (2025.03–07) | 4인 팀 / 미니게임 클라이언트 개발. 4종 미니게임의 터치 입력, 시간 제한, 완료 조건 및 피드백. | [코드](./05_SourceCode/03_HeyCheese_MinigamePrototypes/) · [기술 노트](./03_Technical_Notes/05_HeyCheese_Minigame_Logic.md) · [플레이 영상](https://youtu.be/4RVUEoXP8Yw) |

## 구현 사례

| 문제 또는 요구사항 | 처리 방식 | 기술 노트 |
| --- | --- | --- |
| 스킬 발동 조건과 쿨타임 | 대상과 사거리 검사, 실행 성공 시 쿨타임 적용, 다중 Collider 중복 피해 방지 | [스킬 검증](./03_Technical_Notes/00_UnitySkillLogicPrototype_Architecture_Verification.md) |
| 행동력 중복 차감 | 반복 입력과 상태 전환 중 재진입 방어 | [행동력 시스템](./03_Technical_Notes/01_Fate_ActionPointManager.md) |
| 중요 효과음 누락 | 우선순위, 예약 채널, 반복 클릭 제어 | [SFX 채널](./03_Technical_Notes/02_Fate_SFX_Priority_Channel.md) |
| 콘텐츠 추가 시 코드 수정 부담 | CSV 이벤트 데이터와 조건 판정·결과 실행 분리 | [이벤트 시스템](./03_Technical_Notes/03_FourFootsteps_CSV_Event_System.md) |
| 저장 실패와 데이터 복원 | 임시 파일 교체, 백업, 역직렬화 예외 처리 | [Save/Load](./03_Technical_Notes/04_FourFootsteps_SaveLoad_System.md) |

[런타임 문제 및 수정 기록](./04_Runtime_Issue_Analysis/Runtime_Issue_Analysis.md)

## 개발 도구와 서비스 통합

| 프로젝트 | 담당 작업 | 자료 |
| --- | --- | --- |
| **Unity QA Companion** (2026) | 이슈·테스트 케이스·버그 리포트 관리 흐름, 프롬프트 및 JSON 검증 규칙 설계. 웹 코드 생성·수정에 AI 활용. 실제 빌드 테스트 판정은 사람이 수행. | [기술 노트](./03_Technical_Notes/06_UnityQACompanion_AI_Workflow.md) · [GitHub](https://github.com/jieundino/Unity-QA-Companion) · [데모](https://unity-qa-companion.vercel.app/) |
| **읽어볼래** (2026.11–12) | 6인 팀 / PM·데이터 담당. 키워드 표준화, 추천 정책 조율, API 연동 확인, Azure VM·Docker 배포 및 통합 테스트. | [담당 업무와 배포 사례](./03_Technical_Notes/07_Readable_Service_Integration.md) |

## 출시 및 연구 성과

- 필연과 우연: STOVE·App Store 출시, 2025 BIC·Beaver Rocks 전시(팀 공동 성과).
- 네 발자국: 2026.02 STOVE 출시, 2026.04까지 별도 후속 연구. [학술지 논문 제1저자](https://doi.org/10.22819/kscg.2026.39.4.002).
- Hey Cheese!: Android 테스트 빌드, 일반 초등학생 30명 파일럿 테스트. [JCCT 논문 제3저자](https://doi.org/10.17703/JCCT.2025.11.6.321).

[성과 및 참고 자료](./docs/EVIDENCE_AND_SCOPE.md)

## 코드 열람 안내

팀 게임에서 담당한 코드와 AI의 코드 생성 도움을 받은 개인 스킬 프로토타입을 구분했습니다. [AI 협업과 기능 검증](./docs/AI_ASSISTED_DEVELOPMENT.md)에 프로젝트별 AI 활용 범위를 기록했습니다.

이 저장소는 코드 리뷰용 선별 자료입니다. 원본 Unity 프로젝트의 Scene, Prefab, 데이터 및 리소스가 필요하므로 독립 실행본이 아닙니다.
