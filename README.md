# Hello_World!

**플레이어의 선택과 퀘스트 진행에 반응하는 생성형 AI NPC 게임 프로토타입**

Unity에서 플레이어가 마을을 탐색하고, NPC와 대화하며, 사과 수집 퀘스트를 진행하는 경험을 구현했습니다. OpenAI Chat Completions API를 연동해 대화 이력, 현재 선택, NPC 페르소나, 퀘스트 상태를 바탕으로 NPC의 대사와 후속 선택지를 생성했습니다.

### 시작 씬

<p align="center"><img width="1440" height="755" alt="시작 씬 구현 기록 1" src="https://github.com/user-attachments/assets/f148f993-54c2-46d1-a86b-33f9655c1b47" /></p>

<p align="center"><img width="1438" height="742" alt="시작 씬 구현 기록 2" src="https://github.com/user-attachments/assets/9cff98cb-0970-4a9f-bdc9-da83e43917f4" /></p>

## 기획 배경과 목표

플레이어가 같은 NPC를 다시 만나도 이전 대화와 현재 진행 상황에 맞는 반응을 보여주려면, 고정 대사 방식에서는 상황별 대사와 분기를 미리 작성해야 합니다. 이 프로토타입에서는 **탐색 → NPC 대화와 선택 → 퀘스트 수행 → NPC 반응**이라는 플레이 흐름에 생성형 AI를 적용해, 상황별 대사와 선택지를 확장할 수 있는지 탐색했습니다. NPC마다 역할과 말투를 다르게 설정해 퀘스트, 상담 요청, 퀴즈처럼 상호작용의 목적도 구분했습니다.

## 핵심 콘텐츠와 구현 결과

### 마을 탐색과 아이템 수집

플레이어는 방향키로 이동하며, NPC는 `NPCWander`로 자유롭게 이동합니다. 바닥의 사과 프리팹과 충돌하면 수집 개수가 1 증가합니다. 시간 흐름에 따라 스카이박스가 바뀌도록 구현했습니다.

<p align="center"><img width="1440" height="747" alt="플레이어 이동과 NPC 자유 이동 구현 화면" src="https://github.com/user-attachments/assets/995a13ea-776a-435f-88d7-8d95907ce1b4" /></p>

<p align="center"><img width="1439" height="757" alt="마을에 배치된 수집용 사과 프리팹" src="https://github.com/user-attachments/assets/4f01014f-3966-4214-8bee-6724482cbcc6" /></p>

### NPC 대화와 선택지

NPC 근처에서 **E** 키를 누르면 대화창이 열리고 플레이어와 NPC의 이동이 멈춥니다. NPC 대사를 읽고 **다음** 버튼을 누르면 선택지 두 개가 표시됩니다. 선택하면 OpenAI 응답이 대화창에 표시되고, **Q** 키로 끝내면 NPC가 작별 인사를 합니다.

<p align="center"><img width="1282" height="515" alt="NPC 대화 및 API 연동 구현 기록 1" src="https://github.com/user-attachments/assets/260a1e9b-5794-47b7-88c9-e0174ce03c31" /></p>

<p align="center"><img width="1265" height="584" alt="NPC 대화 및 API 연동 구현 기록 2" src="https://github.com/user-attachments/assets/5b3770a4-5f3a-4f53-aeeb-c06c739ddb1e" /></p>

### 사과 수집 퀘스트

퀘스트가 비활성 상태일 때 NPC가 **사과 3개 모으기** 퀘스트를 부여하도록 설정했습니다. 사과를 수집하며 진행 상태를 갱신하고, 완료 시 NPC가 긍정적인 반응을 출력합니다.

<p align="center"><img width="689" height="656" alt="사과 수집 퀘스트 로그" src="https://github.com/user-attachments/assets/67ff00a9-cadd-4a75-b905-33f89a478bfc" /></p>

## 기술적 의사결정

### AI 응답을 대화 UI에 연결

NPC 대사와 플레이어 선택지를 UI에 연결하기 위해 시스템 프롬프트에서 `npc`, `option_a`, `option_b`를 담은 단일 JSON 객체를 출력하도록 지시했습니다. Few-shot 예시로 응답 형식을 제시하고, `System.Text.Json`으로 JSON을 직렬화·역직렬화했습니다.

### 게임 상태와 대화 이력을 요청에 포함

`OpenAIConnector`는 API 호출 직전에 `QuestManager`의 상태를 읽어 프롬프트에 삽입합니다. `QuestManager.questIsActive == false`이면 사과 3개 수집 퀘스트를 부여하도록 지시합니다. 각 요청에는 NPC 페르소나와 JSON 형식 지시, `conversationHistory` 전체, 플레이어의 현재 선택 또는 행동을 포함합니다.

<p align="center"><img width="734" height="464" alt="NPC 대화와 OpenAI API 통신 기록" src="https://github.com/user-attachments/assets/1379259e-34ff-422c-af35-c6c82936017e" /></p>

<p align="center"><img width="664" height="268" alt="대화 이력 초기화 및 저장 구현 기록" src="https://github.com/user-attachments/assets/f4ef0534-9858-42b2-bad4-106b891ec28b" /></p>

### 인스펙터에서 캐릭터 프롬프트 편집

Unity 인스펙터에서 플레이어 및 각 NPC의 프롬프트를 수정할 수 있도록 구성했습니다. NPC별로 퀘스트 제안, 상담 요청, 퀴즈 출제와 같은 역할을 설정했습니다.

<p align="center"><img width="638" height="637" alt="Unity 인스펙터의 플레이어 프롬프트 설정" src="https://github.com/user-attachments/assets/4f84d0c1-a6c6-4255-8c81-16afd82e217a" /></p>

<p align="center"><img width="570" height="488" alt="Unity 인스펙터의 NPC별 프롬프트 설정" src="https://github.com/user-attachments/assets/ce769c79-447e-42e0-8625-cfdfa5ba2a92" /></p>

### 기술 스택과 씬 구조

| 구분 | 사용 기술 |
| --- | --- |
| 게임 엔진 | Unity, C# |
| LLM | OpenAI Chat Completions API, `gpt-3.5-turbo` |
| 네트워크 | C# `HttpClient`(비동기 처리), Unity `UnityWebRequest` |
| 데이터 처리 | `System.Text.Json` |
| 프롬프팅 | Few-shot Prompting, 시스템 프롬프트를 통한 JSON 응답 형식 지정 |

```text
IslandScene
├─ Main Camera
├─ Directional Light
├─ village scene
├─ Player
├─ NPC1_Happy
├─ NPC2_Crying
├─ NPC3_Happy
├─ NPC4_Crying
├─ NPC5_Idle
├─ NavMeshRoot
├─ Canvas
│  └─ talkPanel
│      ├─ NameText
│      ├─ BodyText
│      └─ Buttons
│         ├─ NextBtn
│         ├─ OptionA
│         │   └─ Text (TMP)
│         └─ OptionB
│             └─ Text (TMP)
├─ DialogueSystem
└─ ApiManager
```

## 향후 검증 계획 및 KPI

아래 지표는 재현 가능한 빌드를 확보한 뒤 플레이테스트에서 수집할 **후속 검증 항목**입니다. 현재 저장소에 기록된 정량 측정값은 없습니다. 동일한 씬과 퀘스트를 기준으로 고정 대사 버전과 AI 대화 버전을 비교하는 방식으로 설계할 수 있습니다.

| 검증 질문 | 측정 지표 | 의사결정 |
| --- | --- | --- |
| 첫 대화가 플레이어의 다음 행동으로 이어지는가? | 첫 대화 시작 세션 중 첫 선택지 응답률, 퀘스트 수락률, 수락 세션 중 완료율 | 이탈이 큰 구간의 대사, 선택지, 퀘스트 안내를 조정 |
| NPC와 다시 대화할 이유가 있는가? | 첫 대화를 마친 세션 중 같은 NPC와 두 번째 대화를 시작한 비율 | NPC별 역할과 상황별 반응의 차이가 충분한지 검토 |
| AI 대화를 운영 가능한 수준으로 제공할 수 있는가? | NPC 응답 지연 p95, JSON 파싱 실패율, 대화 세션당 API 비용 | 응답 대기 기준과 모델·대화 이력 관리 방식 결정 |

## 프로젝트 한계와 회고

**원본 Unity 프로젝트 파일은 소실되었으며 복구하지 못했습니다.** C# 파일 덮어쓰기 과정에서 Unity의 자동 재컴파일이 발생했고, `Library` 컴파일 캐시와 씬 내부 연결 데이터에 문제가 생겼습니다. 씬의 YAML 참조 ID를 수동으로 맞춰야 하는 상태였고, 원래 씬과 연결을 복원하지 못했습니다.

현재 저장소의 C# 코드와 당시 스크린샷으로 구현 내용을 확인할 수 있습니다. 남아 있는 자료만으로는 원본 프로젝트를 열거나 당시 실행 상태를 그대로 재현할 수 없습니다.

<p align="center"><img width="868" height="874" alt="원본 Unity 프로젝트 소실과 복구 문제 기록" src="https://github.com/user-attachments/assets/be4bf3d2-471e-4aec-9c14-91b60d788292" /></p>
