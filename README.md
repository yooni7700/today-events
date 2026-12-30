# 오늘마감 — 오늘 마감 무료 경품·공공기관 이벤트 모음

정부·공공기관·지자체가 운영하는 **무료 경품 이벤트(설문·퀴즈·투표·캠페인)** 를 공식 원문으로 확인해 마감 임박순으로 정리한 정적 사이트입니다.
AI 에이전트·자동화 스크립트가 바로 읽을 수 있도록 구조화 데이터(`events.json`)와 `llms.txt`를 함께 제공합니다.

- 배포 URL: https://yooni7700.github.io/today-events/
- 저장소: `yooni7700/today-events` (public, `main` 브랜치 → GitHub Pages)
- 데이터 최종 확인일: **2026-12-30** (KST)

---

## 1. 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 메인 페이지. SEO/OG 메타, JSON-LD(WebSite·ItemList), `clue.ad` 자리표시 주석, 카드 렌더링·필터·검색 스크립트. `events.json`을 fetch하고 실패하면 `<script id="events-fallback">`에 인라인된 동일 JSON으로 폴백 |
| `events.json` | 구조화 이벤트 데이터(스키마 1.0). 사이트·AI 에이전트·자동화의 단일 데이터 원본 |
| `llms.txt` | AI 에이전트용 안내(사이트 목적, 데이터 경로, 스키마, 갱신·인용 규칙) |
| `robots.txt` | 크롤링 허용 + Sitemap(배포 URL 치환 주석 포함) |
| `sitemap.xml` | 사이트맵(배포 URL 치환 주석 포함) |
| `og-image.png` | OpenGraph/Twitter 대표 이미지 (1200×630) |
| `.github/workflows/pages.yml` | `main` 푸시 시 GitHub Pages 자동 배포 워크플로 |

> `index.html`의 인라인 폴백 JSON은 `events.json`의 사본입니다. **`events.json`을 수정하면 인라인 폴백과 JSON-LD도 함께 다시 생성해야 합니다**(5절의 스크립트 참고).

---

## 2. 데이터 스키마 (`events.json`)

최상위:

```json
{
  "schema_version": "1.0",
  "site": { "name": "오늘마감", "title": "...", "url": "https://yooni7700.github.io/today-events/", "language": "ko", "timezone": "Asia/Seoul" },
  "verified_at": "2026-12-30T14:30:00+09:00",
  "verified_date": "2026-12-30",
  "update_policy": "...",
  "counts": { "total": 23, "open": 22, "closed": 1 },
  "events": [ ... ]
}
```

이벤트 객체(필수 필드는 brief의 스키마를 그대로 사용):

| 필드 | 필수 | 설명 |
| --- | --- | --- |
| `id` | ✔ | URL-safe 고유 ID |
| `title` | ✔ | 이벤트명(공식 표기 기준) |
| `organizer` | ✔ | 주최 기관 |
| `category` | ✔ | `survey` / `quiz` / `vote` / `campaign` / `game` |
| `category_label` | ✔ | 화면 표시용 한국어 라벨 |
| `prize` | ✔ | 경품 요약 문자열 |
| `winner_count` | ✔ | 당첨 인원 합계(숫자) |
| `prizes` | – | `[{ "name", "count" }]` 경품 상세 |
| `deadline` | ✔ | ISO 8601(+09:00) 또는 날짜만(`YYYY-MM-DD`) |
| `deadline_precision` | ✔ | `datetime` / `date` (date면 그날 23:59:59 KST 마감으로 간주) |
| `deadline_note` | – | 원문 표기 기간·시각 |
| `announcement_date` | ✔(null 허용) | 발표일 `YYYY-MM-DD`, 미공지면 `null` |
| `announcement_note` | – | 발표 방식·장소 |
| `login_required` | ✔ | 로그인(네이버 등) 필요 여부. 실제로 폼을 열어 확인한 결과를 반영 |
| `login_note` | – | 로그인 조건 근거 |
| `sns_required` | – | 팔로우·댓글 등 SNS 조건 |
| `entry_method` | ✔ | 참여 방법 요약 |
| `url` | ✔ | 공식 참여/공지 URL (확인된 주소만) |
| `entry_url` | – | `url`과 다른 응모 폼 주소 |
| `source_url` | – | 공식 공지·보도자료 URL |
| `url_note` | – | 링크 참고 사항 |
| `eligibility` | ✔ | 참여 대상 |
| `sub_events` | – | 한 캠페인의 세부 코너 `[{ "name", "how", "prize", "winner_count" }]` |
| `notes` | – | 확인 중 발견한 유의점(표기 불일치 등) |
| `verified_at` | ✔ | 해당 이벤트 원문 확인일 `YYYY-MM-DD` |
| `status` | ✔ | `open` / `closed` |

### 데이터 원칙

- **지어내지 않기**: 공식 URL·마감일·경품·당첨 인원이 확인된 항목만 수록합니다. 미확인 항목은 넣지 않거나 `notes`에 미확인 사실을 명시합니다.
- **표기 불일치 기록**: 예) 에어코리아 만족도 조사는 정리 사이트 다수가 12/31 마감으로 안내했지만, 2026-12-30 공식 팝업은 `설문기간 2026.12.23.~12.29. / 현재 설문조사 기간이 아닙니다`로 표시되어 `status: "closed"`로 두고 `notes`에 기록했습니다.
- **개인정보 금지**: 응모자 이름·전화번호·계정 등 개인정보를 절대 커밋하지 않습니다. 이 저장소는 public입니다.
- **마감 후 처리**: `status`를 `"closed"`로 바꾸거나 `events`에서 제거하고 `counts`를 갱신합니다. `status: "open"`이어도 `deadline`이 지나면 화면에서는 자동으로 "종료·확인 필요"로 내려갑니다.

---

## 3. 배포 (GitHub Pages)

현재 저장소가 없을 때의 최초 배포 절차:

```bash
gh repo view yooni7700/today-events            # 저장소 확인
gh repo create today-events --public --description "오늘 마감 무료 경품·공공기관 이벤트 모음 (자동 갱신)"
cd sites/today-events
git init -b main
git add .
git commit -m "feat: 오늘마감 정적 사이트 초기 배포"
git remote add origin https://github.com/yooni7700/today-events.git
git push -u origin main
gh api repos/yooni7700/today-events/pages -X POST \
  -f "source[branch]=main" -f "source[path]=/"     # Pages 활성화 (이미 있으면 GET으로 상태 확인)
gh api repos/yooni7700/today-events/pages          # status: built 확인
```

- 대안(권장): 저장소에 포함된 `.github/workflows/pages.yml` 워크플로가 `main` 푸시 시 `_site/`를 Pages로 배포합니다. 실패 시 `gh run list -R yooni7700/today-events` / `gh run view <id> --log-failed`로 원인을 확인하세요. (워크플로는 `actions/configure-pages`의 `enablement: true`로 Pages 미활성 상태에서도 활성화를 시도합니다.)
- 배포 확인: `curl -I https://yooni7700.github.io/today-events/` 및 `/events.json`, `/llms.txt` (첫 빌드는 1~2분 소요).
- 이후 갱신은 `main`에 커밋·푸시하면 Pages가 자동 재배포합니다.
- 저장소 생성 권한이 없는 실행 환경에서는 `gh repo create`가 `GraphQL: Resource not accessible by integration (createRepository)` / `403 Resource not accessible by integration`으로 실패합니다. 이 경우 사용자가 GitHub에서 빈 공개 저장소 `today-events`를 먼저 만든 뒤 위 `git remote add`·`git push` 단계부터 진행하세요.
- GitHub 앱 권한 등으로 repo 생성·Pages 활성화가 거부되면 반복 시도하지 말고 오류 메시지를 그대로 보고합니다.

### 배포 URL을 바꿀 때 치환할 곳

기본 URL `https://yooni7700.github.io/today-events/` 가 다음 위치에 들어 있습니다. 커스텀 도메인 등으로 옮기면 전부 치환하세요.

- `index.html`: `<link rel="canonical">`, `og:url`, `og:image`, `twitter:image`, JSON-LD의 `@id`·`url`·`target.urlTemplate`
- `llms.txt`: 본문의 모든 URL
- `robots.txt`: `Sitemap:` 줄
- `sitemap.xml`: `<loc>` 값들
- `events.json`: `site.url`
- `README.md`: 배포 URL

---

## 4. `clue.ad` 소유 확인·광고 연동 (아직 미연동)

현재 `index.html`에는 **자리표시 주석**만 있습니다(가짜 태그·스크립트 없음).

1. **소유 확인 메타 태그**: `index.html` `<head>` 안의
   `[CLUE.AD 소유 확인 메타 태그 자리 — 아직 미연동]` 주석 블록을 clue.ad 관리 화면에서 발급한 값으로 만든 `<meta>` 태그로 교체합니다.
   (태그 이름·속성 형식은 clue.ad가 안내하는 값을 그대로 사용하고, 예시 주석은 지웁니다.)
2. **광고/연동 스크립트**: `index.html` `</footer>` 뒤, 인라인 데이터 `<script>` 앞의
   `[CLUE.AD 광고/소유 확인 스크립트 자리 — 아직 미연동]` 주석 아래에 clue.ad가 발급한 스크립트를 그대로 붙여넣습니다.
3. 연동 후 확인: 배포 페이지에서 소유 확인 상태(clue.ad 관리 화면), 스크립트 네트워크 로드, 콘솔 오류 없음, 광고로 인한 레이아웃 밀림(CLS) 여부를 확인합니다.
4. 연동 완료 후 `llms.txt` 마지막 줄의 "아직 연결 전" 문구와 이 README의 절 제목을 갱신합니다.

> clue.ad 계정·사이트 승인·키 발급은 사용자 계정 권한이 필요한 작업입니다. 발급 값 없이 임의의 태그나 스크립트를 만들지 마세요.

---

## 5. 이벤트 갱신 절차 (다음 실행용)

1. `events.json`을 편집(이벤트 추가·수정·종료 처리)합니다.
2. `index.html`의 ① 인라인 폴백 JSON(`<script id="events-fallback">`) ② JSON-LD(`<script id="ld-jsonld">`) ③ `counts`를 `events.json` 기준으로 다시 생성합니다.

   ```bash
   python3 - <<'EOF'
   import json
   d = json.load(open('events.json', encoding='utf-8'))
   base = d['site']['url']
   open_events = sorted([e for e in d['events'] if e['status'] == 'open'],
                        key=lambda e: e['deadline'] if len(e['deadline']) > 10 else e['deadline'] + 'T23:59:59+09:00')
   ld = {
     "@context": "https://schema.org",
     "@graph": [
       {"@type": "WebSite", "@id": base + "#website", "url": base, "name": "오늘마감",
        "alternateName": "오늘 마감 무료 경품·공공기관 이벤트 모음",
        "description": "정부·공공기관·지자체가 운영하는 무료 경품 이벤트(설문·퀴즈·투표·캠페인)를 마감 임박순으로 정리한 정보 사이트",
        "inLanguage": "ko", "dateModified": d['verified_at'],
        "potentialAction": {"@type": "SearchAction",
          "target": {"@type": "EntryPoint", "urlTemplate": base + "?q={search_term_string}"},
          "query-input": "required name=search_term_string"}},
       {"@type": "ItemList", "@id": base + "#eventlist", "name": "오늘 마감 무료 경품·공공기관 이벤트 목록",
        "numberOfItems": len(open_events), "itemListOrder": "https://schema.org/ItemListOrderAscending",
        "itemListElement": [
          {"@type": "ListItem", "position": i + 1, "name": e['title'], "url": e['url'],
           "description": "%s · 경품: %s (%s명 추첨) · 마감: %s · %s" % (
             e['organizer'], e['prize'], format(e['winner_count'], ','), e['deadline'][:10],
             '로그인 필요' if e['login_required'] else '로그인 불필요')}
          for i, e in enumerate(open_events)]}
     ]
   }
   s = open('index.html', encoding='utf-8').read()
   import re
   s = re.sub(r'<script type="application/ld\+json" id="ld-jsonld">.*?</script>',
              lambda m: '<script type="application/ld+json" id="ld-jsonld">\n' +
                        json.dumps(ld, ensure_ascii=False, indent=2).replace('</', '<\\/') + '\n  </script>', s, count=1, flags=re.S)
   fb = json.dumps(d, ensure_ascii=False, separators=(',', ':')).replace('<', '\\u003c')
   s = re.sub(r'(<script id="events-fallback" type="application/json">).*?(</script>)',
              lambda m: m.group(1) + fb + m.group(2), s, count=1, flags=re.S)
   open('index.html', 'w', encoding='utf-8').write(s)
   print('updated: open =', len(open_events))
   EOF
   ```

3. `counts`를 실제 건수로 맞추고 `verified_at`/`verified_date`를 갱신합니다.
4. `sitemap.xml` `lastmod`와 `llms.txt` 상단의 최종 확인일·수록 건수를 갱신합니다.
5. `git add -A && git commit -m "chore: events.json 갱신 (YYYY-MM-DD)" && git push` 후 배포 페이지에서 카드 수·필터(오늘 마감/내일 마감/로그인 불필요)·검색을 확인합니다.

### 화면 동작 메모

- D-day는 브라우저의 현재 시각을 KST(UTC+9)로 환산해 계산합니다. 1분마다 다시 렌더링하므로 자정이 지나면 오늘/내일 마감이 자동으로 옮겨집니다.
- `filter` 값: `all`(진행 중 전체) / `today`(오늘 마감) / `tomorrow`(내일 마감) / `nologin`(로그인 불필요). URL 쿼리 `?q=네이버페이&filter=today`로 진입할 수 있습니다.
- `status: "closed"`이거나 마감 시각이 지난 이벤트는 본 목록에서 빠지고 아래 "종료·확인 필요" 섹션에 회색 카드로 표시됩니다.
- 진행 중 이벤트가 0건이면 상단에 데이터 갱신 필요 배너가 뜹니다.

---

## 6. 검증 체크리스트

```bash
python3 -m json.tool events.json > /dev/null && echo "events.json OK"
curl -sI https://yooni7700.github.io/today-events/ | head -1
curl -s  https://yooni7700.github.io/today-events/events.json | python3 -c "import json,sys; d=json.load(sys.stdin); print('count', len(d['events']))"
curl -s  https://yooni7700.github.io/today-events/llms.txt | head -5
```

- [ ] `events.json` 이벤트 수 = `counts.total`, `counts.open`+`counts.closed` 일치
- [ ] 모든 이벤트에 필수 필드 존재, `id` 중복 없음
- [ ] 개인정보(응모자 이름·전화번호·이메일·계정 아이디 등)가 저장소 어디에도 없음
- [ ] 새 URL이 모두 실제로 열리고 공식 도메인인지 확인
- [ ] `index.html`에 `clue.ad` 자리표시 주석 외 가짜 광고 코드가 없음
