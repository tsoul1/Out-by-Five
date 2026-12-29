# Out by Five (종로 야행)

설치 없이 브라우저에서 실행되는 쿼터뷰 좀비 생존 익스트랙션 데모입니다. 2D 도트 캐릭터와 3D 거리를 섞은 HD-2D 그래픽입니다. 밤에 물자를 챙겨 새벽 다섯 시 전에 탈출하고, 낮에는 숙소를 꾸립니다.

[![HD-2D 버전 플레이 화면](media/demo.webp)](media/demo.mp4)

위 미리보기를 누르면 [전체 시연 영상](media/demo.mp4)(1분 54초, 소리 있음)이 열립니다.

## 실행

`index.html`을 브라우저로 엽니다. Three.js와 글꼴을 인터넷에서 받으므로 연결이 필요합니다. PC에서 키보드와 마우스로 하는 것이 가장 좋습니다.

- `index.html`: HD-2D 버전 (최신)
- `voxel/index.html`: 이전 복셀 버전. 규칙은 같고 그래픽과 카메라 방향이 다릅니다.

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

버전마다 모든 코드가 `index.html` 하나에 있고, 구역마다 번호가 붙어 있습니다.

- 난이도: `ZT`(감염자), `ITEMS`(무기, 물품), `TABLE`(전리품 확률), `startRaid`(감염자 수, 한 판 길이)
- 지도: `BLD`(건물), `GATES`(탈출구), `FURN`(가구)
- 외형: `LOOK`(도트 캐릭터 옷과 색), `drawChar`(상체), `drawLeg`(다리와 걸음), `GAIT`(보폭)
- 화면: `present`(빛 번짐, 흐림, 젖은 도로 반사), `CAM`(카메라 방향)
- 저장: 브라우저 localStorage의 `jongno-yahaeng-hd2d-v1` (복셀 버전은 `jongno-yahaeng-v1`)
- 복셀 버전의 외형: `CHAR`, `HAT`, `IV`, 픽셀 크기는 `PXS`

## 외부 자료

- [Three.js](https://threejs.org) 0.180.0 (MIT)
- Song Myung, Gowun Batang, Black Han Sans, Noto Sans KR (OFL 1.1)
- [Galmuri](https://github.com/quiple/galmuri) 2.40.3 (OFL 1.1, 복셀 버전)
