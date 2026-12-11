# gif-output

`kjk-comfyUI`의 `output/` 폴더임. 아래 저장소를 서브모듈로 묶었음.

| 서브모듈 | 내용 |
|---|---|
| [gif-ksc](gif-ksc) | discord/ksc, discord/ham, discord/letter, hd_size/ksc, weflab |
| [gif-pdgs](gif-pdgs) | discord/pdgs, discord/pdgs_dummy, hd_size/pdgs |
| [gif-dr2](gif-dr2) | discord/dr2 |
| [gif-serenb](gif-serenb) | discord/seren_b |
| [gif-etc](gif-etc) | discord/letter_font (letter 폰트 포즈) |

`archive/`, `_compare/`는 이 저장소에 직접 들어 있음. 받을 때는 `git clone --recurse-submodules`를 씀.

## 팩킹 결과물 읽는 법

### 색상 방식
| 방식 | 용량 | 화질 | 설명 |
|---|---|---|---|
| **ic** (indexed color) | ⬇️ 작음 | ⬇️ 낮음 | 팔레트 색상으로 줄인 방식임. 같은 크기에서 tc의 약 1/3 용량임 |
| **tc** (true color) | ⬆️ 큼 | ⬆️ 높음 | 양자화 전 원본 색상을 그대로 쓰는 방식임 |

### 파일 종류
| 파일 | 용도 |
|---|---|
| `128_ic.webp` | 이모지용임 |
| `240_ic.png` | 디스코드 스티커용 (APNG). (512 KB 제한) |
| `320_ic.webp` | 원본 사이즈 ic임 |
| `320_tc.webp` | 원본 사이즈 tc임 |

### 파일명
```
{이름}_{프레임 범위}_{프레임 수}_{재생속도}_{이미지 크기}_{색상 방식}.webp
예) apologize_007-097_54_0.087_320_ic.webp
```
| 항목 | 예 | 뜻 |
|---|---|---|
| 이름 | `apologize` | 포즈 이름임 |
| 프레임 범위 | `007-097` | 원본 클립에서 잘라 쓴 프레임 번호 구간임 |
| 프레임 수 | `54` | 파일에 실제로 들어간 프레임 수임 (ic와 tc는 서로 다를 수 있음) |
| 재생속도 | `0.087` | 프레임 하나가 보이는 시간(초)임. 0.087 = 87ms |
| 이미지 크기 | `320` | px임 |
| 색상 방식 | `ic` / `tc` | 위 표 참고 |

폴더의 `_config.json`은 그 포즈를 팩킹할 때 확정된 설정값임.
