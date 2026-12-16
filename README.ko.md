<div align="center">

# XXD Panel 442｜동심원 소상

**사진 속 주체를 무광의 작은 상으로 줄여 옅은 따뜻한 회색 위 흑백 동심원 한가운데 세웁니다.**

<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 442 · 01 · 홀로 걷는 복도"><br><sub>01 · 홀로 걷는 복도</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 442 · 02 · 사막의 붉은 드레스"><br><sub>02 · 사막의 붉은 드레스</sub></td>
  </tr>
</table>

<p align="center"><sub>위는 원본 사진, 아래는 이 스타일로 다시 그린 모습입니다.</sub></p>

## 무엇인가요

Claude Code, Codex 같은 AI 에이전트용 Skill입니다. 사진 한 장을 주면 Panel 442의 원본 프롬프트대로 완성된 PNG를 그립니다.

- **어떤 그림이 되나요:** 위쪽은 원래 사진 그대로라서 주체와 바닥과 현장의 빛이 남고, 여기에는 글자를 넣지 않습니다. 아래쪽은 옅고 따뜻한 회색의 이음 없는 바탕 위에 주체를 무광 단색의 점토 소상으로 줄이고, 바닥은 원근으로 납작해진 흑백 동심원이 되며, 硬い 가장자리의 평칠과 발밑의 거울 반영이 시선을 발밑으로 모으고, 바탕은 밝고 중간 톤이며 숯처럼 어두운 덩어리만 얹혀 채도가 아주 낮고 고요하고 냉정합니다. 소상은 중심축 아래쪽의 작은 점일 뿐이고, 좌우와 아래로는 고리 평면만 밖으로 나가며, 나머지 변은 고른 여백이고, 위쪽 빈칸이 그림보다 분명히 많으며, 빈칸에는 장식을 더하지 않습니다. 제목은 위쪽 중앙에 두고 획의 굵기가 극굵음에서 극가늘기로 바뀌며, 사진 속 구체적인 물건이나 장소의 이름을 취하고, 그 아래 균등 정렬의 전시 라벨 짧은 주가 벽 라벨의 글자처럼 이어지며, 감상을 쓰지 않고, 언어는 가리지 않으며, 중국어를 쓸 때는 간체로 씁니다.
- **키워드:** 무광 단색 점토 소상 · 흑백 동심원 평면 · 옅은 따뜻한 회색의 이음 없는 바탕 · 발밑 거울 반영 · 극굵음에서 극가늘기로 가는 짧은 제목
- **만들 수 있는 것:** 위아래 비교(위 사진, 아래 디자인), 좌우 비교, 디자인만, 또는 휴대폰·태블릿·PC·워치 배경화면 세트. 여러 개를 함께 고를 수 있고 비율과 픽셀도 자유입니다.
- **이런 것은 아닙니다:** 필터도 템플릿도 아닙니다. 매번 사진에서 새로 그리며, 사진 한 장이 하나의 독립된 작업입니다.

## 세 단계로 시작하기

**1. 설치.** Claude Code, Codex 등 Skills를 지원하는 에이전트에서 쓸 수 있습니다:

```bash
npx skills add https://github.com/nevertoday/xxd-panel-442 --skill xxd-panel-442
```

설치 후 에이전트 세션을 다시 시작하세요. 이 저장소를 `git clone`한 뒤 `~/.claude/skills/xxd-panel-442` 또는 `~/.codex/skills/xxd-panel-442`에 링크해도 됩니다.

**2. 에이전트가 이미지를 생성할 수 있는지 확인.** 이 Skill에는 자체 이미지 모델이 없고, 에이전트의 이미지 생성(GPT Image 2 권장)을 사용합니다.

- Codex는 내장 이미지 생성이 켜져 있으면 바로 쓸 수 있습니다.
- Claude Code처럼 내장 이미지 생성이 없는 에이전트는 OpenAI 호환 이미지 API가 필요합니다. 5분 정도면 됩니다: [이미지 생성 설정](#이미지-생성-설정).

잘 모르겠다면 그냥 써 보세요. 생성할 수 없으면 작업을 시작하기 전에 Skill이 멈추고 알려 줍니다.

**3. 사진을 보내고 한 문장으로 말하기:**

> xxd-panel-442으로 이 사진을 3:4 위아래 비교 포스터로 만들고 한국어 제목을 붙여 줘.

요청이 충분하면 바로 생성하고, 빠진 것(레이아웃, 비율, 글자)은 보통 한두 가지만 묻습니다. 결과 PNG는 `~/Desktop/xxd/xxd-panel-442/` 아래 새 폴더에 저장됩니다.

## 잘 맞는 사진

**잘 맞아요**

- 윤곽이 분명하고 하나로 설 수 있는 것: 사람, 고양이, 케이크, 의자, 꽃, 나무, 작은 배
- 바닥, 탁자, 트인 땅이 있어 고리 평면이 되는 사진: 빈 방, 호수, 염전, 탁상
- 물건이나 장소 이름으로 제목을 달 수 있는 사진: 흰 고양이, 프로테아, 작은 배

**잘 맞지 않아요**

- 여러 사람, 물건의 줄, 거리 전체(남는 것은 작은 상 하나와 고리 평면입니다)
- 사진의 색, 세부, 풍경 전체를 남기고 싶은 경우
- 빈칸에 장식을 더하거나, 감상을 쓰거나, 위쪽 사진에 글자를 넣고 싶은 경우

## 샘플

아래 이미지는 모두 이 Skill이 사진 한 장으로 만든 완성작입니다. 위아래 비교와 좌우 비교는 서로 다른 사진을 썼습니다.

### 위아래 비교: 위 사진, 아래 디자인

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 442 · 01 · 홀로 걷는 복도"><br><sub>01 · 홀로 걷는 복도</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 442 · 02 · 사막의 붉은 드레스"><br><sub>02 · 사막의 붉은 드레스</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 442 · 03 · 창턱의 회색 고양이"><br><sub>03 · 창턱의 회색 고양이</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 442 · 04 · 눈밭의 여우"><br><sub>04 · 눈밭의 여우</sub></td>
  </tr>
</table>

<details>
<summary>16장 더 보기</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 442 · 05 · 서리 들판의 외로운 나무"><br><sub>05 · 서리 들판의 외로운 나무</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 442 · 06 · 모래 위의 꽃병"><br><sub>06 · 모래 위의 꽃병</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 442 · 07 · 크림 케이크"><br><sub>07 · 크림 케이크</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 442 · 08 · 블랙커피와 받침"><br><sub>08 · 블랙커피와 받침</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 442 · 09 · 빈 방의 나무 의자"><br><sub>09 · 빈 방의 나무 의자</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 442 · 10 · 테니스 라켓과 낡은 트렁크"><br><sub>10 · 테니스 라켓과 낡은 트렁크</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 442 · 11 · 고요한 호수의 쪽배"><br><sub>11 · 고요한 호수의 쪽배</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 442 · 12 · 논가의 자전거"><br><sub>12 · 논가의 자전거</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 442 · 13 · 작은 돌 아치교"><br><sub>13 · 작은 돌 아치교</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 442 · 14 · 비탈의 나무집"><br><sub>14 · 비탈의 나무집</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 442 · 15 · 갈라진 소금벌판"><br><sub>15 · 갈라진 소금벌판</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 442 · 16 · 아침 안개의 호수"><br><sub>16 · 아침 안개의 호수</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 442 · 17 · 비 갠 판석길"><br><sub>17 · 비 갠 판석길</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 442 · 18 · 창의 서리꽃"><br><sub>18 · 창의 서리꽃</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 442 · 19 · 나무 탁자의 도기 주전자"><br><sub>19 · 나무 탁자의 도기 주전자</sub></td>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 442 · 20 · 호숫가 텐트"><br><sub>20 · 호숫가 텐트</sub></td>
  </tr>
</table>

</details>

### 좌우 비교: 왼쪽 사진, 오른쪽 디자인

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 442 · 21 · 옆으로 누운 흰 고양이"><br><sub>21 · 옆으로 누운 흰 고양이</sub></td>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 442 · 22 · 망토 입은 뒷모습"><br><sub>22 · 망토 입은 뒷모습</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 442 · 23 · 손 든 여행자"><br><sub>23 · 손 든 여행자</sub></td>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 442 · 24 · 외줄기 장미"><br><sub>24 · 외줄기 장미</sub></td>
  </tr>
</table>

<details>
<summary>15장 더 보기</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 442 · 25 · 도병에 꽂힌 마른 가지"><br><sub>25 · 도병에 꽂힌 마른 가지</sub></td>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 442 · 26 · 레몬 단면"><br><sub>26 · 레몬 단면</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 442 · 27 · 우유 한 잔"><br><sub>27 · 우유 한 잔</sub></td>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 442 · 28 · 외로운 나무 걸상"><br><sub>28 · 외로운 나무 걸상</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 442 · 29 · 구리 주전자 정물"><br><sub>29 · 구리 주전자 정물</sub></td>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 442 · 30 · 낡은 오토바이"><br><sub>30 · 낡은 오토바이</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 442 · 31 · 돌집의 좁은 문"><br><sub>31 · 돌집의 좁은 문</sub></td>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 442 · 32 · 하얀 계단실"><br><sub>32 · 하얀 계단실</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 442 · 33 · 가지 끝의 까마귀"><br><sub>33 · 가지 끝의 까마귀</sub></td>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 442 · 34 · 말뚝 위의 갈매기"><br><sub>34 · 말뚝 위의 갈매기</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-35.png" alt="XXD Panel 442 · 35 · 안개 속의 소나무"><br><sub>35 · 안개 속의 소나무</sub></td>
    <td width="50%"><img src="./assets/examples/sample-36.png" alt="XXD Panel 442 · 36 · 밤 호수의 반영"><br><sub>36 · 밤 호수의 반영</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-37.png" alt="XXD Panel 442 · 37 · 빗속의 검은 우산"><br><sub>37 · 빗속의 검은 우산</sub></td>
    <td width="50%"><img src="./assets/examples/sample-38.png" alt="XXD Panel 442 · 38 · 별밤 아래 나무"><br><sub>38 · 별밤 아래 나무</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-39.png" alt="XXD Panel 442 · 39 · 창가의 바이올린"><br><sub>39 · 창가의 바이올린</sub></td>
  </tr>
</table>

</details>

## 이렇게 말하면 됩니다

파라미터를 외울 필요 없이 그대로 말하세요:

| 원하는 것 | 이렇게 말하기 |
|---|---|
| 위아래 비교 | 3:4 위아래 비교로 만들어 줘 |
| 좌우 비교 | 16:9 좌우 비교, 왼쪽에 사진 |
| 디자인만 | 사진 없이 디자인만, 9:16 세로 |
| 배경화면 세트 | 휴대폰, 태블릿, PC, 워치 배경화면을 통일된 세트로 |
| 여러 비율 | 같은 사진으로 1:1, 3:4, 16:9 한 장씩 |
| 내 글자 그대로 | 제목은 「바람이 지나가는 곳」, 한 글자도 바꾸지 마 |
| 글자 없음 | 글자는 하나도 넣지 마 |
| 글자 언어 | 글자는 일본어로 |
| 폴더 전체 | 이 폴더의 사진을 전부 위아래 비교로 |
| 지난번과 같이 | 지난번 설정 그대로 |

명령줄이 편하다면 파라미터가 위와 일대일로 대응합니다:

```text
/xxd-panel-442 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale ko-KR
/xxd-panel-442 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-442 ./photos --mode left-right --size 16:9 --text prompt --locale en-US
```

전체 파라미터는 [파라미터 목록](#파라미터-목록)에 있습니다.

## 자주 묻는 질문

**원본 사진이 꼭 들어가나요?** 아니요. "디자인만"이나 배경화면을 고르면 화면 전체가 디자인입니다.

**글자는 누가 쓰나요?** 기본적으로 이미지 모델이 사진을 보고 쓰고, 여러분은 언어만 고릅니다. 직접 쓴 글자를 주면 한 글자도 바꾸지 않고, 글자 없이도 만들 수 있습니다. 사실처럼 보이는 정보(지명, 날짜, 숫자)는 여러분이 준 것이나 사진에 보이는 것만 쓰고 지어내지 않습니다.

**마음에 들지 않으면요?** "한 장 더"라고 하세요. 이전 결과를 고치는 대신 원본 사진에서 다시 그리므로 매번 결과가 다릅니다.

**여러 장을 한꺼번에 하면 섞이지 않나요?** 섞이지 않습니다. 사진마다 따로 생성하고 다른 사진의 색, 글자, 구도를 빌리지 않습니다. 설정은 한 번만 묻습니다.

**제 사진은 어디로 가나요?** 에이전트가 쓰는 이미지 모델로만 갑니다. Skill은 다른 곳에 올리지 않고 접속 주소나 키도 표시하지 않습니다.

**다른 Panel과는 어떤 관계인가요?** XXD Panel은 번호마다 스타일이 하나씩인 독립된 모음입니다. 마음에 드는 것만 설치해도 됩니다. 사진에 맞는 스타일을 AI가 추천하게 하거나 여러 개를 비교하려면 카탈로그 [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all)을 쓰세요.

## 원본 프롬프트

이 스타일은 샤오샤오둥이 쓴 [원본 프롬프트](references/original-prompt/zh-CN.md)(중국어)만으로 정해집니다. Skill은 여러분이 고른 레이아웃, 크기, 글자 설정을 뒤에 덧붙일 뿐, 요약하거나 번역하거나 고쳐 쓰지 않습니다.

참고 번역(읽기용이며 이미지 생성에는 쓰지 않음): [English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## 이미지 생성 설정

`gpt-image-2`(또는 호환 모델)를 제공하는 OpenAI 호환 API와 그 API 키가 필요합니다. 아래 방법은 별도 설정을 만들어 Codex 자체 설정에는 영향을 주지 않습니다:

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # 또는 호환 엔드포인트
env_key = "XXD_IMAGE_API_KEY"
EOF

# ~/.zshrc 또는 ~/.bashrc에 넣어 에이전트도 읽을 수 있게
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=내-키' >> ~/.zshrc
```

터미널과 에이전트를 다시 연 뒤, 이 Skill 폴더에서 한 번 확인하세요:

```bash
python3 scripts/configured_imagegen.py probe
```

`"ok":true`가 나오면 성공입니다. 사용 가능 여부만 보여 주고 주소나 키는 출력하지 않습니다. Codex가 이미 호환 API로 이미지를 만들고 있다면 이 단계는 필요 없습니다.

## 파라미터 목록

| 파라미터 | 값 |
|---|---|
| `--mode` | `top-bottom` 위아래 비교 · `left-right` 좌우 비교 · `design-only` 디자인만 · `wallpaper-pack` 4종 배경화면; 여러 개 선택 가능 |
| `--size` | `auto` 추천 · `source` 사진 비율 · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · 정확한 픽셀(예 `2160x3840`); 여러 개 선택 가능 |
| `--text` | `prompt` 사진을 보고 작성 · `exact` 내 글자 그대로(`--copy "…"`와 함께) · `none` 글자 없음 |
| `--locale` | 글자 언어. 예: `zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` 통일된 세트 · `independent` 네 장 각각 독립 |
| `--wallpaper-size` | 기기별 픽셀. 예: `phone=1440x3200,desktop=3840x2160` |
| `--out` | 출력 루트 변경(기본 `~/Desktop/xxd/xxd-panel-442/`) |
| `--prefs` | `last` 지난번 그대로 · `edit` 지난번에서 수정 · `new` 새로 고르기 · `off` 이번엔 기억 안 함 · `clear` 기록 삭제 |

- 값이 모두 있으면 묻지 않고, 빠진 것만 묻습니다. `photo.jpg` 대신 폴더를 주면 일괄 처리합니다.
- 조합은 한 장씩 생성합니다. 모드 2개 × 크기 3개 = 6장이며, 잘라 낸 것이 아니라 캔버스마다 구도를 새로 잡습니다.
- 비교 이미지는 정확히 50:50입니다. 보통 모델은 디자인 쪽만 그리고 스크립트가 원본 사진을 그대로 옆에 붙이므로, 경계는 가운데이고 사진은 바뀌지 않습니다.
- 파일 이름은 `source-001-street-top-bottom-3x4-1152x1536.png` 형식이며 모두 작업 폴더 하나에 평평하게 저장됩니다.
- 레이아웃, 크기, 글자 방식과 언어만 기억하고 사진, 문구, 키는 저장하지 않습니다.

<!-- xxd-readme-ads:start -->
## XXD 소개

XXD는 Xiaoxiaodong 브랜드 이름의 약자입니다. 이 프로젝트는 [@xiaoxiaodong01](https://x.com/xiaoxiaodong01)이 만들고 관리합니다.

## Xiaoxiaodong 멀티플랫폼 멤버십 · CNY 699/년

> **광고 안내:** 아래 QR 코드와 멤버십·유료 서비스 링크는 XXD의 홍보 정보입니다. 스캔이나 구매는 선택 사항이며 이 프로젝트 이용에는 영향을 주지 않습니다.

연간 멤버십 하나로 **Knowledge Planet + XXD 회원 프롬프트 라이브러리 + 모든 General Skills 멤버십**을 함께 이용할 수 있습니다. 각각 따로 구매할 필요가 없습니다.

<!-- xxd-panel-command-system:start -->

### Skills가 함께 작동하는 방식

| 등급 | 포함 내용 | 역할 |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | 사용 가능한 번호형 Skills를 찾고, 이미지·주제·용도에 맞춰 추천하며, 여러 스타일과 일괄 작업을 정리합니다. |
| **Soldier** | `xxd-panel-NNN` | 각 번호가 고유한 원본 프롬프트와 미학에 따라 General이 배정한 구체적인 작업을 완성합니다. |

<!-- xxd-panel-command-system:end -->

### 회원 혜택

1. **WeChat 일대일 AI 학습·프로젝트 상담**
   아래 QR 코드로 Xiaoxiaodong의 WeChat을 추가해 AI 학습, 도구, 실제 프로젝트를 일대일로 상담하고 실용적인 답변과 안내를 받을 수 있습니다. 대표적인 질문은 회원 자료로 정리됩니다.
2. **계속 업데이트되는 회원 프롬프트 라이브러리**
   [XXD 회원 프롬프트 라이브러리](https://vip.xiaoxiaodong.ai/)에는 현재 약 14만 개의 프롬프트가 있으며, 계속 정리하고 확장합니다.
3. **모든 General Skills와 사용 지원**
   하나의 멤버십으로 모든 General Skills를 이용하고, 사용 중 도움이 필요할 때 안내와 Q&A를 받을 수 있습니다.
4. **필요성이 높은 요청을 우선 검토**
   회원이 제안한 수요가 높고 꼭 필요한 프롬프트와 Skills는 우선 검토하고 개발합니다.

### 가입 방법

- [회원 웹사이트에서 직접 가입](https://vip.xiaoxiaodong.ai/)할 수 있습니다.
- 또는 아래 QR 코드로 Xiaoxiaodong의 WeChat을 추가해 일대일 가입 지원을 받을 수 있습니다.

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="Xiaoxiaodong 연락처" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## 라이선스

**비상업적 이용은 무료이며, 상업적 이용은 별도 허가가 필요합니다.** 이 프로젝트(Skill, 원본 프롬프트, 스크립트, 문서)는 [PolyForm Noncommercial 1.0.0](LICENSE)을 따릅니다. 소스는 공개되어 있지만 OSI가 정의한 오픈 소스는 아닙니다.

- **무료:** 개인 학습과 취미 창작, 내 사진으로 만든 이미지를 보관하거나 개인 계정에 공유하는 것(광고, 협찬, 상품 홍보 제외), LICENSE를 함께 제공하는 비상업적 수정과 재배포.
- **개인의 상업적 이용은 허가 필요:** 의뢰받은 유료 작업, 광고·상품 홍보 콘텐츠, 소량 굿즈 판매, 유료 강의나 커뮤니티. 대체로 협의할 수 있으며 작성자의 서면 확인을 기준으로 합니다.
- **기관 이용은 계약 필수:** 회사, 스튜디오, MCN, 브랜드 등의 모든 상업적 이용(내부 이용 포함)과 앱, 웹사이트, SaaS, API로의 통합.
- **허가하지 않음:** Skill, 프롬프트, 샘플의 재판매, 이름 변경, 재포장 배포.
- Xiaoxiaodong 멤버십에는 상업 라이선스가 포함되지 않습니다. 샘플의 원본 사진은 각 촬영자에게 권리가 있으며 효과를 보여 주기 위해서만 싣습니다.

신청하려면 Xiaoxiaodong의 WeChat을 추가하고 "상업 라이선스"라고 적어 주세요. 전체 조건과 QR 코드는 [상업 라이선스 안내](COMMERCIAL.md)(중국어·영어)에 있습니다.
