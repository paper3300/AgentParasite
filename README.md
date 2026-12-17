# AgentParasite

> A play-helper agent that "attaches" to PC games (Unity / Unreal): it bakes game data into a local wiki and answers in-game questions using your live character state. **Status: design phase — no code yet.**

PC 게임(Unity·Unreal)에 붙는 플레이 헬퍼 Agent 입니다.

- **Bake**: 게임 파일에서 데이터 테이블과 코드 구조를 뽑아 로컬 Wiki 로 만듭니다.
- **Runtime**: 플레이 중 내 레벨·장비·인벤토리·현재 맵을 읽습니다.
  - Memory 모드: 읽기 전용 메모리 읽기 (보호 기법이 없는 게임만)
  - Vision 모드: 화면 캡처 + OCR·비전 모델 + Bake DB 매칭 (모든 게임)
- **Agent**: MCP 서버로 Claude Desktop·Claude Code 같은 Agent 에 연결해 "지금 뭘 끼는 게 좋아?", "내 레벨에 어디서 사냥해?" 에 근거와 함께 답합니다.

## 상태

설계 단계입니다. 지금 저장소에는 기획·설계 문서만 있습니다.

| 문서 | 내용 |
|---|---|
| [PRD](docs/PRD.md) | 문제·목표·비목표·기능 요구사항·마일스톤 |
| [00 구현 가능성 검토](docs/design/00-구현-가능성-검토.md) | 엔진별 가능성, 패치 대응, 보호 기법 있는 게임의 처리 |
| [01 REA 벤치마킹](docs/design/01-REA-벤치마킹.md) | [REA](https://github.com/morluto/rea) 분석과 가져올 기술 |
| [02 아키텍처](docs/design/02-아키텍처.md) | 계획 구조·핵심 규칙·MCP 도구·패치 대응 |

## 원칙

- **읽기만 합니다.** 메모리 쓰기, DLL 인젝션, 입력 자동화(봇·매크로)는 만들지 않습니다.
- **보호 기법을 우회하지 않습니다.** 안티치트가 있는 게임은 Vision 모드만 씁니다.
- **추출 데이터를 공유하지 않습니다.** Bake 결과는 사용자 PC 에만 두고, 저장소·공유 기능에 넣지 않습니다.
- **비상업.** 게임 운영에 해를 끼치는 용도로 쓰지 않습니다.

자세한 내용은 [DISCLAIMER](DISCLAIMER.md) 를 보세요.

## 계획 스택

C# / .NET 10, SQLite + FTS5, MCP (stdio). 엔진 어댑터 후보: Il2CppDumper·Cpp2IL·AssetStudio·CUE4Parse·ICSharpCode.Decompiler.

## 라이선스

[MIT](LICENSE)
