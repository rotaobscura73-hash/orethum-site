# ORETHUM — 오레툼 스튜디오 공식 홈페이지

**ORETHUM(오레툼 스튜디오)** 의 공식 홈페이지 정적 사이트입니다. GitHub Pages로 바로 서빙되는 단일 페이지(`index.html`)와 이미지 7장으로 이루어져 있습니다.

- 배포 주소: https://rotaobscura73-hash.github.io/orethum-site/
- 연락처: studio.orethum@gmail.com
- 위치: 제주, 대한민국

> 완벽한 정답이 아니라, 16세기 지도에 ‘아마도(fortè)’ 하고 남은 흔적에서 시작된 스튜디오.

이름은 아브라함 오르텔리우스가 1584년 지도 《Siciliae Veteris Typus》의 B2 사분면에 `Eleutherus flu. Ore:thum Vibij fortè` 라고 새긴 고대 강 이름에서 왔습니다. 오르텔리우스는 “엘레우테루스 강이 어쩌면(`fortè`) 비비우스가 말하는 Orethum일지도”라고 확신 없이 적었지만, 이름은 400년 넘게 지도 위에 남았습니다.

## 구성

```
.
├── index.html      # 홈페이지 (C안 하이브리드 — 인라인 CSS·소형 스크립트, 외부 요청 0)
├── assets/         # 페이지가 실제로 참조하는 경량 웹용 이미지 7장
├── .nojekyll       # GitHub Pages에서 Jekyll 처리 없이 그대로 서빙
└── README.md
```

### 페이지 구조 (C안 · 하이브리드)

1. **Hero (다크 아틀라스)** — 딥 차콜(`#0F1110`) 위에 1584년 오르텔리우스 지도 원판, 황동 골드(`#C7A252`) `ORETHUM` 워드마크
2. **Seam** — 황동 골드 1px 헤어라인 경계
3. **본문 (양피지 에디토리얼)** — 크림 양피지(`#F3EDE0`) 바탕, 딥 잉크(`#1B1A17`) 활자
   - Chapter I `Origin` — 지도에 남은 ‘아마도’ · 연표(4–5세기→2015) · `fortè` 확대 도판
   - Chapter II `The Bridge` — 물길이 사라진 돌다리 (Ponte dell’Ammiraglio, Palermo)
   - Chapter III `Manifesto` — fortè · 섬 · 변화의 고고학
   - Chapter IV `Works` — 게임 4종 · 에세이 · 디지털 도안
   - Chapter V `Labels & Ventures` — 빛살문 · RO · LO · 차꾸 · 《치수 너머의 방》
4. **Colophon (다크)** — 스크롤 시 헤더가 다크 → 양피지 → 다크로 자동 전환, 외곽선 골드 `ORETHUM` 워드마크와 크레딧

### 원칙

- **외부 요청 0** — CDN·웹폰트·트래커 없음. CSS·스크립트·파비콘 모두 `index.html` 안에 인라인, 시스템 폰트, 이미지는 상대경로 `assets/…`
- **정적 파일만** — 빌드 도구 없음. `index.html`을 고쳐 커밋·푸시하면 그대로 반영됩니다.

## 배포 / 수정

GitHub Pages가 `main` 브랜치 루트를 그대로 서빙합니다. 페이지를 고치려면 `index.html`을 편집해 `main`에 커밋·푸시하면 1분 안팎으로 반영됩니다.

```bash
git add -A && git commit -m "홈페이지 수정" && git push
```

로컬 미리보기:

```bash
python3 -m http.server 8000
# http://localhost:8000/
```

## 크레딧 & 라이선스

| 파일 | 출처 | 라이선스 |
|---|---|---|
| `assets/ortelius_map_plate_2400.jpg` | Abraham Ortelius, 《Siciliae Veteris Typus》, 1584, *Parergon* — BNU Strasbourg / BnF Gallica, [ark:/12148/btv1b101014392](https://gallica.bnf.fr/ark:/12148/btv1b101014392). 원 스캔에서 판각 테두리를 크롭·축소 | **Public domain** |
| `assets/ortelius_B2_eleutherus_orethum_detail.jpg` | 위 지도의 B2 사분면(팔레르모 부근 `fortè` 각인) 확대 | **Public domain** |
| `assets/ortelius_forte_zoom.jpg` | 위 지도 원 스캔에서 `fortè` 주변을 크롭·확대 | **Public domain** |
| `assets/ponte_1600.jpg` | **Photo: Matthias Süßen, CC BY-SA 4.0**, via Wikimedia Commons — [File:Ponte dell'Ammiraglio (Palermo)-msu-0649.jpg](https://commons.wikimedia.org/wiki/File:Ponte_dell%27Ammiraglio_(Palermo)-msu-0649.jpg). 원본을 축소하고 색조를 조정한 파생물 | **[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)** |
| `assets/key_nameless36.jpg` | 《삼국지: 이름 없는 자의 36년》 키비주얼 — ORETHUM 자체 제작 | © ORETHUM |
| `assets/key_danta_v4_salaryman.jpg` | 《천하제일 단타대회》 키비주얼 — ORETHUM 자체 제작 | © ORETHUM |
| `assets/key_hackberry_v2.jpg` | 《팽나무의 기록》 키비주얼 — ORETHUM 자체 제작 | © ORETHUM |

- 지도 표기: *Abraham Ortelius, Siciliae Veteris Typus, 1584 (BNU Strasbourg / BnF Gallica, ark:/12148/btv1b101014392). Public domain.*
- 다리 사진 표기(페이지 내 Plate III 및 하단 크레딧에 표기됨): *Photo: Matthias Süßen, CC BY-SA 4.0, via Wikimedia Commons (색조 조정).*
- `assets/ponte_1600.jpg`는 CC BY-SA 4.0 원본 사진의 파생물이므로 같은 라이선스 **CC BY-SA 4.0**을 따릅니다. 재사용 시 저작자(Matthias Süßen)와 라이선스, Wikimedia Commons 출처, 색조 조정 사실을 함께 표기해 주세요.
- 페이지의 글·디자인·코드: © 2026 ORETHUM — 오레툼 스튜디오. 키비주얼과 함께 사전 허락 없이 복제·재배포하지 않습니다.
