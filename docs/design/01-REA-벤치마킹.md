# 01. REA 벤치마킹 — AgentParasite 설계에 가져올 기술

- 분석 대상: GitHub `morluto/rea` ("REA: Reverse Engineer Anything", MIT, npm `rea-agents`, 사이트 rea.tools)
- 분석 기준 커밋: `be2c886aa4388169885b3908a09e80c6fdd6e475` (2026-12-17 09:55:11 +0800, "perf(evidence): skip fitting chunks in JSON pages (#20116)")
- 패키지 버전: 7.1.0 (`.claude-plugin/plugin.json`, `server.json`)
- 받은 방법: `git clone --depth 1` 으로 로컬 임시 폴더에 받았다. 받은 코드는 읽기만 했고 `npm install`·빌드·스크립트는 하나도 실행하지 않았다.
- 조사 방법: README·AGENTS.md·`docs/rea-guide.md`·스킬·계약·도메인 코드는 직접 읽었다. MCP 도구 설계, Unity/.NET/엔진 판별, 런타임·Evidence 저장의 세 영역은 읽기 전용 하위 조사로 나눠 읽혔고, 그 결과 중 설계에 영향이 큰 주장은 원본 파일을 다시 열어 확인했다. 다시 확인하지 못한 것은 맨 끝 "확인 못 한 것"에 적었다.
- 이 문서의 경로는 따로 말하지 않으면 REA 저장소 루트 기준이다.

---

## 요약

가져올 것 Top 8:

1. **Evidence 레코드 형식**: 결과마다 `confidence`(observed/derived/inferred), `limitations[]`, 출처 위치, 내용 해시 ID 를 붙인다. Bake 산출물·스키마 매핑·Wiki 문장의 근거 형식으로 그대로 쓴다. (`src/domain/evidence.ts`)
2. **계약 하나를 CLI 와 MCP 가 함께 쓰는 구조**: 도구를 이름·입력·출력 스키마·효과(effects)를 가진 계약 객체로 선언하고, MCP 서버와 CLI 는 그 계약에 붙는 얇은 어댑터만 둔다. C# 에서는 record 와 JSON Schema 생성으로 바꿔 만든다. (`src/contracts/toolContractTypes.ts`, `src/cli/contractCommand.ts`)
3. **전달 예산과 허용 한도를 나누는 규칙**: 응답이 크다고 거절하지 않는다. 기본 32 KiB 를 넘으면 요약과 `evidence_id`, 그리고 다음에 부를 페이지 호출(`next`)을 돌려준다. `get_player_state`·`search_wiki` 결과 설계에 그대로 쓴다. (`docs/reference/limits-and-recovery.md` "Agent result budget")
4. **엔진 판별 결과 형식**: 바이트 근거로 후보를 내고, 후보마다 확신도(derived/inferred)와 근거 파일, 다음에 할 조사(`next_probes`)를 붙인다. 안티치트는 "경로로만 판별, 실제 동작 여부는 unknown" 으로 둔다. Detect 단계의 출력 형식이 된다. (`src/domain/desktopApplicationProjection.ts`, `docs/desktop-applications.md`)
5. **캐시 키와 대상 식별**: 캐시 키는 `대상 SHA-256 + 분석기 + 프로필 + 연산 + 인자` 로 잡는다. 파일 stat 값(크기·mtime 등)이 그대로면 해시를 다시 계산하지 않는다. 폴더는 트리 다이제스트로 식별한다. 패치 감지와 Bake 캐시가 이 방식을 따른다. (`src/domain/analysisSnapshot.ts`, `src/filesystem/FileStatStamp.ts`, `docs/reference/directory-identity.md`)
6. **빌드 간 멤버 매칭 단계**: 정확한 CIL·시그니처 일치 → 시그니처만 일치 → 본문 구조 일치 순으로 짝짓고, 애매한 것은 짝짓지 않고 unknown 으로 남긴다. 패치 뒤 이름 기반 오프셋 맵을 다시 만들 때의 매칭 규칙으로 쓴다. (`docs/guides/managed/managed-code-analysis.md` 575행 이후)
7. **효과 선언에서 MCP annotation 을 만드는 방식과 오류 계약**: 도구마다 `launchesProcess`·`mutatesTarget` 같은 효과를 선언하고 거기서 `readOnlyHint` 등을 계산한다. 오류에는 `code`·`category`·`retryable`·`retry_class`·`remediation` 을 붙이고, 사람이 정해야 할 일이면 그렇다고 알린다. (`src/contracts/toolEffects.ts`, `docs/error-contract.schema.json`)
8. **도구 목록이 차지하는 토큰 관리**: 도구 패밀리 단위로 노출하고, 처음에는 최소 도구와 `discover_tools` 만 내보내는 hot-cold 카탈로그를 둔다. 조사 절차는 타입 검사된 프롬프트 계약으로 정의한다. 대상에서 나온 텍스트는 untrusted 로 표시한다. (`src/server/ProgressiveToolCatalog.ts`, `src/contracts/promptContracts.ts`)

덧붙여 Vision 모드에는 REA 의 Windows 읽기 전용 관찰 기법도 참고할 만하다. 창 캡처 전에 응답 없음·최소화 여부를 확인하고, 대상 프로세스의 exe 가 고정해 둔 SHA-256 과 같은지 확인한다. (`native/windows/src/ui.cc`, `native/windows/src/process_sample.cc`)

**REA 에 없는 것**: 프로세스 메모리 읽기(ReadProcessMemory 등), OCR, Unreal 파싱, IL2CPP 필드 오프셋 계산, Unity 에셋 내용 파싱은 REA 에 없다. Memory 모드와 Bake 의 데이터 추출은 REA 에서 가져올 코드가 없으니 원래 계획한 C# 라이브러리로 만든다.

---

## REA 개요

### 목적

"코딩 에이전트가 앱·게임·웹사이트를 소스 없이 들여다보고, 기능이 어떻게 동작하는지 근거와 함께 설명하고, 재현까지 하게 한다"(README.md "What REA does"). 사용자는 사람이 아니라 **에이전트가 1차 사용자**라고 못 박는다. AGENTS.md "Product and Authority" 는 "Agents are REA's primary users, so design tools and results for agent use first" 라고 쓴다. 분석은 로컬에서만 하고, 결과에는 근거와 한계를 붙인다.

### 구조도

```
 [에이전트(Claude Code 등)]                          [터미널 사용자]
        │ MCP (stdio 기본, 선택 시 HTTP /mcp)                 │ CLI (rea <command> --json)
        ▼                                                    ▼
 src/server/  (EvidenceMcpServer, 지연 카탈로그,        src/cli/  (계약 → CLI 플래그 투영)
              registerToolFamilies, 프롬프트)                 │
        └──────────────┬──────────────────────────────────────┘
                       ▼   (둘 다 같은 계약·같은 워크플로우)
              src/contracts/  ToolContract(name, zod input/output, effects, examples)
                       ▼
              src/application/  공용 워크플로우 (executeArtifactInspection, executeProviderOperation ...)
                       ▼
       src/ports/ (AnalysisProvider, 관찰 포트)  ← src/composition/ 에서 조립
                       ▼
   어댑터: src/ghidra, src/ida, src/hopper, src/kuna, src/jeb, src/frida ...  ── bridge/* (Java·Python·Swift 브리지)
           src/il2cpp, src/dotnet, src/artifacts (자체 TS 파서)               native/windows (C++ N-API 애드온)
                       ▼
              src/domain/  Evidence·Unknown·Result·오류·정규 다이제스트 (I/O 없음)
```

의존 방향 규칙은 "domain semantics and contracts → provider adapters → shared application workflows → CLI/MCP adapters" 이다(AGENTS.md 23행). 실행 진입점은 `scripts/rea.mjs` 다. 명령에 따라 MCP 런타임(`dist/mcp/main.js`)이나 CLI 런타임(`dist/cli-runtime/cli.js`)을 불러온다. `dist/` 는 빌드 산출물이라 이 분석에서 열지 않았다.

### 핵심 모듈

| 모듈 | 역할 | 근거 파일 |
|---|---|---|
| `src/domain/` (약 2,200 파일) | Evidence·Bundle·Unknown·Result·오류 대수·정규 JSON 다이제스트. 외부 도구 코드는 없다 | `src/domain/evidence.ts`, `evidenceBundle.ts`, `residualUnknown.ts`, `result.ts`, `analysisErrorBase.ts`, `canonicalDigest.ts` |
| `src/contracts/` | 도구·프롬프트 계약, 효과→annotation, 광고용 스키마 축약 | `toolContractTypes.ts`, `toolEffects.ts`, `promptContracts.ts`, `advertisedDialect.ts`, `toolFamilyIds.ts` |
| `src/application/` | CLI·MCP 공용 워크플로우, 세션 기록, 스냅샷 캐시 | `src/application/binary/AnalysisSnapshotCache.ts`, `BinarySessionRecords.ts` |
| `src/ports/`, `src/composition/` | 분석기 포트 정의와 조립 | `src/ports/AnalysisProvider.ts`(445행: `AnalysisProvider`, `AnalysisClient`, `ProviderAvailability`, `ProviderTargetSupport`) |
| `src/server/` | MCP 어댑터: 계약 바인딩, 지연 카탈로그, 보존 Evidence 리소스, 서버 안내문 | `createServer.ts`, `DeferredEvidenceMcpServer.ts`, `ProgressiveToolCatalog.ts`, `retainedEvidenceResource.ts`, `serverInstructions.ts`, `recoveryInstructions.ts` |
| `src/cli/` | CLI 어댑터 | `contractCommand.ts`, `contractCliSchemaProjection.ts`, `cliEvidenceRetention.ts` |
| 분석기 어댑터 | Ghidra·IDA·Hopper·Kuna·JEB·Rizin·Frida·GDB | `src/ghidra/`, `src/ida/`, `src/hopper/`, `src/kuna/`, `bridge/ghidra/*.java` |
| 포맷 파서 | IL2CPP 메타데이터, ECMA-335, UnityFS, Godot PCK 등 수십 종 | `src/il2cpp/`, `src/dotnet/`, `src/artifacts/UnityFsArtifactReader.ts`, `src/artifacts/artifactFormats.ts` |
| `src/process/` | 자식 프로세스 소유·식별·정리 | `ProcessRunTokenObservations.ts`, `TokenOwnedTermination.ts`, `ProcessOwnershipIdentity.ts` |
| `native/windows/` | Windows 전용 C++ 애드온: Job Object, 프로세스 샘플, UI 관찰 | `native/windows/src/process.cc`, `process_sample.cc`, `ui.cc` |
| `.agents/skills/` | 배포용 스킬(에이전트 지침)과 기여자용 스킬 | `.agents/skills/reverse-engineer-anything/SKILL.md` + `references/*.md` |
| 배포 매니페스트 | Claude Code·Codex·Cursor 플러그인, MCP 레지스트리 | `.claude-plugin/plugin.json`, `.codex-plugin/`, `.cursor-plugin/`, `server.json`, `mcp.json` |

규모(이 커밋): `src/` 약 5,750 파일, `tests/` 약 3,460 파일, `docs/` 257 파일. 도구는 2026-11-05 측정에서 234개, 프롬프트 6개다(`docs/verification/mcp-catalog-codex-2026-11-05.md`).

---

## 기술별 분석

각 항목은 "REA 는 어떻게 하나 → AgentParasite 적용" 순서로 쓴다. 적용 분류는 **그대로**(개념·형식을 거의 그대로 옮김) / **바꿔서**(어떻게 바꾸는지 적음) / **안 씀**(이유) 셋 중 하나다.

### T1. 계층 구조와 의존 방향

- **REA**: domain(순수, I/O 없음) → contracts → ports → providers·composition → application → server/cli 순서다. 도메인과 애플리케이션 계층에는 분석기 고유 코드를 두지 않는다(AGENTS.md "Architecture and Cleanup", `docs/rea-guide.md` "2. Provider-neutral domain with adapter boundaries"). 외부 도구 형식을 해석하는 일은 경계에서 한 번만 하고, 소비자는 그 결과를 다시 해석하지 않는다(`docs/development/tool-design.md` "Interpret boundary facts once").
- **적용: 바꿔서.** C# 솔루션을 프로젝트 단위로 나누고 참조 방향으로 이 규칙을 강제한다.
  - `Domain` 은 어떤 프로젝트도 참조하지 않는다.
  - Il2CppDumper·Cpp2IL·AssetRipper·CUE4Parse 의 타입은 각 `Providers.*` 프로젝트 밖으로 나오지 않게 한다. REA 의 어댑터 규칙("Does not leak third-party types outside the adapter", `docs/architecture-patterns.md` "Mapping logic in the adapter")과 같다.
  - Memory·Vision 두 Runtime 백엔드도 같은 포트(`IGameStateReader`) 뒤에 둔다.

### T2. 계약 하나로 CLI·MCP 를 함께 만든다

- **REA**:
  - `ToolContract` 하나에 `name, title, description, kind, inputSchema(zod), outputSchema(zod), effects, sessionEffects, annotations, examples[]` 가 있다(`src/contracts/toolContractTypes.ts`). 깔끔한 예는 `src/contracts/analysisSettingsContracts.ts` 다.
  - MCP 는 이름으로 핸들러를 계약에 묶는다(`src/server/contractToolBindings.ts`).
  - CLI 는 같은 zod 스키마에서 플래그를 만든다(`src/cli/contractCliSchemaProjection.ts`).
  - 도구 패밀리 ID 마다 등록 함수가 없으면 컴파일 오류가 난다(`src/server/createServer.ts`, `src/contracts/toolFamilyIds.ts`).
  - "카탈로그 순서가 연산이나 스키마를 고르게 해서는 안 된다"(AGENTS.md 41행).
- **적용: 바꿔서.**
  - C# 에서는 도구마다 `record XxxInput`, `record XxxOutput` 과 `ToolContract` 메타(이름·설명·효과·예시)를 하나의 정적 목록에 둔다.
  - MCP 서버와 CLI(`agentparasite get-player-state --json`)가 같은 `Application` 핸들러를 부른다.
  - CLI 가 있으면 MCP 클라이언트 없이 Bake·Runtime 을 시험할 수 있고, 테스트도 같은 경로를 탄다.
  - JSON Schema 는 record 에서 생성하고, 생성한 스키마를 테스트로 고정한다(golden). REA 는 "SDK 변환 뒤의 JSON Schema 를 실제 클라이언트로 검증하라"고 한다(AGENTS.md 41행).

### T3. 도구 이름 규칙과 도구 형태

- **REA**:
  - 이름은 snake_case `동사_명사` 다. 예: `open_binary`, `inspect_il2cpp_metadata`, `search_strings`, `compare_artifacts`, `record_unknown`.
  - 도구 형태(shape)는 `inspect` / `search`·`list` / `trace` / `compare` / `workflow` / `observe`·`capture` 여섯 가지다. 이것은 "접두사 강제가 아니라 작업 모양"이다(`docs/development/tool-design.md` "Choose the tool shape").
  - 서로 다른 탐색·실행·변경 모드를 한 도구에 섞지 말라고 한다.
  - 설명은 앞 240자 안에서 도구가 무엇인지 드러나게 쓴다(tool-design.md "Write descriptions for selection and a valid first call").
- **적용: 그대로.** 이름은 `get_player_state`, `search_wiki`, `inspect_game`, `compare_builds` 처럼 쓴다. Runtime 읽기(observe)와 모드 전환(세션 변경)은 다른 도구로 나눈다.

### T4. 결과 봉투(structured results)

- **REA**:
  - 성공 결과의 모든 사실은 `structuredContent` 에 넣고, 첫 텍스트 블록은 같은 값을 직렬화한 것이다. 그래서 텍스트만 넘기는 클라이언트도 모든 사실을 받는다(`docs/reference/mcp-contracts.md` 32–38행 부근).
  - Evidence 레코드 필드는 `evidence_id`(`ev_<sha256>`), `subject`, `provider`, `analysis_profile`, `operation`, `parameters`, `raw_result`, `normalized_result`, `confidence`, `authority`, `environment`, `limitations[]`, `relationship_coverage`, `locations[]`, `evidence_links[]` 다(`src/domain/evidence.ts` 206–238행, 직접 확인).
  - 대상에서 온 텍스트가 섞일 수 있는 결과에는 `_meta.provenance: {untrusted_content: true, source: "analysis_target"}` 를 붙인다(mcp-contracts.md 840–881행 부근).
  - `outputSchema` 광고는 기본으로 끈다. 출력 스키마가 `tools/list` 의 약 92% 를 차지했기 때문이다. 대신 서버에서 결과를 검증한다(mcp-contracts.md 2778–2790행 부근, `REA_MCP_OUTPUT_SCHEMA_PROFILE`).
  - 입력 스키마는 광고용으로 5,000바이트·깊이 10·루트 `anyOf` 금지인 축약 형태로 바꾸고, 실제 검증은 원래 스키마로 한다(`src/contracts/advertisedDialect.ts`).
- **적용: 바꿔서.** AgentParasite 결과 봉투 초안:

  ```json
  {
    "game": { "game_id": "...", "build_sha256": "...", "engine": "unity-il2cpp" },
    "source": "memory | vision | bake",
    "observed_at": "2026-12-17T10:00:00Z",
    "values": { "level": { "value": 57, "confidence": "observed", "validation": "in-range", "mapping_id": "map_..." } },
    "limitations": ["..."],
    "unknowns": [{ "field": "current_map", "reason": "mapping-unverified" }],
    "evidence_id": "ev_..."
  }
  ```

  - 값마다 확신도와 범위 검증 결과를 붙인다. Memory 로 읽은 값은 `observed`, Vision 으로 읽은 값은 OCR 신뢰도를 함께 단 `inferred` 로 둔다.
  - 게임 데이터 텍스트(아이템 설명, NPC 대사 등)를 Wiki 에서 돌려줄 때는 REA 의 `untrusted_content` 표시를 그대로 쓴다. 덤프·에셋 안의 문자열은 지시가 아니라 데이터다.
  - outputSchema 는 도구 수가 적으면(30개 안팎) 켜 두어도 된다. 도구 수가 늘면 REA 처럼 끄는 옵션을 둔다.

### T5. 큰 결과: 전달 예산·페이지·보존 Evidence

- **REA**:
  - 규칙은 둘로 나뉜다.
    - **허용 한도**(admission limit)는 작업을 거절하거나 멈춘다. 실제 포맷·프로토콜·자원 제약일 때만 둔다.
    - **전달 예산**(delivery budget)은 "never refuses" 다. 전체 결과는 보존하고 크기만 줄여 보낸다(tool-design.md 293–317행 부근).
  - `delivery.agent_result_budget_bytes` 의 기본값은 32,768바이트다. Claude Code 가 25,000토큰을 넘는 MCP 결과를 컨텍스트 밖으로 빼고, 조밀한 JSON 이 약 2.9바이트/토큰이라 약 11,000토큰(상한의 절반 이하)으로 잡았다(`docs/reference/limits-and-recovery.md` "Agent result budget", 직접 확인).
  - 예산을 넘으면 `{summary, delivery}` 를 돌려준다. `delivery` 에는 `budget_bytes, complete_bytes, estimated_complete_tokens, evidence_id, retained, next, note` 가 있고, `next` 는 전체를 페이지로 보는 정확한 호출이다.
  - `detail: "complete"` 를 주면 강제로 전부 보낸다.
  - 범용 페이지 도구는 `inspect_analysis_view` 로, `{kind:"evidence-json", offset, limit}` 형태다. 리소스 템플릿 `rea://evidence/{evidence_id}` 도 있다(`src/server/retainedEvidenceResource.ts`).
  - 다른 도구에 큰 결과를 다시 넘길 때는 `{kind:"retained-evidence", evidence_id}` 참조로 넘긴다(tool-design.md "Compose declared Evidence inputs").
  - 이 커밋 자체가 페이지 계산 최적화다. `src/domain/analysisView/evidenceJsonView.ts` 의 `budgetedPageEnd` 를 보라.
- **적용: 그대로(원칙), 바꿔서(크기).**
  - `get_player_state` 는 기본으로 요약(레벨·직업·장비 슬롯별 이름·골드·맵)만 준다. 장비 세부 스탯이나 인벤토리 전체는 `detail` 이나 페이지로 받는다.
  - `search_wiki` 는 상위 N개 발췌와 `page_id` 를 주고, 본문은 `read_wiki_page` 로 끊어 읽게 한다.
  - Bake 덤프 검색(`search_dump_types`)은 반드시 `limit/offset` 을 둔다. REA 도 고카디널리티 도구에는 per-call 한계를 필수로 둔다(tool-design.md 318행 부근).
  - 예산 기본값은 REA 의 근거(25k 토큰 상한, 바이트/토큰 비율)를 그대로 따르되, 게임 질의 응답은 훨씬 작으므로 요약 기본값을 8–16 KiB 수준으로 낮춰 시험한다. 이 수치는 제안이고 아직 측정하지 않았다.

### T6. 도구 수·컨텍스트 관리

- **REA**:
  - `REA_MCP_TOOL_FAMILIES` 로 19개 패밀리 중 일부만 노출한다.
  - `REA_MCP_TOOL_CATALOG_PROFILE=hot-cold` 이면 처음에 `binary_session, open_binary, close_binary, get_evidence_bundle` 과 `discover_tools` 만 보이고, 찾아서 불러온 도구는 `tools/list_changed` 로 알린다(`src/contracts/catalog/catalogDiscovery.ts`, `src/server/ProgressiveToolCatalog.ts`).
  - 실제 토큰 비용은 바이트가 아니라 실제 하네스의 `input_tokens` 로 잰다(`docs/mcp-catalog-evaluation.md`).
  - Claude Code 에서 도구 검색 없이 전체 카탈로그를 실으면 요청마다 약 496 KB(약 68–120k 토큰)였다(`docs/getting-started/client-configuration.md` 476–486행 부근, 하위 조사 보고. 직접 확인하지 않음).
- **적용: 바꿔서.** AgentParasite 는 도구가 20–30개 수준일 것이라 hot-cold 는 처음엔 필요 없다. 대신 패밀리 구분(`play`: 플레이 질의, `bake`: 덤프·매핑, `admin`: 진단)을 처음부터 넣는다. 일반 사용자가 쓰는 Claude Desktop 설정에는 `play` 만 노출하는 기본값을 둔다. 매핑 작업은 Claude Code 에서 `bake` 패밀리를 켜서 한다.

### T7. 오류·복구 계약

- **REA**:
  - `Result = {ok:true,value} | {ok:false,error}` 이다(`src/domain/result.ts`).
  - 태그가 붙은 `AnalysisError` 를 `code/category/retry/remediation` 으로 투영한다(`src/domain/analysisErrorBase.ts`).
  - 오류 스키마의 필수 필드는 `code, category, message, retryable, remediation.action` 이다. `retry_class` 는 `same_call | change_first | never | unknown_outcome` 중 하나다(`docs/error-contract.schema.json`).
  - 오류 클래스와 코드의 대응표가 있다(`docs/user-visible-errors.csv`).
  - 설계 규칙(tool-design.md "Design recovery around the failure"):
    - 잘못된 요청과 "정상 조회인데 결과 없음"을 구분한다.
    - 거절에는 반드시 해결 방법과 재시도 의미를 단다.
    - 제안한 대체 경로는 거절된 입력을 받아들여야 한다.
    - 설치·라이선스처럼 사람이 정할 일이면 에이전트에게 "사람에게 물어라"라고 알린다(AGENTS.md "Product and Authority").
- **적용: 그대로.** 주요 오류 예:
  - `game_not_running`(retry_class: `change_first`, remediation: 게임 실행 후 다시)
  - `anticheat_detected_memory_disabled`(`never`, remediation: Vision 모드 사용)
  - `build_changed_rebake_required`(`change_first`)
  - `mapping_unverified`
  - `vision_low_confidence`

  "Memory 모드를 쓸지"처럼 사용자 판단이 필요한 경우는 결과에 `ask_user: true` 와 쉬운 말 설명을 넣는다.

### T8. 효과 선언 → MCP annotation

- **REA**:
  - `ToolEffects` 는 `mutatesTarget, mutatesSession, writesFilesystem, launchesProcess, accessesNetwork, changesUiState, mayDiscardData, executesForeignCode, mutatesDevice, idempotent` 의 10개 불린이다. 기본은 전부 false(idempotent 만 true)다.
  - `annotationsFromEffects` 가 이것으로 `readOnlyHint/destructiveHint/idempotentHint/openWorldHint` 를 계산한다(`src/contracts/toolEffects.ts`, 직접 확인).
  - 승인은 MCP 클라이언트 호스트의 몫이라고 명시한다(`SECURITY.md` "Threat model").
- **적용: 바꿔서.** 우리 원칙에 맞게 효과 목록을 다시 짠다. `readsProcessMemory`, `capturesScreen`, `writesBakeStore`, `launchesProcess` 등을 둔다. `writesProcessMemory`, `injectsCode`, `sendsInput` 은 **필드 자체를 두지 않는다**. 그런 효과를 가진 도구가 존재할 수 없다는 것을 계약 수준에서 드러내기 위해서다. Runtime 읽기 도구는 모두 `readOnlyHint: true` 다.

### T9. 스킬·프롬프트·반복 가능한 조사 절차

- **REA**:
  - 배포용 스킬 하나(`.agents/skills/reverse-engineer-anything/SKILL.md`, `metadata.version: "64"`)가 "대상별로 첫 도구를 고르는 라우팅 표"와 "요약 먼저", "대상 텍스트는 데이터", "발견 원장(finding ledger) 유지" 같은 판단 규칙을 담는다. 자세한 내용은 `references/*.md` 로 나눴다.
  - 원칙은 "도구로 고칠 수 있는 발견성·계약 문제를 스킬로 땜질하지 않는다"이다(AGENTS.md "Tool and Test Changes").
  - 프롬프트 6개(`investigate_feature`, `compare_application_versions`, `verify_reconstruction`, `trace_crash`, `audit_residual_unknowns`, `prepare_bounded_process_capture`)는 `PromptContract{name,title,description,objective,arguments,steps[{tools: ToolName[], instruction}]}` 로 정의한다. `tools` 의 도구 이름은 타입 검사를 받는다(`src/contracts/promptContracts.ts`, 직접 확인).
  - 프롬프트를 지원하지 않는 클라이언트를 위해 같은 내용을 `guided_workflows` 도구로도 준다. 패키지된 스킬 문서를 검색하는 `search_guidance`/`read_guidance_section` 도 있다(`docs/getting-started/mcp-prompts.md`).
  - 렌더링된 프롬프트 끝에는 고정된 "Evidence discipline" 문단(관찰·추론·미지 구분)이 붙는다(하위 조사 보고).
- **적용: 바꿔서.**
  - MCP 프롬프트: `recommend_gear`(지금 장비·레벨 → Wiki 에서 후보 → 근거와 함께 추천), `find_hunting_ground`, `explain_item`, `map_schema`(Bake 매핑 작업 절차).
  - 프롬프트 단계의 도구 이름은 C# 에서 `nameof`·상수로 묶어 깨지면 컴파일되지 않게 한다.
  - 스킬 파일 하나(`skills/agentparasite/SKILL.md`)는 "질문 유형 → 첫 도구" 라우팅과 "값의 출처·시각을 답에 밝힌다", "모르면 모른다고 말한다" 규칙만 담는다.
  - REA 의 "발견 원장"은 Bake 매핑 작업에서 "필드 경로 ↔ 근거 ↔ 검증 상태" 표로 쓴다.

### T10. Evidence 모델·Unknown·의무 원장(지식 축적의 형식)

- **REA**:
  - Evidence ID 는 정규 JSON 의 SHA-256 이다. 경로·분석기 선택 정보처럼 표시용인 값은 해시에서 뺀다(`src/domain/evidence.ts` 216–228행, `computeEvidenceId` 489–513행).
  - 가져올 때 ID 를 다시 계산해서 변조를 막는다(274–292행, 하위 조사 보고).
  - Unknown(`unk_<sha256(domain, 질문, scope)>`)은 독립된 객체다. `open|investigating|blocked|contradicted|resolved` 상태와, 앞 리비전 다이제스트를 잇는 리비전 체인을 가진다. 닫으려면 필요한 authority·confidence 가 있고, `recommended_probes` 도 붙는다(`src/domain/residualUnknown.ts`).
  - 의무 원장(obligation ledger)은 Evidence 에서 "재구성 주장"을 만들고, 고유 소유자·픽스처·동급 이상 authority 의 검증기가 있어야 `verified` 로 닫는다(`docs/reference/reconstruction-obligation-ledgers.md`, `docs/rea-guide.md` "Obligation Ledger").
- **적용**:
  - **Evidence 형식: 그대로.** Bake 단계의 모든 산출물(엔진 판별, 덤프 요약, 각 매핑)에 `evidence_id`·`confidence`·`authority`·`limitations` 를 단다.
  - **Unknown: 그대로.** 스키마 매핑에서 "플레이어 골드 경로를 못 찾음", "후보 두 개가 겨룸"을 Unknown 으로 기록하면 다음 Bake 나 사용자 질문 때 이어서 다룰 수 있다.
  - **의무 원장: 바꿔서, 가볍게.** 매핑마다 `candidate → runtime-checked → verified` 세 단계만 둔다. LLM 이 이름만 보고 고른 경로는 `inferred/candidate` 다. 실행 중 값이 범위 검증과 Vision 교차 확인을 통과해야 `verified` 다. REA 의 "정적 근거만으로는 런타임 동작을 증명하지 못한다" 원칙(`docs/rea-guide.md` "For reconstruction and verification")이 그대로 적용된다.

### T11. 세션·영속·캐시 저장

- **REA**:
  - 살아 있는 조사는 메모리에만 있다(`persistence: z.literal("memory")`, `src/domain/investigationLifecycle.ts`).
  - 세션 간 유지는 다음 셋으로 한다.
    - 사용자가 경로를 고르는 스냅샷 JSON 과 `export_evidence_bundle`/`import_evidence_bundle`. 소유자만 읽게 권한을 둔다(`docs/getting-started/cli.md` 1204–1275행 부근).
    - CLI 보존 캐시 `~/.cache/rea/evidence`. 256 MiB·7일 상한이 있다(`src/filesystem/cacheDirectory.ts`, `src/domain/analysisResourceLimits.ts`).
    - 선택형 Ghidra 체크포인트. 대상 SHA-256 + 분석 프로필별 `.gzf` 로 저장한다(`docs/getting-started/installation.md` 1801–1840행 부근).
  - 프로젝트 메모리·노트·위키 같은 "지식 축적" 기능은 **없다**. 스킬이 "발견 원장을 에이전트가 직접 유지하라"고 안내할 뿐이다(SKILL.md "Plan broader investigations").
  - `reset_investigation` 은 `save_path` 를 주면 저장 후 지운다. "Retention is bounded and is not automatic persistence"(SKILL.md 끝).
- **적용: 바꿔서.** AgentParasite 는 REA 와 달리 **자동 영속이 핵심**이다. 게임마다 빌드 해시별 Bake 저장소를 둔다.
  - 위치: `%LOCALAPPDATA%\AgentParasite\games\<game_id>\builds\<exe_sha256>\`
  - 형식: SQLite 하나. 테이블은 types, fields, mappings, evidence, unknowns, wiki_pages 와 FTS5 색인이다. 원본 덤프 파일은 옆 폴더에 둔다.
  - REA 에서 가져오는 것: 보존 상한과 정리 정책, 소유자 전용 권한, 가져오기 때 ID 재계산 검증, "부분 결과를 완전한 것처럼 저장하지 않는다" 규칙.
  - Git 에는 올리지 않는다. REA 도 "Never commit binaries, provider project documents"(AGENTS.md "Development")라고 한다.

### T12. 캐시 키·신선도·대상 식별(패치 감지의 핵심)

- **REA**:
  - 스냅샷 캐시 키는 `query_${sha256(canonicalJson({target, binding, operation, parameters}))}` 다(`src/domain/analysisSnapshot.ts` 627–633행 부근).
  - 바인딩(target·provider·profile)이 다르면 필드별 차이와 함께 거절한다(`snapshotBindingMismatch`).
  - 다음 결과는 캐시하지 않는다(`isSnapshotCacheable`, `src/application/binary/AnalysisSnapshotCache.ts`).
    - "live" 캐시 정책을 선언한 분석기의 결과
    - 변경 연산과 커서에 의존하는 호출
  - 파일 변경 감지(`src/filesystem/FileStatStamp.ts`, 직접 확인. 재확인 흐름은 `src/providers/NativeCommandRunner.ts` 194–221행 부근)
    - stat 도장 `{dev, ino, size, mtimeNs, ctimeNs}` 이 같으면 저장해 둔 해시를 믿는다.
    - 다르면 해시를 다시 계산한다.
    - 해시 후 도장을 다시 찍어, 읽는 도중 바뀐 파일은 캐시하지 않는다.
  - Windows 에서는 ctime 이 흔들리는 문제가 있어 안정화 단계를 둔다(`src/filesystem/ChangeTimeBaseline.ts`).
  - 폴더 식별(`docs/reference/directory-identity.md`)
    - 정렬된 `(종류, 경로 바이트, 내용 sha256)` 레코드의 SHA-256 에 알고리즘 이름·버전을 붙인다. mtime·권한은 무시한다.
    - 순회가 중간에 끊기면 부분 다이제스트를 내지 않고 `unknown` 으로 둔다.
- **적용: 그대로.** 패치 대응 흐름은 다음과 같다.
  1. 게임 실행이나 질의 때 exe·`GameAssembly.dll`·`global-metadata.dat`(Unreal 은 메인 exe 와 `Content/Paks` 목록)의 stat 도장을 비교한다.
  2. 도장이 바뀌면 SHA-256 을 다시 계산한다.
  3. 해시가 바뀌면 `build_changed` 로 판정한다.
  4. 다시 덤프한다.
  5. 이름 기반으로 다시 매핑한다(T15).
  6. 검증한다.
  7. 실패하면 Vision 으로 넘어간다.

  Bake 캐시 키는 `빌드 다이제스트 + 덤프 도구 이름·버전 + 매핑 규칙 버전` 으로 잡는다. 도구 버전이 바뀌어도 다시 덤프해야 하기 때문이다(REA 의 analysis_profile 에 분석기 버전이 들어가는 것과 같은 이유).

  Runtime 에서 읽은 값은 REA 의 "live" 정책처럼 **절대 캐시해서 현재 값인 척하지 않는다**. AGENTS.md 의 "Validate freshness before reporting cached live state as current" 를 따른다. 응답에는 `observed_at` 을 단다.

### T13. 바이너리·엔진 판별

- **REA**:
  - 파일 단위 분류는 확장자가 아니라 바이트로 한다. 앞·뒤 일부, MZ/PE, ASAR 헤더 등을 읽는다(`src/artifacts/ArtifactClassificationProbe.ts`, `src/artifacts/inventory/ArtifactGraphConstruction.ts` 의 `classifyArtifactContent`). 판정하지 못하면 `unknown`/`file` 로 둔다.
  - 게임 폴더 분류는 `inspect_desktop_application` 이 한다(`src/artifacts/DesktopApplicationReader.ts`, `src/domain/desktopApplicationProjection.ts`, 직접 확인).
    - Unity Mono: `*_Data/Managed` 아래 PE 에 `UnityEngine` AssemblyRef 가 있음
    - Unity IL2CPP: 메타데이터 매직(`0xFAB11BAF`)과 버전이 있고, 이름이 `GameAssembly.dll` 등인 네이티브 이미지가 함께 있음. 빌드 대응은 unknown
    - Unreal: `Content/Paks` 경로 관례나 IoStore TOC 시그니처. `.pak` 파일 이름만으로는 부족하며 `confidence: "inferred"`
    - Godot·GameMaker·Electron 도 판별하고, 아무것도 없을 때만 Native 로 둔다
  - 후보마다 `candidate_id`(의미값의 다이제스트), `basis_file_ids`, `rationale`, `confidence` 가 있고, 다음에 할 조사가 `next_probes` 로 나온다. 예: IL2CPP 버전이 지원 범위면 `inspect_il2cpp_metadata`, `Assembly-CSharp.dll` 이면 `inspect_managed_members`.
  - 경로 마커로 BepInEx·MelonLoader(mod-loader), Easy Anti-Cheat·BattlEye(protection)를 표시하되 "runtime presence stays unknown. No bypass is provided"(`docs/desktop-applications.md` 130–132행)라고 쓴다.
- **적용: 그대로(형식), 바꿔서(범위).**
  - Detect 결과는 REA 형식(후보·근거 파일·확신도·다음 단계)을 그대로 쓴다.
  - 판별 범위는 더 깊게 판다. Unity 버전(`globalgamemanagers`/`data.unity3d` 헤더), IL2CPP 메타데이터 버전, Unreal 버전(exe 버전 리소스, pak/utoc 버전)이다. 이 부분은 REA 에 없으므로 CUE4Parse·AssetRipper 쪽 판별 코드를 쓴다.
  - 안티치트 판별 결과는 **Memory 모드를 막는 데만** 쓴다. 경로 마커 외에 실행 중 모듈 목록(로드된 안티치트 모듈 이름)을 읽기 전용으로 확인한다. 하나라도 걸리면 그 게임은 Vision 전용으로 고정한다. "판별되지 않음"은 "없음"이 아니라 unknown 이다. 안전한 쪽(Memory 금지)으로 둘지는 사용자 설정으로 묻는다. REA 의 fail-closed 원칙(`CONTRIBUTING.md` "Fail-closed integration")과 같다.

### T14. IL2CPP 메타데이터

- **REA**:
  - Il2CppDumper·Cpp2IL 을 감싸지 않고 TypeScript 로 직접 파싱한다(`src/il2cpp/Il2cppMetadataFile.ts` 908행, `Il2cppBinaryRegistration.ts` 1101행 등).
  - 지원 메타데이터 버전은 24/27/29/31/39 다. 108(Unity 6000.6+)은 헤더 일부만 읽고 `unsupported-version` 으로 거절한다.
  - `GameAssembly.dll` 을 함께 주면 `Il2CppCodeRegistration` 을 구조로 찾아 메서드 주소·RVA 와 필드·인자·반환 타입 이름을 붙인다.
  - Il2CppDumper 결과와 대조해 검증했다고 적는다(`docs/il2cpp-metadata.md`).
  - **필드 오프셋은 출력하지 않는다.** `fieldOffsetsCount` 는 레지스트레이션 위치를 찾는 검사에만 쓴다(il2cpp-metadata.md 342행 부근 직접 확인).
  - 암호화·난독화 메타데이터, 32비트 이미지는 범위 밖이다(il2cpp-metadata.md "Outside this tool", 직접 확인).
- **적용: 안 씀(코드), 그대로(검증 태도).** 메모리 읽기에 필요한 필드 오프셋이 없고, 지원 범위도 Il2CppDumper/Cpp2IL 보다 좁다. 그래서 파서는 원래 계획대로 C# 라이브러리를 쓴다. 다만 REA 의 태도는 그대로 가져온다.
  - "메타데이터와 바이너리 짝은 호출자가 고른 것이다. 이름·개수·토큰 일치는 구조 근거일 뿐 같은 빌드라는 암호학적 증명이 아니다"(il2cpp-metadata.md 282행)
  - 지원하지 않는 버전은 부분 결과와 함께 명확히 거절한다
  - 덤프 결과에 덤프 도구 이름·버전을 Evidence 로 남긴다

### T15. .NET/Mono 멤버 검사와 빌드 간 비교(패치 재매핑)

- **REA**:
  - ECMA-335 리더를 직접 구현했다(`src/dotnet/ManagedMemberInspector.ts` 등).
  - C# 디컴파일은 하지 않는다. ILSpy(`ilspycmd`)는 사용자가 설치한 경우 검증 레인에서만 쓰고, 결과는 "reconstruction inference" 로 들여온다(`docs/guides/managed/managed-code-analysis.md`, 하위 조사 보고).
  - `UnityEngine` 참조로 `runtimeFamily = "unity-mono"` 를 판정한다(`src/dotnet/ManagedArtifactInspector.ts`).
  - `compare_managed_members` 의 매칭 순서(managed-code-analysis.md 575행 이후, 직접 확인)
    1. 같은 선언 타입·이름끼리 짝짓는다.
    2. 메서드는 정확한 CIL·시그니처 일치 → 시그니처 → 본문 구조 순이다. 필드는 시그니처로 짝짓는다.
    3. 그 뒤에만 이름이 바뀐·옮겨진 멤버를 다시 매핑(remap)한다.
  - 시그니처 비교는 build-local 행 번호를 타입 이름 다이제스트로 바꾼 `resolved_sha256` 로 한다.
  - 중복·미해결은 짝짓지 않고 `unknown` 으로 둔다.
- **적용: 바꿔서.** 패치 뒤 매핑 재생성 단계에 이 규칙을 쓴다.
  - 1차: 같은 `Namespace.Type::field` 이름과 같은 필드 타입이면 그대로 잇고, 새 빌드의 덤프에서 오프셋만 다시 읽는다.
  - 2차: 이름이 바뀐 경우(난독화 빌드), 타입의 필드 구성(필드 타입 순서·개수)이 같은 클래스를 후보로 찾는다.
  - 후보가 하나일 때만 자동으로 잇는다. 둘 이상이면 Unknown 으로 남기고 LLM 매핑 단계나 사용자 확인으로 넘긴다.
  - 어떤 경우에도 Runtime 범위 검증을 통과해야 `verified` 가 된다.
  - 구현은 Il2CppDumper/Cpp2IL 덤프 결과(타입·필드 목록) 위에서 한다. REA 코드는 옮기지 않고 규칙만 가져온다.

### T16. Unity 번들·Godot·Unreal 컨테이너

- **REA**:
  - UnityFS 는 버전 6–8 의 헤더·멤버 디렉터리와 LZMA/LZ4 압축 해제까지만 한다. SerializedFile 객체·MonoBehaviour 데이터는 파싱하지 않는다(`docs/unityfs.md`, `src/artifacts/UnityFsArtifactReader.ts`).
  - Godot PCK 는 목록·추출까지 한다(`docs/godot-pck.md`).
  - Unreal 은 **판별만** 하고 pak/utoc/ucas 파서는 없다(`src/domain/nativeConvention.ts`, `src/artifacts/DesktopFileInspection.ts`, 하위 조사 보고).
- **적용: 안 씀.** 데이터 추출(아이템·맵·몬스터 테이블)은 AssetRipper·CUE4Parse 로 한다. REA 의 "컨테이너 목록과 해시를 먼저 Evidence 로 남기고 내용 해석은 그다음" 이라는 2단계 구분만 참고한다.

### T17. 네이티브 함수 매칭

- **REA**: `match_native_functions` 는 두 빌드의 `list_procedures` 결과를 짝짓는다. 정확한 심볼 이름 → 본문 바이트 SHA-256 순이고 재배치(relocation)는 정규화하지 않는다(`docs/native-function-matching.md`).
- **적용: 안 씀.** 주소가 바뀌면 깨지므로 패치 대응에 약하다. Unreal 의 경우 패치 대응은 함수 매칭이 아니라 리플렉션 이름(UClass/UProperty 이름) 기반 재매핑으로 한다(T15 와 같은 방식).

### T18. 런타임 관찰 — 우리 원칙과의 대조

REA 의 런타임 기능을 우리 원칙(읽기 전용, 인젝션·메모리 쓰기·입력 자동화 없음)으로 분류했다.

| REA 기능 | 방식 | 우리 원칙과 | 근거 |
|---|---|---|---|
| `observe_native_ui` (Windows) | 기존 PID/HWND 의 UI Automation 트리 + `PrintWindow(PW_RENDERFULLCONTENT)` PNG. 캡처 전 `IsHungAppWindow` 확인, 최소화 창은 거절, exe SHA-256 확인 | **맞음** → Vision 캡처 참고 | `native/windows/src/ui.cc` 390·453행(직접 확인), `docs/guides/native/native-investigation.md` |
| `sample_windows_process` | `OpenProcess(PROCESS_QUERY_INFORMATION \| PROCESS_VM_READ)` 로 **모듈 열거만**. 메모리·CPU·핸들 수, `MEM_IMAGE` 매핑 파일의 SHA-256 과 생성 시각으로 PID 재사용을 막음. VM_READ 가 거부되면 줄여서 계속함. "Injects no DLL or code" | **맞음** → Memory 모드의 대상 확인 단계 | `native/windows/src/process_sample.cc` 210–297행(직접 확인) |
| LLM 화면 판정 | 스크린샷에 같은 질문을 3번 던져 다수결 | **맞음(아이디어)** → Vision 값 신뢰도 | `src/domain/desktop/appTaskScreen.ts`(`SCREEN_JUDGE_VOTES = 3`, 직접 확인), `src/desktop/ScreenJudgeProcess.ts` |
| pcap·캡처 파일 분석 | 저장된 파일만 오프라인 분석 | 맞음(쓸 일 없음) | `src/pcap/`, `src/captures/` |
| `capture_native_ui_scenario` | UI Automation 으로 Invoke·SetValue 등 조작 | **안 맞음**(입력 자동화) | `docs/guides/native/native-investigation.md` 1459행 부근 |
| Frida | `attach`/`spawn` 후 스크립트 주입 | **안 맞음**(인젝션) | `src/frida/FridaInstrumentationManager.ts` |
| GDB/Rizin/LLDB | 디버거 부착·브레이크포인트, 메모리·레지스터 변경 가능 | **안 맞음** | `.agents/skills/reverse-engineer-anything/references/runtime-observation.md` |
| `capture_process_scenario`, 데스크톱 캡처 | 대상을 직접 실행 | **안 맞음**(실행 주체가 됨) | `src/process/capture`, `docs/desktop-application-capture.md` |

REA 에는 **프로세스 메모리 내용을 읽는 코드가 없다**. 하위 조사에서 `ReadProcessMemory`, `process_vm_readv`, `/proc/<pid>/mem` 를 찾았지만 없었고, `PROCESS_VM_READ` 는 모듈 열거에만 쓴다. OCR 도 없다. 따라서 Memory 모드 리더와 OCR 은 직접 만든다.

**적용**:

- **Memory 모드(바꿔서)**: 읽기 전에 `sample_windows_process` 와 같은 확인을 한다.
  1. 최소 권한(`PROCESS_QUERY_LIMITED_INFORMATION | PROCESS_VM_READ`)으로 연다.
  2. 메인 모듈의 이미지 파일 SHA-256 이 Bake 한 빌드와 같은지 확인한다.
  3. 프로세스 생성 시각을 기록해 PID 재사용을 막는다.

  이 확인을 통과해야만 ReadProcessMemory 로 매핑된 경로를 읽는다. 쓰기 권한(`PROCESS_VM_WRITE`·`PROCESS_VM_OPERATION`)은 요청 코드 자체를 두지 않는다.
- **Vision 모드(바꿔서)**:
  - 캡처는 REA 처럼 창 대상·응답 없음 확인·최소화 거절을 따른다.
  - 게임은 DirectX 전체 화면이 많아 `PrintWindow` 로 잡히지 않을 수 있다. 그래서 Windows Graphics Capture API 를 1순위로 시험한다. 이것은 REA 근거가 아니라 확인이 필요한 가정이다.
  - OCR 결과는 Bake DB 의 아이템·맵 이름 사전과 맞춰 정규화한다. 비전 모델 판정은 REA 의 다수결처럼 N회 투표로 신뢰도를 매긴다.

### T19. 프로세스 소유·식별

- **REA**:
  - PID 하나로는 소유를 증명하지 못한다고 본다.
  - 띄운 프로세스에는 `REA_PROCESS_RUN_ID` 토큰을 넣고, Linux 는 시작 시각, Windows 는 Job Object(`KILL_ON_JOB_CLOSE`)로 식별·정리한다(`src/process/ProcessRunTokenObservations.ts`, `native/windows/src/process.cc`).
  - 정리를 확인하지 못하면 소유를 유지하고 다시 시도한다.
- **적용: 바꿔서.** 우리는 게임을 띄우지 않으므로 토큰 방식은 안 쓴다. 대신 "관찰 대상 게임 = (PID, 생성 시각, 이미지 SHA-256)" 세 값으로 식별한다. 셋 중 하나라도 다르면 Runtime 세션을 새로 시작한다. 덤프 도구(Cpp2IL 등)를 외부 프로세스로 돌린다면 Job Object 로 묶어 정리한다.

### T20. 게임 사례와 검증 방법

- **REA**(`website/evidence/`):
  - `dx-ball-sound-pan.md`: DX-Ball 1.07 의 63바이트 함수(`0x406400`)를 `analyze_function` 과 `read_bytes` 로 읽고 C 로 다시 썼다. 원본 x86 과 3,205개 입력으로 차분 비교했다.
  - `th04-bullet-ring.md`: PC-98 게임의 탄막 고리 계산을 옛 컴파일러 바이트 일치로 검증했다.
  - `calculator-and-dino.md`: 브라우저 JS 를 읽은 뒤 Playwright 로 실제 업데이트 횟수별 값을 확인했다.
  - 공통 흐름은 "정적 근거 → 가설 → 원본과 차분 검증"이다(`website/evidence/touhou-reconstruction-method.md`).
- **적용: 바꿔서.** 우리의 "검증" 단계가 이것에 해당한다. LLM 이 고른 매핑 경로를 바로 믿지 않는다. 실행 중 여러 시점의 값을 읽어 다음을 확인한 뒤에만 `verified` 로 올린다.
  - 범위 검증: 레벨 1–최대 레벨, 골드 ≥ 0
  - 단조성: 경험치는 줄지 않음
  - Vision 판독값과의 교차 일치

  REA 의 "N개 사례로 원본과 대조" 를 "M개 시점 샘플로 화면과 대조" 로 옮긴 것이다.

### T21. 설치·배포·플러그인

- **REA**:
  - 기본 설치 경로는 `npx rea-agents setup` 이다. 설치 계획을 보여 주고 승인을 받은 뒤 쓰며, 기존 설정을 백업하고, 추가적·멱등적으로 바꾼다(AGENTS.md "Product and Authority").
  - 관련 없는 소프트웨어(Node·Java·Ghidra 등)는 설치하지 않는다.
  - 플러그인 매니페스트는 클라이언트별로 따로 있다(`.claude-plugin/plugin.json` 의 `mcpServers.rea` 는 `${CLAUDE_PLUGIN_ROOT}/scripts/plugin-mcp-launcher.mjs` 로 실행, `.codex-plugin/`, `.cursor-plugin/`).
  - MCP 레지스트리용 `server.json`(stdio, npm 패키지)이 있다.
  - 진단 명령도 있다. `rea mcp doctor` 는 실제 stdio 서버를 띄워 이름·버전·도구 목록·카탈로그 다이제스트를 확인한다(`src/mcpDoctor.ts`, 하위 조사 보고).
  - 설치·진단 문구는 비개발자가 이해하게 쓰고 "다음에 실행할 명령 하나"를 알려 준다(AGENTS.md "Product and Authority").
- **적용: 바꿔서.**
  - 배포는 `dotnet tool` 또는 self-contained 단일 exe 로 한다.
  - `agentparasite setup` 은 Claude Desktop(`claude_desktop_config.json`)·Claude Code 등록을 **계획 표시 → 승인 → 백업 → 추가** 순서로 한다. 다시 실행해도 같은 결과가 나와야 한다(멱등).
  - `agentparasite doctor` 는 MCP 서버 기동, 도구 목록, 덤프 도구 존재 여부, Bake 저장소 접근을 확인한다.
  - Claude Code 플러그인 매니페스트(`.claude-plugin/plugin.json`)와 스킬을 함께 배포하는 구성은 그대로 따른다.
  - 대상 사용자가 게이머(비개발자)이므로 "쉬운 말 + 다음 명령 하나" 규칙이 REA 보다 더 중요하다.

### T22. 테스트

- **REA**:
  - Vitest 단위·통합 테스트(`vitest.config.ts`), Stryker 변이 테스트(`stryker.config.mjs`, `.github/workflows/mutation.yml`)를 쓴다.
  - 실제 도구를 쓰는 레인(`real-ghidra-windows.yml`, `real-hopper.yml` 등 `real-*.yml` 20여 개)이 따로 있다.
  - 레인 정의는 `docs/testing-lanes.md` 에 있다.
  - 우선순위는 "실제 공개 CLI/MCP 워크플로우 → 실제 경계 통합 → 생산자 golden"이고, "시뮬레이션한 분석기로는 실제 분석기 동작을 증명하지 못한다"고 쓴다(AGENTS.md "Tool and Test Changes").
- **적용: 바꿔서.**
  - (1) 계약 golden: 도구 목록과 JSON Schema 스냅샷을 고정한다.
  - (2) 픽스처 레인: 직접 만든 작은 Unity Mono·IL2CPP·UE5 샘플 게임으로 Detect→Bake→Runtime 끝까지 돈다. 이 샘플은 저장소에 넣어도 되는 자체 제작물이다.
  - (3) 실게임 레인: 로컬 전용이라 CI 에 넣지 않는다. 결과 요약만 남긴다.
  - 상용 게임 바이너리·덤프는 어떤 레인에서도 저장소에 넣지 않는다.

### T23. 보안·공식 출처·면책

- **REA**:
  - `SECURITY.md` 의 위협 모델은 셋으로 나뉜다.
    - 신뢰하는 주체: OS 계정, 호출자·에이전트 호스트, 설정된 분석기
    - 신뢰하지 않는 데이터: 대상 바이너리, 캡처, 반환된 대상 내용
    - 연산별 효과
  - HTTP MCP 는 TLS·인증이 없으니 로컬에서만 쓰라고 한다.
  - README 는 "Get REA only from this repository, rea.tools or the rea-agents npm package" 라고 공식 출처를 못 박는다.
  - `DISCLAIMER.md` 는 DRM·라이선스·안티치트 우회, 게임 치트 개발, 온라인 서비스 변조를 지원하지 않는다고 명시한다.
  - `CONTRIBUTING.md` "Contribution scope" 는 보호 기법 판별은 범위 안, 무력화는 범위 밖이라고 쓴다. 실행·인젝션·변경 기능은 관리자의 범위 결정이 먼저라고 한다.
- **적용: 그대로.**
  - AgentParasite 저장소에도 `SECURITY.md`(위협 모델: 게임 데이터·덤프 문자열은 신뢰하지 않는 데이터, MCP 는 stdio 기본), README 의 공식 배포 경로 문구, `DISCLAIMER.md` 를 둔다.
  - DISCLAIMER 에 넣을 것: 읽기 전용, 안티치트 게임은 Vision 만, 우회 기능 없음·받지 않음, 온라인 게임 약관은 사용자가 확인.
  - 기여 범위 규칙에 "메모리 쓰기·인젝션·입력 자동화·안티치트 우회 PR 은 받지 않는다"를 명시한다.

### T24. 성능 우선순위

- **REA**: 최적화 순서는 ① 에이전트 토큰·컨텍스트 ② 분석 시간 ③ CPU·메모리다(AGENTS.md "Performance"). 캐시 키는 결과에 영향을 주는 입력을 모두 덮어야 하고, 무효화와 수명을 정해야 한다. 성능은 대표 작업의 토큰·시간·CPU·최대 메모리로 잰다.
- **적용: 그대로.** 우리 우선순위는 ① 게임 중 질의 응답 토큰 ② Runtime 지연(캡처·OCR 은 무겁다) ③ Bake 시간 순으로 둔다.

### T25. 코드 주석 금지 등 기여 규칙

- **REA**: 설명 주석을 금지하고 이름·타입·테스트로 설명하게 한다. lint 로 검사한다(AGENTS.md "Source comments").
- **적용: 안 씀.** 팀 관례의 문제라 벤치마킹 대상이 아니다. C# 은 XML 문서 주석으로 MCP 도구 설명을 생성할 가능성이 있으므로 금지하지 않는다.

---

## AgentParasite 설계 반영안

### Detect

- 입력은 게임 설치 폴더 경로 또는 실행 중 프로세스(PID·창)다.
- 출력은 REA `inspect_desktop_application` 형식을 따른 `GameDetection` Evidence 다.
  - `candidates[]`: family = unity-mono / unity-il2cpp / unreal4 / unreal5 / unknown. 항목마다 `basis_files`, `rationale`, `confidence`
  - `engine_version`(확인 못 하면 null + 이유)
  - `protections[]`: 경로 마커와 실행 중 모듈 이름. `runtime_presence: observed | unknown`
  - `runtime_modes_allowed`: `["vision"]` 또는 `["memory","vision"]`
  - `next_steps[]`
- 판정은 바이트 근거로 한다(T13). 파일 이름만으로 정하지 않는다.
- 빌드 식별(T12): 주요 파일의 SHA-256 과 폴더 트리 다이제스트를 낸다. 순회가 잘리면 unknown 이다.

### Bake

1. **덤프**: 엔진별 어댑터(`Providers.Il2Cpp`, `Providers.Mono`, `Providers.Unreal`)가 타입·필드 목록과 데이터 테이블을 꺼낸다. 결과는 원본 형식으로 보존하고, 정규화한 `types/fields` 를 SQLite 에 넣는다. 각 단계는 도구 이름·버전·입력 해시가 붙은 Evidence 로 남긴다.
2. **스키마 매핑**(LLM): 두 가지 방식이 있다.
   - (a) 외부 LLM API 를 앱 안에서 부르는 방식
   - (b) **연결된 Claude(Code/Desktop)가 MCP 도구 `search_dump_types` / `inspect_dump_type` / `propose_mapping` 으로 직접 매핑하는 방식**

   REA 는 "에이전트가 1차 사용자"라서 분석 판단을 서버가 아니라 에이전트가 한다. 이 철학에 맞고 API 키가 필요 없는 (b) 를 1차로 추천한다. (a) 는 자동 재-Bake(패치 후 무인 재매핑)용 선택지로 둔다. 매핑 결과는 `mapping_id`, `semantic_key`(예: `player.level`), `path`(타입·필드 체인), `value_type`, `expected_range`, `confidence`, `state: candidate|runtime-checked|verified`, `evidence_ids` 를 가진다. 못 찾은 키는 Unknown 으로 기록한다(T10).
3. **Wiki 생성**: 데이터 테이블(아이템·맵·몬스터·드롭)을 페이지로 만든다. 페이지마다 출처 Evidence ID 와 빌드 해시를 붙인다. 검색은 SQLite FTS5 로 한다.

### Wiki

- 저장: Bake 저장소 안의 `wiki_pages`(id, title, kind, body_md, source_evidence_ids, build_sha256)와 FTS 색인.
- `search_wiki` 는 발췌·page_id 만 돌려주고(T5), `read_wiki_page` 는 offset/limit 페이지를 지원한다.
- 페이지 본문은 게임 데이터에서 온 텍스트이므로 결과에 `untrusted_content` 를 표시한다(T4).
- 빌드가 바뀌면 새 빌드 폴더에 다시 만든다. 이전 빌드 Wiki 는 비교용으로 남겨 두되 상한(개수·용량)을 둔다(T11).

### Runtime — Memory

- 허용 조건: Detect 의 `runtime_modes_allowed` 에 memory 가 있고, 사용자가 켰을 때만 동작한다.
- 대상 확인(T18·T19): PID·생성 시각·메인 이미지 SHA-256 이 Bake 빌드와 같아야 한다.
- 읽기 흐름: 매핑된 경로(모듈 기준 정적 포인터 → 필드 오프셋 체인)를 ReadProcessMemory 로 읽는다.
  - 값마다 범위 검증을 한다.
  - 실패가 일정 횟수를 넘으면 그 매핑을 `suspect` 로 내리고 Vision 으로 넘어간다.
- 금지: 쓰기 권한 요청, 스레드 생성, 디버그 권한, 입력 전송은 코드에 두지 않는다(T8).

### Runtime — Vision

- 캡처: 창 대상 캡처(1순위 Windows Graphics Capture, 2순위 PrintWindow — 게임에서 되는지 확인 필요), 응답 없음·최소화 확인(T18).
- 해석: 화면 영역별(HUD 레벨, 골드, 미니맵 지명, 장비창)로 OCR 이나 비전 모델을 돌린다. 결과를 Bake DB 사전(아이템명·맵명)에 맞춰 정규화하고, 사전에 없는 값은 unknown 으로 둔다.
- 신뢰도: OCR 점수와 N회 투표(REA 화면 판정의 다수결 아이디어)를 함께 본다.
- 출력: Memory 와 같은 봉투를 쓴다. 단 `source: "vision"`, confidence 는 `inferred` 다.

### MCP

- 전송은 stdio 를 기본으로 한다(REA 와 같음). HTTP 는 두지 않거나, 두더라도 loopback 전용이다.
- 계약 하나로 CLI 와 MCP 를 함께 만든다(T2). 효과에서 annotation 을 계산한다(T8). 오류 계약은 T7 을 따른다.
- 도구 패밀리는 `play` / `bake` / `admin` 셋이다(T6).

#### 제안 MCP 도구 목록 초안

| 패밀리 | 도구 | 형태 | 효과 요지 | 설명 |
|---|---|---|---|---|
| play | `game_status` | inspect | 읽기 | 지금 감지된 게임·빌드·Bake 상태·Runtime 모드·쓸 수 있는 도구와 이유(REA `binary_session` 대응) |
| play | `get_player_state` | observe | 프로세스 읽기 또는 화면 캡처 | 레벨·직업·HP·골드·현재 맵 요약. 값마다 source·confidence·observed_at |
| play | `get_equipment` | observe | 같음 | 장착 장비 슬롯별. 기본 요약, `detail` 로 스탯 |
| play | `get_inventory` | observe | 같음 | 페이지(offset/limit) 필수 |
| play | `search_wiki` | search | 읽기 | 아이템·맵·몬스터 검색. 발췌와 page_id |
| play | `read_wiki_page` | inspect | 읽기 | 페이지 본문. 페이지 나눔 |
| play | `compare_items` | compare | 읽기 | 두 아이템(현재 장착 대 후보)의 스탯 차이 |
| play | `inspect_view` | inspect | 읽기 | 큰 결과의 보존 Evidence 페이지 보기(REA `inspect_analysis_view` 대응) |
| bake | `detect_game` | inspect | 파일 읽기 | 엔진·버전·보호 기법·허용 Runtime 모드 |
| bake | `start_bake` / `bake_status` | workflow | 외부 도구 실행, Bake 저장소 쓰기 | 덤프·추출 시작과 진행 상황(오래 걸리는 작업이라 둘로 나눔) |
| bake | `search_dump_types` | search | 읽기 | 덤프된 클래스·필드 이름 검색. limit/offset 필수 |
| bake | `inspect_dump_type` | inspect | 읽기 | 한 타입의 필드·타입·오프셋 |
| bake | `propose_mapping` | workflow | Bake 저장소 쓰기 | 의미 키 ↔ 경로 후보 기록(state=candidate) |
| bake | `verify_mapping` | observe | 프로세스 읽기 또는 화면 캡처 | 실행 중 샘플로 범위·단조성·Vision 교차 확인 → state 갱신 |
| bake | `list_unknowns` / `update_unknown` | list | 읽기 / 쓰기 | 못 찾은 매핑·충돌 후보 추적(REA `list_unknowns` 대응) |
| bake | `compare_builds` | compare | 읽기 | 이전 빌드와 새 빌드 덤프 비교. 자동 재매핑 결과와 ambiguous 목록(T15) |
| admin | `set_runtime_mode` | — | 세션 변경 | memory/vision 전환. Detect 가 막은 모드는 거절 |
| admin | `export_bake` / `import_bake` | — | 파일 쓰기 | 사용자 로컬 백업용. 해시 재계산 검증(T10). 공유 기능은 두지 않음 |

프롬프트 초안: `recommend_gear`, `find_hunting_ground`, `explain_item`, `map_schema`(T9).

### 패치 대응

T12·T15 를 합친 흐름이다.

```
게임 시작/질의 → stat 도장 비교 ─같음→ 기존 Bake 사용
                     └다름→ SHA-256 재계산 ─같음→ 도장만 갱신
                                            └다름→ build_changed
   → (사용자 승인 또는 자동 설정) 다시 덤프 → compare_builds(1차 이름+타입, 2차 구조, 유일할 때만 자동)
   → verify_mapping(런타임 샘플) ─통과→ verified, Memory 사용
                                 └실패/ambiguous→ Unknown 기록, 그 키는 Vision 으로
```

Vision 은 화면 레이아웃이 바뀌어도 사전 매칭으로 버티도록 영역 정의를 Bake 결과와 분리해 저장한다.

### 폴더 구조 수정안

이 분석 시점에 AgentParasite 저장소에는 아무것도 없었다. 그래서 "수정안" 대신 처음 구조를 제안한다.

```
AgentParasite/
  src/
    AgentParasite.Domain/            Evidence, Unknown, Mapping, GameIdentity, Result·오류 (외부 참조 없음)
    AgentParasite.Contracts/         ToolContract 목록, 입력·출력 record, 효과 정의, 프롬프트 계약
    AgentParasite.Application/       Detect·Bake·Wiki·Runtime 워크플로우 (CLI·MCP 공용)
    AgentParasite.Providers.Il2Cpp/  Il2CppDumper/Cpp2IL 어댑터
    AgentParasite.Providers.Mono/    ILSpy(ICSharpCode.Decompiler)·메타데이터 어댑터
    AgentParasite.Providers.Unity/   AssetRipper 어댑터(데이터 테이블)
    AgentParasite.Providers.Unreal/  CUE4Parse 어댑터
    AgentParasite.Runtime.Memory/    대상 확인 + ReadProcessMemory 리더 (읽기 전용)
    AgentParasite.Runtime.Vision/    캡처 + OCR/비전 + 사전 정규화
    AgentParasite.Store/             SQLite Bake 저장소, FTS, 보존 상한
    AgentParasite.Mcp/               MCP 어댑터 (stdio)
    AgentParasite.Cli/               CLI 어댑터 (setup, doctor, bake, get-player-state --json)
  tests/
    Contracts.Golden/                도구 목록·스키마 스냅샷
    Fixtures/                        자체 제작 샘플 게임(Unity Mono/IL2CPP/UE5) — 상용 바이너리 금지
  skills/agentparasite/SKILL.md      라우팅·답변 규칙
  .claude-plugin/plugin.json         Claude Code 플러그인 매니페스트
  docs/design/                       설계 문서 (이 문서)
  SECURITY.md  DISCLAIMER.md  THIRD_PARTY_NOTICES.md  LICENSE
로컬 전용(저장소 밖): %LOCALAPPDATA%\AgentParasite\games\<game_id>\builds\<build_sha256>\{bake.db, dump\, raw\}
```

`.gitignore` 에 덤프·DB 확장자(`*.db`, `dump/`, `raw/`)를 넣어 실수로 올리지 않게 한다.

---

## 언어·스택 판단

**결론: C#(.NET 8) 유지.** REA 가 TypeScript 라는 사실은 언어를 바꿀 근거가 되지 않는다. 근거는 다음과 같다.

1. **REA 에서 코드째 가져올 부분이 거의 없다.** 가져올 것은 대부분 설계 규칙과 데이터 형식이다(T1–T12). REA 의 IL2CPP·ECMA-335 파서는 필드 오프셋이 없고 지원 범위가 좁다(T14·T15). Unreal 은 판별만 한다(T16). 메모리 읽기·OCR 은 아예 없다(T18). 그러니 TypeScript 를 골라도 REA 코드 재사용 이득이 작다.
2. **REA 도 Windows 저수준 작업에는 결국 C++ 네이티브 애드온을 따로 만들었다.** Job Object·프로세스 샘플·PrintWindow 가 `native/windows/src/*.cc` 에 있다. 그 결과 MinGW 런타임 GPL·예외 조항 고지가 필요해졌다(`THIRD_PARTY_NOTICES.md` "Windows native addon"). C# 은 P/Invoke 로 ReadProcessMemory·캡처 API 를 바로 쓰므로 이 복잡도가 없다.
3. **REA 는 분석기를 같은 프로세스에 두지 않고 외부 프로세스·브리지로 붙였다.** Ghidra 는 Java 브리지(`bridge/ghidra/*.java`), Hopper 는 Python 브리지, IDA 는 MCP 클라이언트(`src/providers/StructuredContentMcpClient.ts`)로 붙는다. 우리 덤프 도구들(Il2CppDumper·Cpp2IL·AssetRipper·CUE4Parse·ILSpy)은 모두 .NET 이므로 C# 에서는 같은 프로세스 라이브러리로 부를 수 있다. TypeScript 를 고르면 REA 처럼 외부 프로세스 브리지를 만들어야 한다.
4. **REA 가 TypeScript 에서 얻은 이점은 C# 에서도 가능하다.** zod 스키마 → CLI 플래그·JSON Schema 투영(T2)은 C# record + System.Text.Json 스키마 생성으로 대응한다. 다만 .NET 8 의 JSON Schema 생성 기능과 C# MCP SDK 의 구조화 결과(structuredContent·outputSchema) 지원 범위는 **이 분석에서 확인하지 않았다**(REA 밖의 정보). 구현 착수 전에 확인할 항목으로 둔다.

**C# 을 고를 때 감수할 것**:

- REA 의 배포 편의(`npx` 한 줄, 플러그인 매니페스트가 npm 패키지를 가리킴, `.claude-plugin/marketplace.json` 의 `source: npm`)를 그대로 쓸 수 없다. self-contained exe 나 `dotnet tool` 로 배포 경로를 따로 설계해야 한다.
- Claude Code 플러그인 매니페스트의 `mcpServers.command` 를 exe 경로로 둘 수 있는지는 확인이 필요하다.

---

## 라이선스·출처

- **REA 라이선스**: MIT, `Copyright (c) 2026 morluto`(`LICENSE`, 직접 확인). REA 안의 제3자 자료(pefile 서수 표, microsoft/uf2 목록, dotnet/wpf BAML 타입, ghidra-nativeaot 파서, MinGW 런타임 등)는 각자의 라이선스를 따른다(`THIRD_PARTY_NOTICES.md`).
- **코드를 옮기는 경우**(TypeScript 를 C# 으로 번역하는 것도 파생물로 본다):
  - 옮긴 파일 또는 `THIRD_PARTY_NOTICES.md` 에 REA 의 저작권 표기와 MIT 허가 문구 전문을 넣는다.
  - 출처 커밋(`be2c886`)과 원본 경로를 적는다.
  - 옮긴 코드가 REA 가 다시 쓴 제3자 코드(예: `src/` 안의 pefile 유래 표)라면 그 원저작자 고지도 함께 지킨다.
- **이 보고서 기준으로 코드는 옮기지 않고 아이디어만 쓰는 부분**:
  - Evidence 필드 구성
  - 전달 예산·페이지 규칙
  - 오류 계약 필드
  - 효과→annotation 규칙
  - 엔진 판별 결과 형식
  - 캐시 키 구성
  - 멤버 매칭 순서
  - 런타임 관찰 확인 절차

  아이디어와 데이터 형식 설계는 저작권 고지 의무 대상이 아니다. 그래도 설계 문서에 "REA(morluto/rea, MIT)를 참고함"을 남기는 것을 권한다. 이 문서가 그 기록이다.
- **REA 문서·웹사이트 글**: `docs/`·`website/` 의 글과 이미지도 저장소의 MIT 범위로 보이지만, `website/` 의 공룡 게임 예제처럼 별도 라이선스(BSD-3-Clause)인 것이 있다(`THIRD_PARTY_NOTICES.md` "Dinosaur website example"). 문장·그림을 옮기지 않는다.
- **REA 면책의 적용 범위**: `DISCLAIMER.md` 의 금지(게임 치트·안티치트 우회)는 REA 사용에 대한 것이다. AgentParasite 는 REA 를 실행하지 않으므로 직접 적용되지 않는다. 다만 우리 원칙(읽기 전용·우회 없음)은 그 금지와 어긋나지 않게 이미 설계되어 있다.
- **우리 의존 라이브러리 라이선스**(REA 밖, 이 분석에서 확인하지 않음): Il2CppDumper·Cpp2IL·AssetRipper·CUE4Parse·ILSpy 의 라이선스를 착수 전에 확인한다. 특히 copyleft(GPL 계열) 여부에 따라 같은 프로세스에서 링크할지 외부 프로세스로 돌릴지가 달라진다. AssetRipper 는 GPL 계열로 알고 있으나 확인하지 않았다.

---

## 확인 못 한 것

1. **빌드 산출물과 실제 동작**: `npm install`·빌드·실행을 하지 않았다. 그래서 `dist/` 의 실제 도구 목록, 지연 카탈로그(`RECORDED_MCP_CATALOG_SHA256` 이 소스에서 `undefined`)의 빌드 후 동작, 실제 응답 크기는 보지 못했다. 도구 234개는 2026-11-05 측정 문서의 수치이고, 이 커밋의 정확한 도구 수는 세지 않았다.
2. **커밋 diff**: `--depth 1` 이라 `be2c886` 의 변경분(페이지 최적화)을 diff 로 보지 못했다. 현재 코드만 읽었다.
3. **하위 조사에서만 본 내용**(원본 일부만 다시 확인): `docs/reference/mcp-contracts.md`(197 KB)의 행 번호 인용, `docs/getting-started/client-configuration.md` 의 Claude Code 카탈로그 토큰 수, `src/mcpDoctor.ts`·`src/doctorRuntime.ts` 세부, `src/process/` 의 Windows·macOS 식별 필드 세부, `UnityFsArtifactReader.ts` 시그니처 검사 코드, `classifyArtifactHeader` 판정 순서 전체, `import_managed_reconstruction` 내부.
4. **Windows 실제 동작**: `observe_native_ui`·`sample_windows_process` 가 DirectX 전체 화면 게임에서 어떻게 동작하는지는 코드만 읽었고 확인하지 않았다. PrintWindow 가 게임 화면을 잡는지는 별도 시험이 필요하다.
5. **웹사이트 사례 원문**: rea.tools 의 사례 페이지와 외부 재구성 저장소(`N0zoM1z0/dx-ball`, `N0zoM1z0/th04`)는 열지 않았다. 저장소 안 `website/evidence/*.md` 만 근거로 했다.
6. **REA 밖의 사실**: C# MCP SDK 의 structuredContent·outputSchema 지원, .NET 8 JSON Schema 생성, Windows Graphics Capture 의 게임 호환성, 우리 의존 라이브러리 라이선스. 모두 이 문서에서는 "확인 필요"로만 다뤘다.
7. **README 번역본**: `docs/readme/README_ko.md` 가 있지만 읽지 않았다(영문 README 기준).
