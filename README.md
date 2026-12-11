# gif-output

`kjk-comfyUI`의 `output/` 폴더임. 아래 저장소를 서브모듈로 묶었음.

<div align="center">

| 서브모듈 | 내용 |
|:---:|:---:|
| [gif-ksc](gif-ksc) | discord/ksc, discord/ham, discord/letter, hd\_size/ksc, weflab |
| [gif-pdgs](gif-pdgs) | discord/pdgs, discord/pdgs\_dummy, hd\_size/pdgs |
| [gif-dr2](gif-dr2) | discord/dr2 |
| [gif-serenb](gif-serenb) | discord/seren\_b |
| [gif-etc](gif-etc) | discord/letter\_font (letter 폰트 포즈) |

</div>

`archive/`, `_compare/`는 이 저장소에 직접 들어 있음. 받을 때는 `git clone --recurse-submodules`를 씀.

### 파일명

```
{이름}_{프레임 범위}_{프레임 수}_{재생속도}_{이미지 크기}_{색상 방식}.webp
예) apologize_007-097_54_0.087_320_ic.webp
```

<div align="center">

| 항목 | 예시 | 의미 |
|:---:|:---:|:---:|
| 이름 | `apologize` | 동작 묘사 |
| 프레임 범위 | `007-097` | (원본 영상 기준) 사용된 프레임 구간 |
| 프레임 수 | `54` | 포함된 프레임 수 |
| 재생속도 | `0.087` | 1 프레임 재생 시간(초) |
| 이미지 크기 | `320` | 이미지 크기(px) |
| 색상 방식 | `ic` / `tc` | **ic** (indexed color) : 255색 제한 (색상 압축)<br>**tc** (true color) : 원본 색상 |

</div>

### 파일 용도

<div align="center">

<table>
<tr>
<td align="center" valign="bottom"><img src="https%3A//raw.githubusercontent.com/kjk-soop/gif-pdgs/master/discord/pdgs/pack/helltaker_dance/helltaker_dance_049-092_12_0.067_128_ic.webp" width="128" alt="128_ic.webp"><br><code>128_ic.webp</code></td>
<td align="center" valign="bottom"><img src="https%3A//raw.githubusercontent.com/kjk-soop/gif-pdgs/master/discord/pdgs/pack/helltaker_dance/helltaker_dance_049-092_12_0.067_240_ic.png" width="240" alt="xxx_ic.png"><br><code>xxx_ic.png</code></td>
<td align="center" valign="bottom"><img src="https%3A//raw.githubusercontent.com/kjk-soop/gif-pdgs/master/discord/pdgs/pack/helltaker_dance/helltaker_dance_049-092_12_0.067_320_ic.webp" width="320" alt="320_ic.webp"><br><code>320_ic.webp</code></td>
<td align="center" valign="bottom"><img src="https%3A//raw.githubusercontent.com/kjk-soop/gif-pdgs/master/discord/pdgs/pack/helltaker_dance/helltaker_dance_049-092_44_0.018_320_tc.webp" width="320" alt="320_tc.webp"><br><code>320_tc.webp</code></td>
</tr>
<tr>
<td align="center">이모지용</td>
<td align="center">디스코드 스티커용<br>(apng 방식, 512 KB 제한)</td>
<td align="center">기본 사이즈 ic</td>
<td align="center">기본 사이즈 tc</td>
</tr>
</table>

예시: <code>helltaker_dance</code>

</div>

### 라이선스 및 저작권

- 본 저장소 및 하위 서브모듈의 이미지/애니메이션은 **CC BY-NC-ND 4.0** 라이선스를 따르며, **비상업적 개인 용도**로만 사용할 수 있음
- 상업적 이용, 무단 재배포, 2차 수정·재가공 및 AI 학습 데이터 사용을 금지함
- 원본 캐릭터·초상권 등 관련 IP의 저작권은 각 원저작권자에게 있음
- 자세한 내용은 [LICENSE](LICENSE) 참고
