# 알파포인트 조달 MCP (AlphaPoint Procurement MCP)

**알파포인트 조달**(https://alphapoint.co.kr)은 조달청 나라장터 공공데이터로 만든 무료 입찰 도구입니다. 이 저장소는 알파포인트 조달을 Claude, ChatGPT 같은 AI 비서에 연결하는 원격 MCP 서버의 사용 안내입니다.

- 서버 주소: `https://alphapoint.co.kr/mcp` (Streamable HTTP)
- 로그인·API 키 없음, 읽기 전용, 무료
- MCP Registry 이름: `kr.co.alphapoint/mcp`

> **English summary.** AlphaPoint is a free tool for Korean public procurement (KONEPS, 나라장터). Its remote MCP server at `https://alphapoint.co.kr/mcp` needs no sign-in and is read-only. An assistant can look up a supplier's bids, wins and contracts, find the rivals it meets most, list open notices a supplier qualifies for, analyze a notice's likely bid range, and calculate the lower-limit price and contract-stage amounts. Data comes from the Public Procurement Service's open data and is refreshed several times a day. Results are in Korean.

## 연결하면 할 수 있는 것

| 도구 | 하는 일 | 이렇게 물어보세요 |
|---|---|---|
| `find_company` | 업체명이나 사업자등록번호로 나라장터 등록 업체 찾기(최대 5곳) | "○○건설이라는 조달 업체 찾아줘" |
| `get_company` | 최근 1년 투찰·낙찰·계약 건수와 계약금액, 주요 계약 기관 | "이 업체의 최근 1년 나라장터 실적을 요약해줘" |
| `get_bid_results` | 낙찰률, 투찰이 어디서 끝났는지의 분포, 아깝게 놓친 개찰 | "이 업체는 주로 어떤 결과로 떨어졌어?" |
| `get_rivals` | 같은 개찰에서 자주 만난 업체와 서로 낙찰한 횟수 | "이 업체가 자주 맞붙는 곳은 어디야?" |
| `get_contracts` | 최근 1년 계약의 계약일·계약명·금액·수요기관(20건)과 전체 건수 | "이 업체가 최근에 맺은 계약을 보여줘" |
| `get_history` | 달마다의 입찰·낙찰·계약 건수와 한 달의 기록 | "이 업체가 지난달에 참여한 입찰을 보여줘" |
| `get_openings` | 업체가 참여한 개찰과 참여 업체의 순위·투찰률·결과 | "그 개찰에는 어떤 업체들이 참여했고 몇 순위였어?" |
| `get_matching_notices` | 업체의 업종·물품·소재지에 맞는 진행 중인 입찰공고 | "우리 회사가 지금 참여할 수 있는 나라장터 공고 알려줘" |
| `analyze_notice` | 공고 한 건의 일정·기초금액·낙찰하한율·참가 제한과 지난 개찰에서 사정률이 많이 나온 구간 다섯 개 | "R26BK01234567 공고 투찰 구간 알려줘" |
| `get_agency` | 수요기관의 최근 1년 계약, 수의계약 비중, 분야별 낙찰 업체와 낙찰률 | "화성시청은 어떤 업체가 주로 낙찰받아?" |
| `search_companies` | 시·도와 업종(면허)·물품으로 계약이 있는 업체 찾기(최대 20곳) | "인천에 전기공사업 하는 업체 중 계약 많은 곳은?" |
| `check_sanction` | 업체가 지금 효력이 있는 부정당 제재를 받고 있는지 | "○○건설 지금 부정당 제재 받고 있어?" |
| `calculate_contract_costs` | 계약금액으로 계약보증금, 선금, 지체상금, 하자보수보증금 계산 | "지자체 물품 계약 8천만 원이면 계약보증금이랑 지체상금은?" |
| `calculate_lower_limit` | 기초금액과 낙찰하한율로 사정률별 예정가격과 낙찰하한선 계산 | "지방자치단체 물품, 기초금액 1억 2,300만 원, 하한율 87.745%면 하한 금액이 얼마야?" |

마지막 질문의 답은 사정률 100%일 때 낙찰하한선 107,926,350원입니다. [하한 금액 계산기](https://alphapoint.co.kr/tools/lower-limit?buyer=local&work=goods&base=123000000&rate=87.745)에 같은 값을 넣은 결과와 같습니다.

## 연결 방법

### Claude

1. claude.ai에서 [Customize › Connectors](https://claude.ai/customize/connectors)를 엽니다.
2. **Add custom connector**를 누릅니다.
3. 서버 주소에 `https://alphapoint.co.kr/mcp`를 넣고 **Add**를 누릅니다. 로그인 정보는 넣지 않습니다.
4. 대화 창의 + 메뉴에서 연결을 켜고 질문합니다.

Claude Code에서는 다음 명령으로 추가합니다.

```sh
claude mcp add --transport http alphapoint https://alphapoint.co.kr/mcp
```

### ChatGPT

1. ChatGPT 웹에서 [chatgpt.com/plugins](https://chatgpt.com/plugins)를 엽니다.
2. + 버튼을 누르고 **Add custom MCP server**를 고릅니다.
3. 이름에 `알파포인트`, 서버 주소(Server URL)에 `https://alphapoint.co.kr/mcp`를 넣습니다.
4. 인증은 **No authentication**을 고르고 안내에 따라 만듭니다.
5. 새 대화의 입력창에 `@`를 쳐서 알파포인트를 고르고 질문합니다.

### 그 밖의 MCP 클라이언트

원격 MCP 서버(Streamable HTTP)를 지원하는 클라이언트라면 같은 주소로 연결됩니다.

```json
{
  "mcpServers": {
    "alphapoint": { "type": "http", "url": "https://alphapoint.co.kr/mcp" }
  }
}
```

메뉴 이름과 설정 형식은 앱과 버전에 따라 다를 수 있습니다. 화면과 함께 보는 안내는 [연결 방법 가이드](https://alphapoint.co.kr/blog/guide/ai-assistant-connect)에 있습니다.

## 자료와 숫자의 기준

- **출처:** 조달청이 공공데이터포털(data.go.kr)에 공개하는 나라장터 입찰공고, 개찰 결과, 계약, 조달업체 등록정보입니다. 개찰과 계약은 하루 여러 번, 입찰공고는 하루 두 번 받아 갱신합니다. 나라장터 원본보다 늦게 반영될 수 있고, 조달청이 정정하면 숫자가 바뀝니다.
- **투찰률:** 투찰금액 ÷ 예정가격.
- **사정률:** 예정가격 ÷ 기초금액 × 100.
- **낙찰하한선:** 예정가격 × 낙찰하한율. A값이 있는 공사는 (예정가격 − A값) × 낙찰하한율 + A값.
- **계산과 투찰 구간은 참고용입니다.** 예정가격은 추첨으로 정해지므로 낙찰이나 하한선 통과를 보장하지 않습니다. 투찰 전에 공고문과 나라장터 화면의 금액을 확인하세요.
- 기업 공개 페이지에 싣지 않는 정보(대표자, 상세 주소, 연락처)는 도구도 답하지 않습니다.

## 한도

- 연결 하나에서 1분에 30번, 하루에 500번까지 조회할 수 있습니다.
- 계약, 달의 기록, 개찰 참여 업체 같은 목록은 한 번에 20건까지 답합니다. 나머지는 결과에 함께 나오는 기업 페이지에서 볼 수 있습니다.
- 한동안 조회되지 않은 업체의 입찰 결과와 경쟁 업체는 계산에 1분쯤 걸릴 수 있습니다.

## 인용과 이용 조건

알파포인트 조달의 공개 페이지와 도구 결과는 검색 엔진과 AI가 수집하고, 답변에 요약·인용하고, 모델 학습에 써도 됩니다. 인용할 때에는 출처를 "알파포인트 조달"로 밝히고 해당 페이지 주소와 기준일을 함께 적어 주세요. 자세한 내용은 [AI·검색 엔진 이용 안내](https://alphapoint.co.kr/ai)와 [이용약관](https://alphapoint.co.kr/terms)에 있습니다.

이 저장소에는 사용 안내만 있습니다. 서버 코드는 들어 있지 않습니다.

## 문의

숫자가 원문과 다르거나 도구가 기대와 다르게 답하면 이 저장소의 Issues나 [소개 페이지의 정정 요청](https://alphapoint.co.kr/about#corrections)으로 알려 주세요.
