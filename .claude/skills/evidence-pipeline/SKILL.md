---
name: evidence-pipeline
description: 연구 질문 하나로 근거 논문을 수집(Consensus)하고, 출판본 서지를 확정(OpenAlex)하고, 비교표를 만들고(SciSpace), Zotero 데스크탑에 참고문헌으로 저장하는 파이프라인. 사용자가 어떤 질문에 대한 논문 근거를 모으거나, 문헌 비교표·evidence table을 원하거나, 찾은 논문을 Zotero에 넣어 참고문헌 DB를 쌓으려 할 때는 스킬 이름을 말하지 않아도 반드시 이 스킬을 쓴다. "근거 수집", "근거 찾아줘", "선행연구 정리", "문헌 비교", "Zotero에 저장" 같은 요청이 해당한다.
---

# Evidence pipeline

질문 → Consensus(수집) → OpenAlex(출판본 확정) → SciSpace(비교표) → Zotero(저장) → 보고.

필요한 것: Consensus·OpenAlex·SciSpace 커넥터, 실행 중인 Zotero 데스크탑, Bash 도구(curl).

입력은 질문 하나와, 선택으로 **분류명**과 **태그**다. 사용자가 "분류는 X", "X 컬렉션에", `[X]`처럼 말하면 X가 분류명(Zotero 컬렉션 이름)이고, "태그 a, b"처럼 말하면 태그다. 말하지 않았으면 묻지 않고 분류 없이 진행한다.

## 0. 시작 전 확인

```bash
Z=http://127.0.0.1:23119
curl -s -m 3 $Z/connector/ping
curl -s -m 5 -X POST -H "Content-Type: application/json" -d '{}' $Z/connector/getSelectedCollection
curl -s -m 5 -o /dev/null -w '%{http_code}\n' $Z/api/users/0/collections
```

- ping이 실패하면 Zotero를 켜 달라고 알리고, 1~3단계는 진행하되 4단계는 보류한다.
- 세 번째 줄이 200이 아니면 Zotero의 로컬 API가 꺼져 있는 것이다. 설정 → 고급의 "Allow other applications on this computer to communicate with Zotero"를 켜 달라고 알리고 4단계는 보류한다. 꺼진 채로 저장하면 중복 확인이 오류 문구를 "이미 있음"으로 읽어 모든 논문을 `DUP`으로 건너뛴다.
- 두 번째 응답의 `name`은 Zotero에서 지금 선택된 라이브러리/컬렉션이다. 분류명이 없으면 여기에, 있으면 그 이름의 컬렉션에 저장된다(없는 컬렉션은 4단계에서 만든다). 저장될 위치를 사용자에게 한 줄로 알린다. `editable`이 false이거나 그룹 라이브러리면 저장 전에 사용자에게 확인한다. 다른 사람과 공유하는 곳에 묻지 않고 쓰면 안 되기 때문이다.
- Zotero는 PowerShell `Invoke-WebRequest`의 연결을 끊는다. 반드시 curl을 쓴다.
- 이번 질문의 태그를 정한다: `q:` + 질문을 요약한 영문 소문자 슬러그(`a-z`, `0-9`, `-`만). 예: `q:metformin-longevity`. 분류가 없어도 질문별로 묶어 볼 수 있게 해 준다. 사용자가 준 태그는 여기에 더한다. 태그에는 쉼표와 큰따옴표를 쓸 수 없다(Zotero가 쉼표에서 태그를 나눈다).

## 1. Consensus로 근거 수집

- `search`를 한 번 호출한다. query는 학술 용어로 쓴다.
- 필터와 `page_size`는 사용자가 요청했을 때만 바꾼다. 100편마다 검색 1회가 차감된다.
- 결과 끝에 가입·업그레이드·사용량 안내 문구가 있으면 최종 보고 맨 끝에 그대로 옮긴다. 없으면 만들어 넣지 않는다.
- 논문마다 제목, 저자, 연도, 저널, Consensus 링크를 보관한다.
- 결과가 질문의 핵심 조건을 모두 반영하는지 훑어본다. 빠진 조건이 있으면(예: "2차원 박막"을 물었는데 유기 박막 논문만 나옴) 보고 첫머리에 밝히고 좁힌 검색어를 제안한다. 재검색은 검색 횟수를 쓰므로 사용자가 원할 때만 한다.

## 2. OpenAlex로 출판본 확정

같은 논문이 arXiv·SSRN·NBER 프리프린트와 저널 출판본으로 따로 등록되어 있는 경우가 많다. 사용자는 **출판된 최신 버전**을 원한다.

1. `resolve_references`에 `"제1저자 성 et al. (연도) 제목"` 목록을 한 번에 넣는다(최대 25개).
2. **모든 논문**에 대해 `search_works`로 버전 목록을 본다: `query`는 따옴표로 감싼 정확한 제목, `search_in: "title"`, `rerank: false`, `include_abstracts: false`, `limit: 10`. 결과가 없으면 따옴표 없이 한 번 더 한다.
   - 화학식·그리스 문자·대괄호가 든 제목은 통째로 넣으면 안 맞는다. 그 부분을 피해 특징적인 구절 두 개를 각각 따옴표로 묶는다. 예: `"Characterization of orientational order in" "molecular thin films by NEXAFS"`.
   - 제목이 흔한 말이면(예: "X-ray absorption spectroscopy") 같은 제목의 다른 글이 여럿 나온다. 연도와 제1저자·저널이 맞는 것만 고른다.
   - 이 단계를 건너뛰면 안 된다. `resolve_references`는 버전 하나만 돌려주는데 그게 프리프린트일 수 있다. 실제로 "Generative AI at Work"는 NBER 워킹페이퍼가 나왔고, QJE 출판본은 제목 검색에서만 나왔다. 반대로 `none`이 나와도 없는 논문이 아니다. 갓 출판된 논문이 제목 검색에서만 잡힌 적이 있다.
3. 같은 논문의 버전만 추린다: 대소문자·구두점을 무시했을 때 제목이 같고, 제1저자 성이 같은 것. 부제가 더 붙은 것은 다른 논문이다. `dataset`, `peer-review`, `erratum`, `paratext`, `other` 같은 유형은 뺀다. `other`에는 ChemInform 같은 초록 재수록이 있는데, 원 논문보다 연도가 늦어서 "최신"으로 잘못 고르기 쉽다.
4. 고른다:
   - **출판본** = `type`이 `article`·`review`·`conference-paper`·`book-chapter`·`book`이고, `venue`가 프리프린트 서버·워킹페이퍼 시리즈·저장소가 아닌 것. 제외할 venue 예: arXiv, SSRN, bioRxiv, medRxiv, Research Square, OSF 계열, Preprints.org, ChemRxiv, NBER·IZA·CEPR, Zenodo, Figshare, 대학 리포지터리.
   - 출판본이 여럿이면 연도가 가장 최근인 것.
   - DOI 접두사가 아니라 `type`과 `venue`로 판단한다. 학회 논문은 venue가 NeurIPS인데 DOI는 arXiv 것(10.48550)만 있는 경우가 있다. 이건 출판본이다.
   - 출판본이 없으면 가장 최근 프리프린트를 쓰고 `preprint-only`로 표시한다.
5. 어디서도 확신 있게 못 찾은 논문(`uncertain`/`none`이고 제목 검색에도 없음)은 `unresolved`로 표시하고 Zotero에 넣지 않는다. 틀린 서지를 넣는 것보다 빼고 보고하는 편이 낫다.

결과로 논문마다 {제목, 선택한 DOI, venue, 연도, 상태}를 갖는다. 상태는 `published` / `preprint-only` / `no-doi` / `unresolved` 중 하나다.

## 3. SciSpace 비교표

SciSpace 표는 SciSpace 검색이 돌려준 `id`로만 만들 수 있어서, 논문을 SciSpace에서 다시 찾아야 한다.

1. 질문 그대로 `search`를 한 번 한다(`limit:50` 토큰 추가). 결과를 제목으로 대조한다. 결과가 커서 파일로 저장되면 Grep으로 `"id":"[^"]+","title":"[^"]+"`만 뽑는다.
2. 못 찾은 논문만 제목을 query로 개별 검색한다(`limit:5`). 제목이 흔한 말이면 저널명·저자와 `year:연도` 토큰을 붙인다. 그래도 같은 논문이 안 나오면 표에서 뺀다.
3. 제목이 일치하는 논문만 표에 넣는다. 비슷한 다른 논문으로 채우지 않는다. 같은 논문이 `Journal Article`과 `Repository` 사본으로 따로 있으면 `Journal Article`을 고른다.
4. 열을 정한다. 열은 5개, 추출은 30편까지다. 30편이 넘으면 Consensus 순위 상위 30편만 넣고 그 사실을 보고한다.
   - 임상·사회과학 질문: preset `population_sample`, `methods_used`, `results`, `limitations`, `conclusions`. 이 경우 `extract_data` 없이 바로 `show_table`에 넣어도 된다.
   - 재료·물리·화학 질문: preset이 잘 안 맞는다. `extract_data`의 `custom_fields`로 질문에 맞는 열을 만든다(예: 시료·제조 방법, 측정 기법, 얻은 정보). 열 이름은 한국어로 써도 되지만 값은 영어로 나온다.
5. `show_table`을 한 번 호출한다: `paper_ids`, `query`, `columns`(preset 키 또는 `extract_data`가 돌려준 열 id).
6. 추출은 SciSpace가 가진 본문 범위에서만 된다. 초록만 있는 논문은 세부 항목이 "명시되지 않음"으로 나온다. 그런 칸이 많으면 보고에 밝힌다.

표는 사용자에게 보이므로 답변에 내용을 반복하지 않는다.

## 4. Zotero 저장

`published`와 `preprint-only` 논문의 DOI를 아래 스크립트의 목록에 넣어 Bash로 실행한다. 서지정보는 doi.org가 준 것을 그대로 쓴다. 직접 옮겨 적으면 저자명·쪽수가 틀리기 쉽다.

```bash
set -o pipefail
Z=http://127.0.0.1:23119
COLL=""            # 분류명(Zotero 컬렉션 이름). 없으면 빈 문자열
TAGS=("q:슬러그")   # 사용자가 준 태그는 뒤에 더한다. 예: TAGS=("q:슬러그" "MXene")
PRE=' '   # preprint-only인 DOI를 앞뒤 공백과 함께 나열. 예: ' 10.48550/arxiv.1706.03762 '
# shortcut: 큰따옴표·역슬래시가 든 분류명은 못 찾는다. 그런 이름이 필요해지면 JSON 파서로 바꾼다.
sel()  { curl -s -m 5 -X POST -H "Content-Type: application/json" -d '{}' "$Z/connector/getSelectedCollection"; }
cid()  { sel | grep -o '{"id":"C[0-9]*","name":"[^"]*"' | grep -F "\"name\":\"$COLL\"" | head -1 | grep -o 'C[0-9]*' | head -1; }
cur()  { r="$(sel | sed 's/"targets".*//')"; c="$(printf '%s' "$r" | grep -o '"id":[0-9][0-9]*' | cut -d: -f2)"   # 지금 선택된 위치
         [ -n "$c" ] && echo "C$c" || echo "L$(printf '%s' "$r" | grep -o '"libraryID":[0-9][0-9]*' | cut -d: -f2)"; }
ckey() { curl -s "$Z/api/users/0/collections" | tr -d '\n' | grep -o '"key": "[A-Z0-9]*",[^{}]*"name": "[^"]*"' | grep -F "\"name\": \"$COLL\"" | head -1 | cut -d'"' -f4; }
OUT="$(mktemp)"; PP="$(mktemp)"
for doi in '10.1093/qje/qjae044' '10.1126/science.adh2586'; do
  if [ -n "$(curl -s -G "$Z/api/users/0/items" --data-urlencode "q=$doi" -d qmode=everything -d format=keys)" ]; then
    echo "DUP  $doi"; continue
  fi
  case "$PRE" in
    *" $doi "*)   # 프리프린트: Zotero의 RIS 가져오기에는 "사전출판" 유형이 없어서 CSL JSON으로 받고 유형을 article로 덮어쓴다
      j="$(curl -sLf -m 20 -H 'Accept: application/vnd.citationstyles.csl+json' "https://doi.org/$doi" | tr -d '\r\n' | sed 's/[[:space:]]*$//')"
      repo="$(printf '%s' "$j" | grep -o '"institution":\[{"name":"[^"]*"' | head -1 | cut -d'"' -f6)"   # 서버 이름(bioRxiv, Research Square 등)
      case "$doi" in 10.2139/*) repo=SSRN ;; 10.26434/*) repo=ChemRxiv ;; 10.20944/*) repo=Preprints.org ;; esac   # 기록에 서버 이름이 없는 곳
      case "$j" in
        '{'*'}')   # 같은 키를 끝에 다시 쓰면 뒤의 값이 쓰인다: 유형은 article(사전출판), 저장소는 서버 이름
          j="${j%?},\"type\":\"article\""; [ -n "$repo" ] && j="$j,\"publisher\":\"$repo\""
          [ -s "$PP" ] && printf ',' >> "$PP"; printf '%s}' "$j" >> "$PP"; echo "OK   $doi (preprint)" ;;
        *) echo "FAIL $doi" ;;
      esac ;;
    *)
      ris="$(curl -sLf -m 20 -H 'Accept: application/x-research-info-systems' "https://doi.org/$doi")"
      case "$ris" in
        TY*) printf '%s\n\n' "$ris" >> "$OUT"; echo "OK   $doi" ;;
        *)   echo "FAIL $doi" ;;
      esac ;;
  esac
done
# 직접 쓴 레코드가 있으면 여기서 덧붙인다: cat >> "$OUT" <<'EOF' ... EOF
[ -s "$OUT" ] || [ -s "$PP" ] || { echo "새로 저장할 항목 없음"; exit 0; }
if [ -n "$COLL" ] && [ -z "$(cid)" ]; then   # 없는 분류: Zotero가 승인 대화상자를 띄우고 응답을 기다린다
  SID="$(curl -s -D - -o /dev/null "$Z/api/" | tr -d '\r' | awk -F': ' 'tolower($1)=="zotero-server-id"{print $2}')"
  KEY="$(curl -s -m 240 -X POST -H "Content-Type: application/json" -H "Zotero-Server-ID: $SID" -d '{"appName":"Claude evidence-pipeline"}' "$Z/api/local/authorize" | grep -o '"key": *"[^"]*"' | cut -d'"' -f4)"
  if [ -n "$KEY" ]; then
    printf '[{"name":"%s"}]' "$COLL" | curl -s -o /dev/null -w "collection HTTP %{http_code}\n" -X POST -H "Content-Type: application/json" -H "Zotero-Server-ID: $SID" -H "Zotero-API-Key: $KEY" --data-binary @- "$Z/api/users/0/collections"
  else
    echo "NOAUTH 분류를 만들지 못함"
  fi
  unset KEY
fi
T="$(cur)"; [ -n "$COLL" ] && { c="$(cid)"; [ -n "$c" ] && T="$c"; }   # 분류가 없거나 못 만들었으면 지금 선택된 위치
CSV="$(IFS=,; echo "${TAGS[*]}")"; SES="ep-$(date +%s)"
save() {   # $1=파일 $2=형식 $3=세션 $4=태그. 태그는 저장한 뒤에 붙인다(파일에 써서 넣은 태그는 "자동 태그"가 된다)
  curl -s -o /dev/null -w "import HTTP %{http_code}\n" -X POST -H "Content-Type: $2" --data-binary @- "$Z/connector/import?session=$3" < "$1"
  printf '{"sessionID":"%s","target":"%s","tags":"%s"}' "$3" "$T" "$4" |
    curl -s -o /dev/null -w "tag/move HTTP %{http_code}\n" -X POST -H "Content-Type: application/json" --data-binary @- "$Z/connector/updateSession"
}
[ -s "$OUT" ] && save "$OUT" application/x-research-info-systems "$SES" "$CSV"
if [ -s "$PP" ]; then
  { printf '['; cat "$PP"; printf ']'; } > "$PP.json"
  save "$PP.json" application/vnd.citationstyles.csl+json "$SES-p" "$CSV,preprint-only"
fi
[ -n "$COLL" ] && K="$(ckey)" && [ -n "$K" ] && echo "분류 $COLL 항목 수: $(curl -s "$Z/api/users/0/collections/$K/items/top?format=keys" | grep -c .)"
echo "태그 ${TAGS[0]} 항목 수: $(curl -s -G "$Z/api/users/0/items" --data-urlencode "tag=${TAGS[0]}" -d format=keys | grep -c .)"
```

- `DUP`은 이미 라이브러리에 있어 건너뛴 것, `FAIL`은 doi.org가 서지 기록을 주지 않은 것이다. import는 201, collection과 tag/move는 200이면 성공이다.
- **분류**: 그 이름의 컬렉션이 있으면 승인 없이 그 안으로 옮긴다. 없으면 스크립트가 Zotero에 쓰기 승인을 요청하고, Zotero 창에 대화상자가 뜬다. 그러니 없는 분류일 때는 실행 **전에** "Zotero 창에서 허용을 눌러 달라"고 한 줄로 알리고, Bash `timeout`을 600000으로 준다(클릭을 최대 4분 기다리고, 그 뒤에 저장할 시간이 남아야 한다).
- 승인으로 받은 키는 컬렉션을 만드는 데 한 번 쓰고 버린다. 파일에 저장하거나 출력하지 않는다. 삭제까지 되는 키이고 같은 PC의 다른 프로그램도 쓸 수 있기 때문이다.
- `NOAUTH`는 사용자가 거부했거나 시간이 지난 것이다. 논문은 지금 선택된 위치에 저장되므로 그대로 보고한다. 시간이 지난 경우 Zotero의 승인 창은 열린 채 남으니 "거부"로 닫아 달라고 알린다.
- `DUP` 논문은 분류에 들어가지 않는다(이미 있는 항목을 옮기려면 승인이 또 필요하다). 보고에 논문별로 적어 사용자가 직접 끌어다 놓게 한다.
- DOI는 작은따옴표로 감싼다. 괄호나 세미콜론이 든 DOI가 있다.
- `preprint-only` 논문의 DOI는 `PRE`에도 넣는다. Zotero에 "사전출판" 유형으로 저장되고 `preprint-only` 태그가 붙어서, 나중에 출판본으로 바꿀 대상을 찾을 수 있다. 저장소 칸에는 서버 이름(arXiv, SSRN, ChemRxiv 등)이 들어간다. 스크립트가 모르는 서버는 등록 기관이 적은 출판사명이 들어가므로, 자주 쓰는 서버면 `case "$doi"` 줄에 DOI 접두사를 더한다.

**직접 써야 하는 예외** (`no-doi`, `FAIL`, 그리고 출판본인데 DOI가 프리프린트 것뿐인 논문): doi.org 기록에는 출판 venue가 없으므로 OpenAlex `get_work`의 정보로 아래 형식의 레코드를 써서 스크립트의 표시된 자리에 덧붙인다. 먼저 제목으로 중복을 확인한다. 결과가 비어 있으면 없는 것이다. 제목은 표준입력으로 넘긴다(Windows에서는 curl 인자에 든 한글이 깨져서 검색 결과가 비어 나온다):

```bash
printf '%s' '제목' | curl -s -G "$Z/api/users/0/items" --data-urlencode q@- -d format=keys
```

```
TY  - JOUR
AU  - Brynjolfsson, Erik
AU  - Li, Danielle
TI  - Generative AI at Work
T2  - The Quarterly Journal of Economics
PY  - 2025
VL  - 140
IS  - 2
SP  - 889
EP  - 942
DO  - 10.1093/qje/qjae044
ER  - 
```

태그와 `-` 사이는 공백 두 칸이다. 저널명은 `T2`에 쓴다(`JO`에 쓰면 "저널 약어" 칸에도 같은 이름이 들어간다). 학회 논문은 `TY  - CONF`로 쓰고 `T2` 대신 `C3`에 논문집 이름을 넣는다(CONF에서 `T2`는 논문집이 아니라 "학회명" 칸으로 들어간다). 한글 이름도 `AU  - 성, 이름`처럼 쉼표로 나눈다. 모르는 필드는 줄을 지운다. 태그는 스크립트가 붙이므로 `KW` 줄은 쓰지 않는다. DOI가 없는 프리프린트는 `TY  - MANSCPT`로 쓰고 `KW  - preprint-only` 줄을 넣는다(RIS에는 "사전출판" 유형이 없어 "원고"로 들어간다).

## 5. 보고

이 순서로 짧게 쓴다.

1. **질문에 대한 답**: Consensus 결과를 근거로 요약하고, 주장마다 `[1]`, `[2]`처럼 번호로 인용한다.
2. **처리 결과** 한 줄: 수집 N편 · 출판본 N · 프리프린트만 N · 미확인 N · 표 N편 · Zotero 신규 N · 중복 N · 실패 N. 분류명이 있으면 어느 컬렉션에 몇 편 들어갔는지도 적는다.
3. **빠진 것**: 표나 Zotero에 못 들어간 논문과 이유를 논문별로. 중복이라 분류에 못 들어간 논문도 여기에 적는다. 없으면 생략한다.
4. **참고문헌**: 인용한 논문을 번호순으로, 제목에 Consensus가 준 URL을 그대로 건다. 저자, 연도, 저널을 함께 적는다.
5. Consensus 안내 문구가 있었다면 맨 끝에 그대로.
