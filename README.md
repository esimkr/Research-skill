# evidence-pipeline

연구 질문 하나로 근거 논문을 모아 비교표를 만들고, 출판본 서지를 Zotero에 저장하는 Claude Code 스킬입니다.

## 하는 일

1. Consensus에서 질문에 맞는 논문을 찾습니다.
2. OpenAlex에서 같은 논문의 버전을 모두 찾아 저널에 실린 출판본을 고릅니다. 출판본이 없으면 프리프린트로 표시합니다.
3. SciSpace로 논문별 방법과 결과를 뽑아 표로 보여 줍니다.
4. doi.org에서 받은 서지를 Zotero 데스크탑에 넣고 분류와 태그를 붙입니다.
5. 번호 인용이 붙은 답과 처리 건수를 알려 주고, 빠진 논문은 이유와 함께 적습니다.

## 준비물

- Claude Code(터미널 또는 데스크탑 앱의 Code 탭). 스킬이 로컬 주소로 Zotero에 접속하므로 Zotero와 같은 컴퓨터에서 실행해야 합니다.
- Claude에 연결된 Consensus, OpenAlex, SciSpace 커넥터.
- 실행 중인 Zotero 데스크탑. 설정 → 고급에서 "Allow other applications on this computer to communicate with Zotero"를 켭니다.
- bash와 curl. Windows에서는 Git for Windows에 함께 들어 있습니다.

Windows 11, Zotero 10.0.10에서 시험했습니다. macOS와 Linux에서는 돌려보지 않았습니다.

## 설치

저장소를 내려받습니다.

```bash
git clone https://github.com/esimkr/Research-skill.git
```

내려받은 `Research-skill` 폴더에서 Claude Code를 열면 스킬을 바로 쓸 수 있습니다.

다른 프로젝트에서 쓰려면 `.claude/skills/evidence-pipeline` 폴더를 그 프로젝트의 `.claude/skills/` 아래로 복사합니다. 모든 프로젝트에서 쓰려면 홈 폴더의 `.claude/skills/` 아래에 둡니다.

## 사용법

질문을 그대로 말합니다. 분류와 태그는 필요할 때만 붙입니다.

```text
/evidence-pipeline 메트포르민이 수명을 늘린다는 근거가 있나? 분류는 [메트포르민], 태그 노화, 임상
```

- "분류는 [이름]"이나 "이름 컬렉션에"라고 하면 그 이름의 Zotero 컬렉션에 저장합니다. 말하지 않으면 Zotero에서 지금 선택된 위치에 저장합니다.
- 태그는 "태그 a, b"처럼 말합니다. 태그 안에는 쉼표와 큰따옴표를 쓸 수 없습니다.
- 논문은 기본 10편을 모읍니다. "50편으로"처럼 말하면 늘어납니다. Consensus는 100편마다 검색 1회를 차감하므로 100편을 넘기면 횟수를 더 씁니다.

`/evidence-pipeline`을 붙이지 않아도 "근거 찾아줘"나 "선행연구 정리" 같은 요청이면 스킬이 실행됩니다.

## Zotero에 저장되는 것

- 저널에 실린 출판본의 서지가 들어갑니다. 저자, 저널, 권호, 쪽수는 doi.org가 준 기록 그대로입니다.
- 질문마다 `q:`로 시작하는 태그가 붙습니다. 이 태그로 그 질문의 논문만 모아 볼 수 있습니다.
- 출판본이 없는 논문은 "사전출판" 유형으로 저장되고 `preprint-only` 태그가 붙습니다.
- 이미 라이브러리에 있는 DOI는 건너뜁니다.

## Zotero의 승인 창

분류로 준 이름의 컬렉션이 없을 때만 Zotero가 승인 창을 띄웁니다.

- 허용(Allow)을 누르면 컬렉션을 만듭니다. 받은 권한은 한 번 쓰고 버립니다.
- 항상 허용(Always Allow)도 컬렉션을 만들지만 권한이 계속 남습니다. 되돌리려면 설정 → 고급에서 "Clear Write Authorizations"를 누릅니다.
- 거부(Deny)를 누르거나 4분 동안 응답하지 않으면 컬렉션을 만들지 않고, 논문은 선택돼 있던 위치에 저장합니다.

## 한계

- 이미 라이브러리에 있던 논문은 새 분류에 들어가지 않습니다. 보고에 적힌 논문을 직접 끌어다 놓아야 합니다.
- 비교표에는 30편까지 들어가고, SciSpace에서 찾지 못한 논문은 빠집니다.
- 큰따옴표나 역슬래시가 든 분류명은 찾지 못합니다.
- 프리프린트의 저장소 칸에는 서버 이름(arXiv, bioRxiv, SSRN, ChemRxiv, Preprints.org 등)이 들어갑니다. 스킬이 모르는 서버는 운영 기관 이름이 들어갑니다. 예를 들어 PsyArXiv 논문은 "Center for Open Science"로 저장됩니다.
- 영어 제목으로만 등록된 한글 논문은 영어 제목으로 저장됩니다.
- DOI가 없는 논문은 Claude가 OpenAlex 정보로 서지를 직접 씁니다. 저장된 내용을 한 번 확인하세요.

## 라이선스

MIT. 전문은 [LICENSE](LICENSE)에 있습니다.
