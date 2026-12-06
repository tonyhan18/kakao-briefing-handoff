# 카카오톡 데일리 브리핑 — 작업 인수인계

> 이 문서는 지금까지 자동으로 돌아가던 **"카톡방 수집 → 주제별 리포트 → 카톡 전송 → GitHub push"** 작업을 다른 AI 에이전트가 그대로 이어받아 수행할 수 있도록 정리한 것이다.
>
> 실행 주체: macOS · Hermes cron + AppleScript · 기준일 2026-12-06

---

## 1. 한 줄 정의

매일 밤 23:00, 카카오톡 방들의 대화를 수집해 주제별로 정리한 리포트를 만들고, 그 요약을 다시 카톡방에 전송한 뒤 GitHub에 push한다.

| 도메인 | 주기 | 시각 | 비고 |
|---|---|---|---|
| STOCKS (주식·시장) | 매일 | 23:00 | 방 2개 |
| REALESTATE (부동산) | 매주 금 | 23:00 | 방 2개 |
| DEVELOP (개발) | 매주 금 | 23:50 | 방 2개 |

---

## 2. 실행 환경 (필수)

**반드시 macOS 에서, 카카오톡 앱이 로그인된 상태로 실행해야 한다.**

| 요구사항 | 이유 |
|---|---|
| macOS | 카톡 전송이 AppleScript(UI 자동화)라서 |
| 카카오톡 앱 실행 + 로그인 | `tell application "KakaoTalk"` |
| 시스템 설정 → 개인정보 보호 → **손쉬운 사용(접근성)** 허용 | System Events 키스트로크 |
| 화면 잠금 해제 | 잠금 화면에서는 UI 자동화 실패 |
| Python venv `~/.hermes/scripts/venv` | 의존성 |

> Linux/EC2 에서는 **수집·리포트까지만 가능**하고 카톡 전송은 불가능하다.

---

## 3. 실행 방법

```bash
/Users/mac/.hermes/scripts/venv/bin/python3 /Users/mac/Desktop/DATA/.pipeline/run_domain.py --domain STOCKS --send
```

```bash
/Users/mac/.hermes/scripts/venv/bin/python3 /Users/mac/Desktop/DATA/.pipeline/run_domain.py --domain REALESTATE --days 7 --send
```

```bash
/Users/mac/.hermes/scripts/venv/bin/python3 /Users/mac/Desktop/DATA/.pipeline/run_domain.py --domain DEVELOP --days 7 --send
```

**`--send` 를 빼면 리포트만 만들고 전송하지 않는다.** 테스트는 반드시 이 모드로.

---

## 4. 파이프라인 5단계

```
① 카톡 CSV 흡수      kakao_csv_import.py   사용자가 '대화내용 저장' 누른 파일 자동 편입
② 카톡 UI 수집       kakao_ui_collect.py   방 순회하며 최근 메시지 수집
③ 리포트 생성        build_report.py       주제 분류 → md + 평문 txt
④ 카톡 전송          send_kakao.py         AppleScript 로 방에 붙여넣기
⑤ GitHub push        run_domain.py 내부    리포트 커밋
```

오케스트레이터: `.pipeline/run_domain.py` — **이것만 호출하면 된다.**

### 파일 맵

```
~/Desktop/DATA/
├── .pipeline/
│   ├── run_domain.py        오케스트레이터
│   ├── config.json          도메인·방·주제·경로 설정
│   ├── kakao_csv_import.py  CSV 흡수
│   ├── kakao_ui_collect.py  UI 수집
│   ├── build_report.py      주제 분류 + md/txt 생성
│   ├── send_kakao.py        AppleScript 전송
│   ├── push_kakao_queue.py  수집분을 EC2 invest.db 큐로 전송
│   ├── verify_smoke.py      스모크 테스트
│   └── .kakao_paused        있으면 카톡 수집 중지
├── .raw/<DOMAIN>/<날짜>.json   원본
├── <DOMAIN>/<날짜>.md          최종 리포트
└── <DOMAIN>/<날짜>.txt         전송용 평문
```

---

## 5. 설정은 config.json 하나만

| 키 | 의미 |
|---|---|
| `domains.<DOMAIN>.kakao_rooms` | 수집할 방 목록 |
| `domains.<DOMAIN>.deliver_to` | 전송할 방 목록 |
| `domains.<DOMAIN>.topics` | 주제별 키워드 사전 |
| `domains.<DOMAIN>.youtube` | 유튜브 채널 |
| `domains.<DOMAIN>.telegram_rooms` | 텔레그램 채널 |
| `paths` | raw / reports / kakao_outbox 등 |
| `github` | repo, branch |

**방 이름과 키워드를 코드에 하드코딩하지 마라.** 새 주제는 `topics` 에 키워드 배열만 추가하면 된다.

---

## 6. 리포트 형식

```markdown
# 주식·시장 데일리 브리핑 — 2026-12-05

- 기간: 12/04 23:00 ~ 12/05 23:00
- 생성: 2026-12-05 23:01 KST
- 수집: 33건 → 정리 33건 (잡담/농담 0건 제외)
- 링크: 32건 (내용 확보 3건)

## 목차
1. 반도체·AI (6건)
2. 금리·환율·매크로 (3건)
...

## 반도체·AI
- **12/05** "AI 투자, 인프라 구축서 가치 창출로…에이전틱 AI 주목" [이수의 ETF줌인]
  - 링크: https://www.hankyung.com/article/2026120401056
```

---

## 7. 카톡 전송 방식 (가장 깨지기 쉬운 부분)

```applescript
set the clipboard to (read (POSIX file "/tmp/kakao_msg.txt") as «class utf8»)
tell application "KakaoTalk" to activate
delay 1.0
tell application "System Events"
    tell process "KakaoTalk"
        keystroke "f" using command down   -- 검색
        delay 0.8
        keystroke "<방 이름>"
        delay 1.2
        key code 36                        -- Enter (입장)
        delay 1.5
        keystroke "v" using command down   -- 붙여넣기
        delay 0.8
        key code 36                        -- Enter (전송)
    end tell
end tell
```

| 실패 증상 | 원인 | 조치 |
|---|---|---|
| `osascript timeout` | 접근성 권한 없음 | 시스템 설정에서 허용 |
| 엉뚱한 방에 전송 | 방 이름 부분 일치 | `deliver_to` 를 정확한 이름으로 |
| 전송 안 됨 | 앱 잠김·최소화 | 앱 활성화 후 재시도 |
| 중복 전송 | 파이프라인 2회 실행 | 1일 1회 가드 확인 |

전송 전 `screencapture -x /tmp/.lockcheck.png` 로 화면 잠금 여부를 먼저 확인한다.

---

## 8. 스케줄

| 잡 | 스케줄 | 스크립트 |
|---|---|---|
| STOCKS 데일리 | `0 23 * * *` | `~/.hermes/scripts/data_stocks.sh` |
| REALESTATE 위클리 | `0 23 * * 5` | `data_realestate.sh` |
| DEVELOP 위클리 | `50 23 * * 5` | `data_develop.sh` |

각 스크립트는 `run_domain.py --send` 를 호출하고 **마지막 20줄만 stdout** 으로 내보낸다(전송 결과 확인용).

---

## 9. 일시중지 / 재개

```bash
touch ~/Desktop/DATA/.pipeline/.kakao_paused     # 카톡 수집 중지 (리포트 생성은 계속)
rm ~/Desktop/DATA/.pipeline/.kakao_paused        # 재개
```

---

## 10. 실패 대응 체크리스트

- [ ] `ls -t ~/Desktop/DATA/STOCKS/*.md | head -1` — 오늘 날짜 파일이 있는가
- [ ] `.raw/<오늘>.json` — 수집 0건이 아닌가
- [ ] `osascript -e 'tell application "System Events" to get name of first process'` — 권한 살아있나
- [ ] `pgrep -x KakaoTalk` — 앱이 떠 있나
- [ ] 전송 후 방에 실제로 들어갔는가 (스크린샷)
- [ ] `git -C ~/Desktop/DATA status --short` — push 누락 없는가

**수집이 0건이면 리포트를 보내지 마라.** 빈 브리핑은 방 분위기를 망친다.

---

## 11. 절대 하지 말 것

| 금지 | 이유 |
|---|---|
| 카톡 자격증명·토큰을 코드/로그에 남기기 | 유출 위험 |
| `--send` 검증 없이 스케줄 등록 | 엉뚱한 방 발송 |
| 방 이름 추측 | 동명 방·부분 일치로 오발송 |
| 0건인데 전송 | 빈 메시지 |
| EC2에서 전송 시도 | AppleScript 불가 |

---

## 12. 인수 절차 (새 에이전트가 처음 할 일)

1. `config.json` 을 읽어 도메인·방·주제를 파악한다 (하드코딩 금지)
2. `--send` 없이 1회 실행해 **리포트만** 생성
3. 생성된 md를 사용자에게 보여주고 승인
4. `--send` 로 1회 실행 — 본인 방이나 테스트 방에 먼저
5. 성공 확인 후 23:00 스케줄에 편입

---

## 13. 현재 상태 (2026-12-06 기준)

```
최근 실행   2026-12-05 23:01 KST · 33건 수집
다음 실행   2026-12-06 23:00
리포트      ~/Desktop/DATA/STOCKS/2026-12-05.md
GitHub      tonyhan18/desktop-data (main)
```

---

## 14. 이 작업이 아닌 것

- **투자 자동매매(GMA)** 와 무관하다. 매매는 `~/gma_portfolio` 의 별도 시스템(KIS·바이낸스)이 담당한다.
- 카톡 읽기(수집)와 지정된 방에 쓰기(브리핑 전송)만 한다. 개인 대화방 발신은 하지 않는다.
