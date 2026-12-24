# 바뀐 것

판 번호는 `server.json` 의 `version` 과 같습니다.

## 판 번호를 올리지 않은 변경 (2026-12-24)

- README 에서 "모든 도구는 조회 전용"이라는 문장을 빼고, 도구가 바깥 기관에 보내는 것과 왕배 서버에 저장하는 것을 적었습니다.
- 도구에 없는 인자 이름을 넣으면 무시하지 않고 오류로 알려 줍니다.
- README 에 전체 집계(`summary`·`group_by`·`segments`), 발주한 기관의 소재지 조건(`inst_region`), 질문 틀(프롬프트)을 적었습니다.

## 판 번호를 올리지 않은 변경 (2026-12-23)

- 회원 도구를 26개에서 15개로 합쳤습니다. 상세는 `get`(공고·사전규격·계약, 낙찰·투찰자·공고 종합 분석은 `include`), 첨부는 `read_attachment`, 업체·수요기관은 `find`, 법령·업종 근거 법규는 `rules`, 업체 투찰 이력은 `search_awards` 의 `bidder`, 우선순위 목록은 `my_bids` 의 `view=ranked`, 알림 조건 후보는 `my_workspace` 의 `recommend=true` 로 봅니다. 옛 도구 이름(`get_bid`·`get_prespec`·`get_award`·`get_contract`·`read_prespec_attachment`·`analyze_bid_opportunity`·`get_company`·`search_company`·`search_institution`·`get_industry_rule`·`lookup_procurement_rule`·`search_bidders`·`match_my_opportunities`·`recommend_prefs`)은 없어졌습니다.

## 판 번호를 올리지 않은 변경 (2026-12-21)

- Codex CLI 로그인 명령에서 `--oauth-client-registration dcr` 을 뺐습니다(기본값으로 로그인됨).
- ChatGPT 앱 목록 신청 꾸러미 `openai-plugin/` 을 저장소에서 뺐습니다. 신청 화면에 올리는 파일이라 이 저장소로 설치하는 사용자에게는 쓸모가 없습니다.

## v1.0.2 — 소개 문구 정리 (2026-12-19)

- ChatGPT 앱 목록 신청 꾸러미 `openai-plugin/`(plugin.json·mcp.json·로고, 로그인은 OAuth CIMD)을 더했습니다.
- 등록 정보·플러그인·README 의 소개에서 분야(용역·공사) 표기를 빼고, 참가 자격 대조만 앞세우던 문장을 조회·정리·분석·대조 네 동작으로 맞췄습니다. MCP Registry 등록 정보(`server.json`)를 운영 중인 값(제목 wangbae.com procurely, 한국어 설명)과 같게 했습니다.

## v1.0.1 — 연결 설정 저장소 공개 (2026-12-18)

- Claude Code 플러그인(`/plugin marketplace add wangbae/procurely-mcp`), Gemini CLI 확장 설정과 Codex CLI 연결 안내를 더했습니다.
- MCP Registry 등록 정보의 저장소 주소를 이 저장소로 바꿨습니다.
