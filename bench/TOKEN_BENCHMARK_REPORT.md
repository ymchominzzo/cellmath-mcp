# CellMath 토큰 절감 벤치마크 — 실측 결과

엔드포인트 `https://cellmath.ai.studio/api/mcp` · 실행 2026-12-17 16:23 KST · 프로젝트 키 (공개용으로 접미사 비표기) · 스크립트 v1.0.1

모든 수치는 이 스크립트가 실서버에 실제로 보낸 요청과 받은 응답 본문에서 뽑았습니다. 재현:

```bash
export CELLMATH_API_KEY=sk_live_...
python3 run_token_benchmark.py        # token_results.json + 이 리포트 생성
python3 run_token_benchmark.py --dry-run   # 서버 호출 없이 코퍼스 토큰만
```

## 핵심 수치

| 측정 항목 | 값 |
| --- | --- |
| 코퍼스 | 문서 **18개**, 14,243자, **10,231 토큰** (tiktoken cl100k_base) |
| Baseline (매 턴 전문 탑재) | **10,231 토큰/턴** × 15턴 = **153,465 토큰** |
| CellMath `search` 응답 (본문) | 평균 **340 토큰/턴** · 총 5,104 · **절감 96.7%** |
| CellMath 2단계 (`search`+`get` top-1) | 평균 **989 토큰/턴** · 총 14,839 · **절감 90.3%** |
| 툴 스키마 포함 (턴당 가산) | +1,683 토큰 → search 기준 **80.2%** 유지 |
| 최초 적재 비용 | `vault_commit` 18회 **1,269 토큰** + 스키마 1,683 = **2,952 토큰** |
| 손익분기 | 2단계 기준 **0.3턴**(응답 본문) / **1.3턴**(셀 본문+스키마) 만에 적재 비용 회수 |
| 정답 셀 회수율 (Recall@10) | **100.0%** (15/15) · Recall@5 100.0% · Top-1 정답 86.7% |
| 정답이 인덱스 스니펫에 있음 | 60.0% (나머지는 `get` 필요) |
| 정답이 top-1 본문에 있음 (2단계 후) | **86.7%** |
| `search` 지연시간 | **p50 84.7 ms**, p95 109.1 ms (n=20, 고정 질의) |
| 테스트 셀 정리 | **완료** — 인벤토리 50건으로 복구 |

## 수치 해석

- **전문 탑재 대비 96.7% 절감**은 `result.content[0].text`(클라이언트가 컨텍스트에 넣는 본문)만 셈한 값입니다. 이 본문은 서버가 JSON을 그대로 돌려주던 버전에서는 JSON이었고, `result.structuredContent`로 옮긴 뒤(2026-12-17)에는 `[search] N hit(s)` 머리줄 + 항목별 한 줄 포인터(id·점수·상태·gate/freshness·제목)입니다. 제목·스니펫만 남긴 최소 표현은 평균 201토큰(**98.0% 절감**)으로, 이론적 하한입니다.
- **2단계(`search`+`get`)로 내려가면 절감은 90.3%** 로 줄어듭니다. 인덱스는 telegraphic 모드라 제목·스니펫만 주고 본문을 주지 않기 때문에, 정확한 값을 답하려면 `get`이 필요합니다. 이 벤치마크는 그 비용을 숨기지 않고 함께 셉니다.
- **정답이 검색 스니펫 안에 있는 비율은 60.0%** (9/15) 입니다. 나머지 6건은 스니펫에 답이 없어 `get`을 한 번 더 불러야 합니다. 토큰 절감을 주장할 때 1단계 수치만 인용하면 과장이 됩니다.
- **정답 셀을 실제로 열었을 때 답이 들어 있는 비율은 100.0%** 입니다. 회수(recall)와 답변 가능성(grounded answer)을 분리해 둔 이유는, 셀을 찾았는데 본문에 답이 없는 경우와 아예 못 찾은 경우를 구분하기 위해서입니다.
- **툴 스키마 1,683토큰은 한 번만 지불**하면 되지만, 턴 수가 적으면 무시할 수 없습니다. 아래 손익분기 표를 함께 보세요.
- **`structuredContent`를 읽는 클라이언트는 다르게 낸다.** 같은 응답의 `structuredContent`(JSON)는 평균 875토큰/턴으로 본문(340)의 약 2.6배입니다. 둘 중 하나만 컨텍스트에 넣으므로 실제 비용은 클라이언트가 어느 쪽을 읽느냐로 갈립니다(둘 다 넣으면 wire, 평균 1,199토큰/턴).
- **질의별 편차가 큽니다.** search 본문이 가장 작은 질의는 Q12 184토큰, 가장 큰 질의는 Q11 707토큰입니다. 검색이 관련 셀을 많이 물어올수록 응답이 커지므로, '평균 96.7% 절감'은 평균입니다. 최악의 한 턴은 search만으로 baseline의 7%, 2단계로는 9%입니다 — 가장 무거운 질의에서도 전문 탑재를 넘지 않습니다.
- **최초 적재 1,269토큰**(응답 본문 기준, 셀 본문까지 세면 9,996토큰)은 baseline에는 없는 비용입니다. 18개 문서를 한 번 넣는 비용이고, 2단계 기준 응답 본문으로는 **0.3턴**, 셀 본문+스키마까지 세는 보수적 기준으로는 **1.3턴** 이후부터 순이익입니다.

## 1. 코퍼스 (baseline이 매 턴 싣는 전문)

문서 18개 · 14,243자 · tiktoken cl100k_base 기준 **10,231토큰**. 같은 내용을 채팅 메시지 배열(JSON)로 직렬화하면 10,888토큰입니다. 리포트는 Markdown 결합을 기준으로 씁니다(에이전트가 흔히 쓰는 `CLAUDE.md`/메모리 파일 형태).

| # | 문서 | 토큰 | 자 |
| --- | --- | --- | --- |
| 01 | `01-adr-001-append-only-ledger.md` | 679 | 1,097 |
| 02 | `02-inc-2026-10-14-firestore-index.md` | 587 | 1,028 |
| 03 | `03-inc-2026-11-02-coldstart.md` | 547 | 766 |
| 04 | `04-pay-gateway-contract.md` | 691 | 866 |
| 05 | `05-pay-refund-idempotency.md` | 606 | 817 |
| 06 | `06-deploy-release-rules.md` | 524 | 680 |
| 07 | `07-env-topology.md` | 575 | 1,182 |
| 08 | `08-auth-session.md` | 497 | 720 |
| 09 | `09-pii-retention.md` | 570 | 741 |
| 10 | `10-rate-limits.md` | 454 | 620 |
| 11 | `11-test-data-policy.md` | 486 | 613 |
| 12 | `12-rollback-runbook.md` | 496 | 728 |
| 13 | `13-oncall-severity.md` | 574 | 719 |
| 14 | `14-gcp-budget.md` | 527 | 702 |
| 15 | `15-api-versioning.md` | 403 | 575 |
| 16 | `16-search-korean-morphology.md` | 552 | 745 |
| 17 | `17-vector-db-selection.md` | 515 | 741 |
| 18 | `18-meeting-2026-11-28.md` | 713 | 903 |
| | **합계** | **9,996** | **14,243** |

표의 합계 9,996토큰은 문서 본문만 센 값이고, baseline 10,231토큰은 여기에 `## FILE:` 제목 헤더와 프리앰블을 붙인 값입니다(파일명은 실제로도 컨텍스트에 들어갑니다).

## 2. 질의별 실측

질의 15개(키워드 9, 자연어 6), `vault_access(action="search", limit=10)` 기본값 사용. 토큰은 서버가 실제로 돌려준 본문 그대로입니다.

| ID | 유형 | 질의 | 정답 셀 순위 | search 토큰 | 2단계 토큰 | 정답이 스니펫에 | 정답이 top-1 본문에 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Q01 | keyword | Cloud Run 리전 | 1 | 453 | 1,167 | — | O |
| Q02 | keyword | 콜드스타트 p95 | 1 | 186 | 900 | — | O |
| Q03 | natural | 빌링 MID 발급은 며칠 걸려? | 1 | 194 | 1,060 | — | O |
| Q04 | natural | 배포는 무슨 요일에 할 수 있어? | 1 | 241 | 933 | O | O |
| Q05 | natural | 정산 목록 500 장애 원인이 뭐였지? | 1 | 640 | 1,398 | O | O |
| Q06 | keyword | 환불 멱등키 | 1 | 194 | 975 | O | O |
| Q07 | keyword | 세션 만료 시간 | 2 | 374 | 453 | O | — |
| Q08 | natural | 개인정보 보관 기간 얼마나 돼? | 1 | 189 | 924 | — | O |
| Q09 | keyword | API 호출 제한 RPM | 1 | 473 | 1,083 | O | O |
| Q10 | keyword | 롤백 절차 | 1 | 186 | 849 | — | O |
| Q11 | keyword | P1 장애 기준 | 2 | 707 | 891 | O | — |
| Q12 | keyword | 월 예산 상한 | 1 | 184 | 876 | O | O |
| Q13 | keyword | 한국어 형태소 분석기 | 1 | 191 | 915 | O | O |
| Q14 | natural | 테스트 데이터 목업 써도 돼? | 1 | 697 | 1,346 | O | O |
| Q15 | natural | 연간 요금제 어떻게 하기로 했지? | 1 | 195 | 1,069 | — | O |

평균: search **340**, 2단계 **989** 토큰/턴. 같은 턴의 baseline은 **10,231** 토큰입니다.

## 3. 절감률 — 어떤 토큰을 세느냐에 따라

| 셈 방식 | 턴당 토큰 | 15턴 총합 | baseline 대비 절감 |
| --- | --- | --- | --- |
| Baseline 전문 탑재 | 10,231 | 153,465 | — |
| search 응답 · 최소 표현(제목+스니펫) | 201 | 3,020 | 98.0% |
| search 응답 · JSON 본문 (기본) | 340 | 5,104 | 96.7% |
| search 응답 · JSON 본문 + 툴 스키마 매 턴 | 2,023 | 30,349 | 80.2% |
| 2단계(search+get) · JSON 본문 | 989 | 14,839 | 90.3% |
| 2단계 + 적재·스키마 1회 비용 포함 | 1,186 | 17,791 | 88.4% |
| search HTTP 원문(SSE+JSON-RPC 봉투) | 1,199 | 17,985 | 88.3% |

> 가장 보수적인 줄은 **‘2단계 + 적재·스키마 1회 비용 포함’** 입니다. 15턴 기준으로 이 값이 실제 체감 절감률에 가장 가깝습니다. 턴 수가 늘면 1회 비용이 희석되어 2단계 본문 절감률(위 표 5행)에 수렴합니다.

## 4. 손익분기

| 항목 | 토큰 |
| --- | --- |
| 적재(`vault_commit` 18회) 응답 본문 | 1,269 |
| ↳ 셀 본문만 (응답 메타데이터 제외) | 9,996 |
| `tools/list` 스키마 | 1,683 |
| **1회 설정 비용 합계** | **2,952** |
| ↳ 셀 본문까지 세는 보수적 합계 (셀 본문 + 스키마) | 11,679 |
| 턴당 절감 (search만) | 9,891 |
| 턴당 절감 (2단계) | 9,242 |
| **손익분기 턴 수 (2단계)** | **0.3** |
| **손익분기 턴 수 (2단계, 보수적 기준)** | **1.3** |

적재 응답 본문(1,269토큰)은 셀 본문(9,996토큰)의 0.13배밖에 안 되므로, 응답 본문 기준 손익분기 **0.3턴**은 실제로 지불하는 양을 낮게 잡은 값입니다. 볼트에 보내는 셀 본문과 스키마까지 세는 보수적 기준(11,679토큰)으로는 **1.3턴**이며, 검색만 쓸 때는 응답 기준 0.3턴입니다.


## 5. 품질 — 토큰만 줄고 엉뚱한 셀이 오면 의미가 없다

| 지표 | 값 |
| --- | --- |
| Recall@10 (정답/허용 셀이 상위 10개에 포함) | **100.0%** |
| Recall@5 | 100.0% |
| Top-1 정답 | 86.7% |
| 정답이 검색 스니펫(snippet)에 존재 | 60.0% |
| 정답이 top-1 `get` 본문에 존재 | 86.7% |

| 질의 유형 | n | Recall@10 | Top-1 | search 평균 토큰 | 2단계 평균 토큰 |
| --- | --- | --- | --- | --- | --- |
| keyword | 9 | 100.0% | 77.8% | 328 | 901 |
| natural | 6 | 100.0% | 100.0% | 359 | 1,122 |

**회수는 했지만 1위가 아닌 질의 2건**: Q07(순위 2), Q11(순위 2). 1위를 그대로 hydrate하면 정답을 놓치므로, 2단계 정답률이 Recall@10보다 낮게 나옵니다.

### 침묵(off-corpus) 질의

코퍼스에 없는 주제를 물으면 0건을 돌려주는지(Zero-Match Silence) 본 것입니다. 점수 대상이 아니고 관측만 기록합니다.

| ID | 질의 | 결과 수 | silent_mode | 본문 토큰 | 반환된 항목 |
| --- | --- | --- | --- | --- | --- |
| X1 | iOS 앱 푸시 알림 설정 | 0 | True | 34 | — |
| X2 | 택배 물류 계약 단가 | 1 | False | 198 | [Cell] [Nimbus] 결제 게이트웨이 계약·심사 제약 (PortO |

0건이 돌아온 질의는 2건 중 1건이었습니다. 나머지는 코퍼스 밖 질의인데도 느슨하게 맞는 셀을 돌려줬습니다 — ‘무관하면 침묵한다’가 키워드 겹침이 조금이라도 있으면 성립하지 않는 경우가 있다는 관측입니다. 에이전트가 이 응답을 그대로 컨텍스트에 넣으면 무관한 셀 토큰을 지불하게 됩니다.

## 6. 지연시간과 limit 민감도

고정 질의(`환불 멱등키`) 20회 반복: min 74.3 ms · **p50 84.7 ms** · p95 109.1 ms · max 183.2 ms · mean 91.6 ms

`limit`을 바꾸면 토큰이 어떻게 변하는지(`배포 규칙`):

| limit | 반환 항목 | 본문 토큰 | 최소 표현 토큰 | ms |
| --- | --- | --- | --- | --- |
| 3 | 3 | 494 | 239 | 70.3 |
| 5 | 5 | 808 | 508 | 71.9 |
| 10 | 6 | 970 | 630 | 81.3 |
| 20 | 6 | 970 | 630 | 78.3 |

질의 15건의 search 지연 분포: min 59.5 · p50 67.8 · p95 158.7 · max 158.7 ms

## 7. 적재 결과

| # | 셀 ID | 응답 본문 토큰 | 셀 본문 토큰 | 마스킹 | 태그 이중언어 |
| --- | --- | --- | --- | --- | --- |
| 01 | `cell_fact_nimbusadr001_1797492201053_v1` | 64 | 679 | None | True |
| 02 | `cell_fact_nimbusinc202_1797492201512_v1` | 64 | 587 | None | True |
| 03 | `cell_fact_nimbusinc202_1797492202023_v1` | 64 | 547 | None | True |
| 04 | `cell_fact_nimbus결제게이트웨_1797492203549_v1` | 69 | 691 | None | True |
| 05 | `cell_fact_nimbus환불처리규칙_1797492204011_v1` | 72 | 606 | None | True |
| 06 | `cell_fact_nimbus배포규칙re_1797492204507_v1` | 72 | 524 | None | True |
| 07 | `cell_fact_nimbus운영환경지도_1797492205003_v1` | 86 | 575 | None | True |
| 08 | `cell_fact_nimbus인증세션규칙_1797492205504_v1` | 71 | 497 | None | True |
| 09 | `cell_fact_nimbus개인정보마스_1797492206003_v1` | 73 | 570 | 4 | True |
| 10 | `cell_fact_nimbusapi호출제_1797492206509_v1` | 83 | 454 | None | True |
| 11 | `cell_fact_nimbus테스트데이터_1797492207007_v1` | 67 | 486 | None | True |
| 12 | `cell_fact_nimbus롤백런북ro_1797492207507_v1` | 71 | 496 | None | True |
| 13 | `cell_fact_nimbus온콜에스컬레_1797492208020_v1` | 74 | 574 | None | True |
| 14 | `cell_fact_nimbusgcp비용예_1797492208509_v1` | 68 | 527 | None | True |
| 15 | `cell_fact_nimbusapi버전관_1797492209013_v1` | 67 | 403 | None | True |
| 16 | `cell_fact_nimbus한국어검색색_1797492209514_v1` | 70 | 552 | None | True |
| 17 | `cell_fact_nimbus벡터저장소선_1797492210017_v1` | 70 | 515 | None | True |
| 18 | `cell_fact_nimbus202611_1797492210512_v1` | 64 | 713 | None | True |

마스킹 발생 **4건 / 셀 1개** — PII 정책 문서에 들어 있던 더미 카드번호·주민번호·전화번호가 저장 시점에 마스킹된 결과입니다. 원문이 그대로 저장됐다면 이 수치는 0이었을 것입니다.

## 8. 테스트 셀 정리

- 시작 인벤토리: **50건** · 종료: **50건**
- 삭제 요청 18건, 성공 18건
- 잔여 셀 없음 — 인벤토리가 시작 상태로 복구되었습니다.

## 9. 방법론과 한계 (정직하게)

- **baseline은 매 턴 전문을 다시 싣는 무상태 에이전트를 가정합니다.** 한 대화 안에서 프롬프트 캐시를 쓰면 과금은 줄지만 컨텍스트 창 점유는 그대로이고, 캐시 만료·재배치가 있습니다. 반대로 한 대화가 길어져 전문이 컨텍스트에 누적되는 방식이면 baseline은 여기 숫자보다 커지므로, 이 비교는 baseline에 불리하지 않은 쪽(작은 쪽)을 택한 것입니다. 여기서는 ‘컨텍스트에 들어가는 토큰 수’를 셌습니다.
- **코퍼스는 우리가 작성한 18문서(약 1.4만 자)입니다.** 절감률은 코퍼스 크기에 비례합니다 — 문서가 3개뿐이면 절감은 거의 없습니다. 숫자와 함께 코퍼스 크기를 봐야 합니다.
- **질의 15개도 우리가 골랐습니다.** 실제 트래픽의 표본이 아니며, 정답 셀을 미리 알고 라벨링했습니다(oracle 라벨). Recall은 이 라벨 기준입니다.
- **`search` 1회 응답만으로는 정확한 값을 답하기 어렵습니다.** telegraphic 인덱스가 제목·스니펫만 주기 때문입니다. 그래서 2단계 수치를 함께 냈고, 1단계 수치만 인용하지 말 것을 권합니다.
- **적재 비용은 응답 본문 기준입니다.** 서버가 돌려주는 `input_gate`·`tag_audit` 메타데이터까지 포함하므로 과대평가이며, 셀 본문만 센 값도 같이 적었습니다.
- **한 엔드포인트, 한 번의 실행**입니다. Cloud Run(us-west1)을 서울에서 호출해 네트워크 시간이 섞여 있습니다.
- **서버 내부 동작(색인 방식·LLM 호출 여부)은 블랙박스**입니다. 응답 본문에서 관측한 것만 주장합니다.
- **저장된 셀은 원문과 100% 같지 않습니다.** 서버가 ingest 시점에 PII를 마스킹했으므로(이번 실행 4건) 해당 셀의 본문 토큰이 원문과 약간 다릅니다. 마스킹이 없었다면 더 늘어납니다.

## 10. 인용할 때 쓰면 좋은 문장

- "18개 문서 10,231토큰을 매 턴 싣던 프로젝트 메모리를, CellMath 검색 응답 평균 340토큰으로 줄였습니다(96.7%↓). 본문까지 열어 정답을 확인하는 2단계 기준으로는 989토큰입니다(90.3%↓)."
- "정답 셀 회수율은 15/15, top-1도 13/15였고, 정답이 검색 스니펫에 있는 경우는 9/15였습니다. 나머지는 본문을 한 번 더 열어야 합니다."
- "최초 적재 1,269토큰(응답 기준)을 포함해도 2단계 기준 0.3턴이면 순이익입니다. 볼트로 보낸 셀 본문과 스키마까지 세는 보수적 기준으로도 1.3턴입니다."
- 인용 시 **코퍼스 크기(18문서·10,231토큰)** 와 **어떤 토큰을 셌는지(1단계/2단계, 스키마 포함 여부)** 를 함께 적지 않으면 비교 불가능한 숫자가 됩니다.

### English (README · X 게시용)

```text
Can an agent carry a project's memory without carrying the whole project?

On 2026-12-17, we stored 18 documents of a settlement-SaaS project (14,243 characters, 10,231 tokens in cl100k_base) as 18 cells on one live endpoint, then asked 15 representative questions through `vault_access(search)` — 9 keyword-style, 6 natural language, Korean and English mixed.

The average search response was 340 tokens against a 10,231-token full-context baseline (96.7% fewer). The index is telegraphic, so answering an exact question also needs one `get`; that two-step average was 989 tokens (90.3% fewer). Recall@10 was 15/15, the correct cell ranked first 13/15, and the answer was already in the search snippet for 9 of 15.

Ingest is not free: 1,269 tokens for 18 commits (responses), plus 1,683 tokens of tool schema. With both included, the two-step workflow pays for itself after 0.3 turns (1.3 turns if the cell bodies sent on ingest are counted as well). The worst single query cost 9% of full context, so savings depend on how many cells a question pulls. Of 2 off-corpus questions, 1 came back empty and the rest returned a loosely related cell rather than silence.

One run, one endpoint, one hand-written corpus and 15-question set. Re-run it with your own key: `python3 run_token_benchmark.py`.
```

이 문단은 수치를 실패 없이 담고 있지만, **‘18문서·10,231토큰 코퍼스’와 ‘1·2단계 구분’을 빼면 다른 제품 수치와 비교할 수 없습니다.** README에 넣을 때 두 조건을 함께 남기세요.

## 환경

- python: `3.12.16`
- platform: `Linux-6.12.118-guest-1.2-x86_64-with-glibc2.41`
- tokenizer: `tiktoken 0.14.0`
