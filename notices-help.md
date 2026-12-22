# 쫀득차트 원격 공지 고치는 법

`notices.json` 파일만 고치면 **앱 업데이트 없이** 공지가 바로 바뀌어요.
사용자가 앱을 열면 새 공지를 받아 와요 (저장 후 1~2분 뒤부터).

## 고치는 순서 (폰·컴퓨터 둘 다 됨)
1. https://github.com/dopamin589/chewychart/blob/main/notices.json 열기
2. 오른쪽 위 연필(✏️) 버튼 누르기
3. `"notices": [ ]` 대괄호 안에 공지를 넣기 (아래 보기를 복사해서 글만 바꾸기)
4. 초록색 **Commit changes** 버튼 누르기 → 끝

## 공지 하나 = 이렇게
```json
{
  "id": "jjajang-2027-01-05",
  "title": { "ko": "오늘은 짜장면이 먹고 싶어요" },
  "body": { "ko": "하고 싶은 말" },
  "from": "2027-01-05",
  "until": "2027-01-05"
}
```
공지를 두 개 넣을 땐 `{ ... }, { ... }` 처럼 **쉼표**로 이어요. 마지막 것 뒤에는 쉼표를 쓰지 않아요.

| 칸 | 뜻 | 꼭? |
|---|---|---|
| `id` | 공지 이름표. 공지마다 다르게 (영어·숫자·`-`) | 꼭 |
| `title` | 제목. `{ "ko": "…", "en": "…", "ja": "…", "zh": "…" }` 언어별로. 한국어만 쓰면 모든 언어 화면에 한국어로 나옴 | 꼭 |
| `body` | 내용. 쓰는 법은 제목과 같음. 줄 바꿈은 `\n` | |
| `from` / `until` | 이 날부터 / 이 날까지 보임 (`2027-01-05` 모양). 안 쓰면 계속 보임 | |
| `tag` | 왼쪽 위 딱지: `공지` `이벤트` `예고` `안내` | |
| `art` | 그림 이름 최대 3개 (아래 목록). 없는 이름은 무시됨 | |
| `color` | 그림 칸 배경색 (`#ffe3ec` 모양) | |
| `dark` | 배경이 어두우면 `true` | |
| `langs` | 이 언어 화면에서만: `["ko"]`, `["ja", "zh"]` 등 | |

### 새 도트 그림 넣기
앱에 없는 그림도 점 지도로 적어 보내면 앱이 그려 줘요. (32×32칸, 16색까지, 공지 하나에 3개까지)
```json
"dots": [
  {
    "pixels": [
      "..aa..",
      ".abba.",
      "abbbba"
    ],
    "palette": { "a": "#3b2a4a", "b": "#ffb3c7" }
  }
]
```
한 줄 = 그림 한 줄, 글자 하나 = 한 칸. `.`은 빈칸이에요. `palette`에서 글자마다 색을 정해요.
컴퓨터의 공지 편집기에서는 모눈칸에 마우스로 그리면 이 글이 저절로 만들어져요.

### 앱 안 공지 숨기기
앱에 들어 있는 공지를 내리고 싶으면: `{ "id": "그 공지 id", "hide": true }`

## 쓸 수 있는 그림
- 친구들: `bunny_idle` `bunny_cheer` `bunny_jump` `penguin_idle` `penguin_cheer` `penguin_jump` `santa_wave` `reindeer_stamp` `ufo` `rocket` `bird`
- 먹을 것: `ev_coffee` `ev_sip` `ev_latte` `ev_chickenbox` `ev_drumstick` `ev_cola` `ev_chocobox` `ev_chocobar` `ev_pie` `ev_dango` `ev_tteokguk` `ev_songpyeon` `ev_tangyuan` `ev_zongzi` `ev_mooncake` `ev_kagami`
- 축하·꾸밈: `ev_party` `ev_fireworks` `ev_clap` `ev_blush` `ev_letter` `ev_carnation` `ev_moon` `ev_sakura` `ev_leaves` `balloon_pink` `balloon_mint` `gift` `star` `sparkle`
- 명절: `ev_bow` `ev_kite` `ev_pound` `ev_brush` `ev_scroll` `ev_book` `ev_mugunghwa` `ev_eggbasket` `ev_hatch` `ev_pumpkin` `ev_ghost` `ev_kadomatsu` `ev_mamemaki` `ev_oni` `ev_hina` `ev_koinobori` `ev_tanabata` `ev_chochin` `ev_tsukimi` `ev_liondance` `ev_firecracker` `ev_lanterns` `ev_dragonboat`

## 조심할 것
- 따옴표 `"`, 쉼표 `,`, 괄호를 하나라도 빠뜨리면 파일 전체를 못 읽어요. 그러면 앱은 **지난번에 받아 둔 공지**를 그대로 보여 줘요 (앱이 고장 나지는 않음).
- 저장 전에 https://jsonlint.com 에 붙여 넣어 "Valid JSON"인지 확인하면 안전해요.
- 공지 창 모양 바꾸기는 여기서 못 해요 (앱 업데이트 필요). 움직이는 새 그림도 안 돼요 (멈춘 도트 그림은 위처럼 가능).
