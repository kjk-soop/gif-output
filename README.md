# gif-output

`kjk-comfyUI`의 `output/` 폴더임. 아래 저장소를 서브모듈로 묶었음.

<div align="center">

| 서브모듈 | 내용 |
|:---:|:---:|
| [gif-ksc](gif-ksc) | discord/ksc, discord/ham, discord/letter, hd_size/ksc, weflab |
| [gif-pdgs](gif-pdgs) | discord/pdgs, discord/pdgs_dummy, hd_size/pdgs |
| [gif-dr2](gif-dr2) | discord/dr2 |
| [gif-serenb](gif-serenb) | discord/seren_b |
| [gif-etc](gif-etc) | discord/letter_font (letter 폰트 포즈) |

</div>

`archive/`, `_compare/`는 이 저장소에 직접 들어 있음. 받을 때는 `git clone --recurse-submodules`를 씀.

### 색상 방식

<div align="center">

| 방식 | 설명 |
|:---:|:---:|
| **ic**<br>(indexed color) | 용량 작음, 화질 낮음. 팔레트 색상으로 줄인 방식임. 같은 크기에서 tc의 약 1/3 용량 |
| **tc**<br>(true color) | 용량 큼, 화질 높음. 양자화 전 원본 색상을 그대로 쓰는 방식 |

</div>

### 파일 종류

<div align="center">

| 파일 | 용도 |
|:---:|:---:|
| `128_ic.webp` | 이모지용 |
| `240_ic.png` | 디스코드 스티커용 (apng, 512 KB 제한) |
| `320_ic.webp` | 원본 사이즈 ic |
| `320_tc.webp` | 원본 사이즈 tc |

</div>

### 파일명
```
{이름}_{프레임 범위}_{프레임 수}_{재생속도}_{이미지 크기}_{색상 방식}.webp
예) apologize_007-097_54_0.087_320_ic.webp
```

<div align="center">

| 항목 | 예 | 뜻 |
|:---:|:---:|:---:|
| 이름 | `apologize` | 포즈 이름 |
| 프레임 범위 | `007-097` | 원본 클립에서 잘라 쓴 프레임 번호 구간 |
| 프레임 수 | `54` | 파일에 실제로 들어간 프레임 수 (ic와 tc는 서로 다를 수 있음) |
| 재생속도 | `0.087` | 프레임 하나가 보이는 시간(초) |
| 이미지 크기 | `320` | 이미지 크기(px) |
| 색상 방식 | `ic` / `tc` | 위 표 참고 |

</div>

폴더의 `_config.json`은 그 포즈를 팩킹할 때 확정된 설정값

### 라이선스 및 저작권
- 본 저장소 및 하위 서브모듈의 이미지/애니메이션은 **CC BY-NC-ND 4.0** 라이선스를 따르며, **비상업적 개인 용도**로만 사용할 수 있음
- 상업적 이용, 무단 재배포, 2차 수정·재가공 및 AI 학습 데이터 사용을 금지함
- 원본 캐릭터·초상권 등 관련 IP의 저작권은 각 원저작권자에게 있으며, 본 저장소는 비영리 팬 제작물임. 권리자 요청 시 즉시 삭제함
- 자세한 내용은 [LICENSE](LICENSE) 참고
