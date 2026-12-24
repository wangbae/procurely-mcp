# 왕배 procurely — 나라장터 입찰 MCP

**나라장터·누리장터 입찰 자료를 쓰시던 AI에게 물어보세요.**

procurely 는 왕배가 운영하는 원격 MCP 서버입니다. 나라장터·누리장터의 공고, 사전규격, 발주계획, 개찰·낙찰, 계약 자료를 전국에서 모아 최근 2년치를 저장해 두고, AI 앱이 이 자료를 바로 조회하게 합니다. 공공데이터포털 인증키는 필요 없습니다.

```
https://mcp.wangbae.com/procurely
```

이 저장소에는 서버 코드가 없습니다. AI 앱에 procurely 를 연결하는 설정 파일과 안내만 있습니다.

## 할 수 있는 일

- **조회** — 지역·기관·업종·금액·마감일 같은 조건을 말로 적으면 AI가 공고, 사전규격, 발주계획, 개찰·낙찰, 계약을 찾습니다. 업체별 투찰 이력과 발주기관의 계약 실적도 조회합니다. 발주한 기관의 소재지로도 좁힐 수 있습니다.
- **정리** — 공고문 등 첨부물을 읽어 참가 요건과 평가 방식을 정리하고, 찾은 자료를 표로 묶어 줍니다.
- **분석** — 발주기관의 발주·낙찰 흐름, 경쟁사의 투찰 이력, 지난 개찰의 사정률 분포처럼 여러 건을 모아 세고 비교합니다. 공고·낙찰·계약은 조건에 맞는 전체 건수와 금액을 월·기관·지역 같은 기준으로 나눠 셉니다. 수치는 표본 수와 함께 답하며, 참고 정보입니다. 입찰 참가나 투찰 금액을 권하지 않습니다.
- **대조** — 나라장터에 등록된 우리 회사 보유업종·소재지·부정당제재를 공고의 업종제한·참가가능지역과 맞대 봅니다. 실적·PQ·공동수급처럼 공고문에서 확인해야 하는 조건은 따로 표시합니다.
- **내 업무 공간** — 왕배에 저장한 알림 조건, 관심 업종, 챙긴 공고, 경쟁사를 조회합니다.

알림 조건·챙긴 공고 같은 설정을 바꾸는 도구는 없습니다. 설정은 [왕배 회원 화면](https://wangbae.com)에서 고칩니다.

## 도구가 보내고 저장하는 것

- **바깥 기관에 보내는 것** — `find`·`check_eligibility`·`get` 은 업체 등록 정보를 실시간으로 확인할 때 사업자번호나 업체명·기관명을 공공데이터포털에 보냅니다. `rules` 는 찾을 법령·기준의 제목을 법제처 국가법령정보센터나 경기도청에 보냅니다. `read_attachment` 는 공고에 붙은 첨부를 원래 주소에서 내려받습니다.
- **왕배 서버에 저장하는 것** — 조회한 업체의 공개 등록 정보(다시 조회할 때 씀), 회원사별 이용 횟수, 느린 호출의 도구 이름·시간·조건 요약(검색어는 글자 수만)을 저장합니다.
- **하지 않는 것** — 나라장터에 입찰서를 내거나 자료를 고치지 않습니다. 메일이나 메시지를 보내지 않습니다.

## 이용 조건

왕배 회원으로 가입하고 사업자번호를 연결한 회원사가 씁니다. 요금과 무료 체험은 [요금 안내](https://wangbae.com/pricing/)를 보세요.

## 연결하기

### claude.ai (웹·데스크톱·휴대폰)

Claude 커넥터 목록의 [procurely](https://claude.ai/directory/connectors/wangbae-procurely) 에서 「연결」을 누르면 왕배 로그인 화면이 열립니다. 로그인한 뒤 「허용」을 누릅니다.

목록에서 찾을 수 없으면 사용자 지정 커넥터로 더합니다.

1. 설정 → 커넥터 → 「사용자 지정 커넥터 추가」
2. 이름은 `procurely`, 주소는 `https://mcp.wangbae.com/procurely`
3. 「연결」을 누르면 왕배 로그인 화면이 열립니다. 로그인한 뒤 「허용」을 누릅니다.

커넥터(MCP)를 쓸 수 있는지와 개수는 각 AI 회사의 요금제에 따라 다르며, 바뀔 수 있습니다.

### ChatGPT

설정 → 앱과 커넥터 → 고급 설정에서 개발자 모드를 켜고 커넥터를 만듭니다(유료 요금제). 이름은 `procurely`, 주소를 넣고 인증은 OAuth 를 고르면 왕배 로그인 화면이 열립니다.

### Claude Code

플러그인으로 설치합니다.

```
/plugin marketplace add wangbae/procurely-mcp
/plugin install procurely@wangbae
```

처음 도구를 부를 때 `/mcp` 에서 왕배 로그인으로 연결합니다. 명령 한 줄로 더해도 됩니다.

```
claude mcp add --transport http procurely https://mcp.wangbae.com/procurely
```

Claude 계정으로 로그인한 Claude Code 에는 claude.ai 에서 연결한 procurely 가 함께 보이므로 따로 더하지 않아도 됩니다.

회원 화면에서 발급한 접속 키를 쓰려면 `--header "Authorization: Bearer <발급받은 키>"` 를 붙입니다.

### Gemini CLI

```
gemini extensions install https://github.com/wangbae/procurely-mcp
```

### Codex CLI

```
codex mcp add procurely --url https://mcp.wangbae.com/procurely
codex mcp login procurely
```

두 번째 명령이 여는 창에서 왕배에 로그인하고 「허용」을 누릅니다. 설정은 `~/.codex/config.toml` 의 `[mcp_servers.procurely]` 에 남습니다.

### Cursor · VS Code · 그 밖의 앱

원격(Streamable HTTP) MCP 를 지원하는 앱이면 같은 주소로 연결합니다. Cursor 는 `~/.cursor/mcp.json` 에:

```json
{
  "mcpServers": {
    "procurely": { "url": "https://mcp.wangbae.com/procurely" }
  }
}
```

VS Code 는 `.vscode/mcp.json` 에:

```json
{
  "servers": {
    "procurely": { "type": "http", "url": "https://mcp.wangbae.com/procurely" }
  }
}
```

로그인 연결을 지원하지 않는 앱은 `Authorization: Bearer <발급받은 키>` 헤더를 넣습니다. 키는 회원 화면 → AI 연결에서 발급하며, 원문은 발급할 때 한 번만 보입니다.

자세한 안내는 [AI 연결 안내](https://wangbae.com/ai-connect/)에 있습니다.

## 이렇게 물어보세요

- "우리 회사 알림 조건에 맞는 설계 용역 중 이번 주 마감인 공고 찾아 줘"
- "공고번호 [공고번호]를 우리 회사 등록 업종과 지역 기준으로 대조해 줘"
- "이 공고 첨부에서 평가 기준 배점만 요약해 줘"
- "이 발주기관의 최근 1년 용역 개찰을 표본 수와 함께 정리해 줘"
- "이 공고와 비슷한 공고는 누가 낙찰받았어?"
- "[업체명]의 올해 투찰 이력 보여 줘"
- "다음 달 발주 예정인 정보시스템 유지관리 사업 찾아 줘"
- "이 사전규격에 대응하는 본공고가 올라왔어?"
- "경남 창원시 기관이 올해 맺은 용역 계약을 월별 건수와 금액으로 정리해 줘"

질문 끝에 "procurely로 찾아 줘"를 붙이면 AI가 이 연결을 먼저 씁니다.

자주 하는 일은 질문 틀(MCP 프롬프트)로도 넣어 두었습니다. 프롬프트를 지원하는 앱에서 고르면 됩니다: 이번 주 우리 회사 공고, 공고 찾아 요약, 참가 자격 확인, 경쟁사 투찰 흐름, 발주기관 사정률 보기, 분기 실적 정리.

## 도구 15개

| 도구 | 하는 일 |
|---|---|
| `search_bids` | 입찰공고 검색, 전체 집계(`summary=true`) |
| `search_prespecs` | 사전규격 검색 |
| `search_order_plans` | 발주계획 검색 |
| `search_awards` | 개찰·낙찰 결과 검색, 업체 투찰 이력(`bidder`), 전체 집계(`summary=true`) |
| `search_contracts` | 계약 검색, 전체 집계(`summary=true`) |
| `get` | 공고·사전규격·계약 상세(`include` 로 낙찰·투찰자 전체·계약·변경 이력·공고 종합 분석을 붙임) |
| `read_attachment` | 공고·사전규격 첨부 읽기 |
| `find` | 업체 찾기·업체 등록 정보(사업자번호), 수요기관 찾기 |
| `analyze` | 입찰 통계 분석 |
| `check_eligibility` | 참가 자격 조건 대조 |
| `my_bids` | 우리 회사 자격 조건 일치 공고(알림 메일과 같은 목록, 우선순위 목록 `view=ranked`) |
| `my_report` | 우리 회사 실적·경쟁사 보고서 |
| `my_workspace` | 내 업무 공간 보기(알림 조건 후보 `recommend=true`) |
| `rules` | 조달 법령·기준 찾기, 업종 근거 법규 |
| `help` | 왕배 사용 안내 |

전체 집계는 `group_by`(월·기관·소재지 등)와 `segments`(직접 정한 분류)로 나눠 셀 수 있습니다. 없는 인자 이름을 넣으면 무시하지 않고 오류로 알려 줍니다.

## 개인정보

- AI 앱에서 질문하면 그 앱이 요청한 조회 결과(공개 조달 자료, 회원사의 알림 조건·챙긴 공고 등)가 그 앱에 전달됩니다. 질문과 조회 결과는 이용하는 AI 앱의 정책에 따라 처리됩니다.
- 로그인으로 연결한 앱은 왕배 회원 화면 → AI 연결에서 보고 끊을 수 있습니다. 접속 키는 언제든 회수할 수 있습니다.
- 자세한 내용은 [개인정보처리방침](https://wangbae.com/privacy-policy/)을 보세요.

## 문의

[이슈](https://github.com/wangbae/procurely-mcp/issues)에 남겨 주세요.

## 라이선스

이 저장소의 설정 파일과 문서는 [MIT 라이선스](LICENSE)를 따릅니다. procurely 서버와 그 소스 코드, 서버가 제공하는 자료에는 적용되지 않으며, 왕배 이름과 로고에 대한 권리도 주지 않습니다.
