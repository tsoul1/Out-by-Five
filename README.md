# Out by Five (종로 야행)

설치 없이 브라우저에서 실행되는 쿼터뷰 복셀 좀비 생존 익스트랙션 데모입니다. 밤에 물자를 챙겨 새벽 다섯 시 전에 탈출하고, 낮에는 숙소를 꾸립니다.

## 실행

`index.html`을 브라우저로 엽니다. Three.js와 글꼴을 인터넷에서 받으므로 연결이 필요합니다. PC에서 키보드와 마우스로 하는 것이 가장 좋습니다.

## 조작

| 키 | 동작 |
| --- | --- |
| WASD | 이동 |
| 마우스, 왼쪽 클릭 | 조준, 공격 |
| 스페이스 | 밀치기 |
| Shift / C | 달리기 / 숙이기 |
| E | 조사, 문, 탈출 요청 |
| F / Tab / M | 손전등 / 가방 / 지도 |
| 1, 2, 3, 4 | 치료, 음식, 무기 바꾸기, 던지기 |
| Esc | 메뉴 |

## 코드 안내

모든 코드는 `index.html` 하나에 있고, 구역마다 번호가 붙어 있습니다.

- 난이도: `ZT`(감염자), `ITEMS`(무기, 물품), `TABLE`(전리품 확률), `startRaid`(감염자 수, 한 판 길이)
- 지도: `BLD`(건물), `GATES`(탈출구), `FURN`(가구)
- 외형: `CHAR`(캐릭터), `HAT`(모자), `IV`(물건과 무기)
- 화면: `PXS`(픽셀 크기), `present`(외곽선 후처리)
- 저장: 브라우저 localStorage의 `jongno-yahaeng-v1`

## 외부 자료

- [Three.js](https://threejs.org) 0.180.0 (MIT)
- [Galmuri](https://github.com/quiple/galmuri) 2.40.3 (OFL 1.1)
- Noto Sans KR (OFL 1.1)
