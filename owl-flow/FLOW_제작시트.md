# 전구 올빼미 – Google Flow 제작 시트

- 모델: **Omni 1.2 / 360p / 생성 개수 1개**
- 화면 비율: **9:16** (첫 프레임 `start_frame_9x16.jpg`)
- 구성: 샷 5개 × 약 4~6초 = 약 24초 (S5 마지막 프레임 = S1 첫 프레임 → 무한 반복 영상)

> 한 번에 1개씩만 생성하니, 샷마다 **최대 3번까지** 다시 만드는 걸 기본으로 잡으세요.
> 3번 해도 안 되면 프롬프트에서 동작을 하나 빼고 다시 시도합니다.

---

## 0. 공통 블록 (모든 프롬프트 맨 앞에 붙이기)

```
Painterly acrylic illustration come to life. Deep cobalt and teal palette, textured
brushstrokes, white star-speckles everywhere, glowing gold veins with white
neuron-shaped nodes. Warm amber light against cool blue night. Magical realism,
smooth slow motion, no text, no watermark.
Bulb Owl: a snowy owl with white-lavender feathers and dark purple spots; its head is
a clear glass Edison light bulb with a glowing orange zigzag filament. No owl face,
no beak, no eyes.
```

---

## 진행 순서 (Flow 화면 기준)

1. 새 프로젝트 → 모델 **Omni 1.2**, 해상도 **360p**, 출력 **1개**, 비율 **9:16**
2. S1: `start_frame_9x16.jpg`를 첫 프레임으로 넣고 S1 프롬프트로 생성
3. 마음에 들면 결과를 **Extend(이어 만들기)** 하거나, 마지막 프레임을 저장해서 다음 샷의 첫 프레임으로 넣기
4. S2 → S5 순서로 반복
5. S5는 가능하면 **마지막 프레임 = `start_frame_9x16.jpg`** 로 지정 (첫/마지막 프레임 기능이 있을 때)
6. Flow 장면 편집기(Scenebuilder)나 CapCut에서 이어 붙이고, 음악과 효과음 입히기

---

## S1 (0~4초): 그림이 깨어남
첫 프레임: `start_frame_9x16.jpg`
```
[공통 블록]
Static camera. The painting slowly comes alive: white stars twinkle, a pulse of golden
light travels along the gold veins from node to node, and the bulb filament flickers
and then glows brightly. The owl's feathers ruffle slightly. The composition stays the same.
Sound: soft filament hum, tiny chime as the bulb lights up.
```

## S2 (4~9초): 그림 속으로
첫 프레임: S1의 마지막 프레임
```
[공통 블록]
The camera pushes in fast toward the glowing bulb and flies THROUGH the painted surface.
The flat painting unfolds into a deep 3D starry night; gold veins stream past the camera
like glowing threads. Ends looking over Victorian London rooftops at night, painted in
the same blue starry style.
Sound: paper rustle, rising magical whoosh.
```

## S3 (9~14초): 올빼미들의 이륙
첫 프레임: S2의 마지막 프레임
```
[공통 블록]
Wide shot over Victorian London rooftops at night: chimneys, slate roofs, a distant clock
tower. Dozens of Bulb Owls take off from the rooftops and glide across the sky, their
glowing bulb heads like floating lanterns. Slow camera tilt down toward a foggy street.
Sound: many wing flaps, gentle owl hoots, music box melody.
```

## S4 (14~19초): 신사와 올빼미 랜턴
첫 프레임: S3의 마지막 프레임
```
[공통 블록]
A foggy cobblestone street in Victorian London at night, dark and wet. A gentleman in a
black top hat, long tailcoat and white gloves, seen from the side, raises his arm like a
falconer. A Bulb Owl swoops down and lands on his gloved wrist; its bulb head blazes and
lights up the alley in warm amber. In the background, another gentleman walks with a Bulb
Owl perched on the hook of his walking cane like a lantern.
Sound: footsteps and horse hooves on cobblestones, wing flap, bulb buzz.
```

## S5 (19~24초): 금색 그물망으로 돌아오기
첫 프레임: S4의 마지막 프레임 / 마지막 프레임: `start_frame_9x16.jpg` (가능할 때)
```
[공통 블록]
The camera rises high above the city. The glowing paths of the owls across the dark streets
connect into a network of gold veins with white nodes. The city flattens back into the
original painting of the Bulb Owl perched on a ledge, and everything settles into stillness.
Sound: distant clock tower chime, music box melody resolving.
```

---

## 360p · 1개 생성일 때 팁

- 360p는 디테일이 뭉개지기 쉽습니다. **큰 형태와 단순한 동작**(한 샷에 카메라 움직임 하나 + 핵심 동작 하나)으로 가세요.
- 전구 머리가 진짜 올빼미 얼굴로 바뀌면 `No owl face, no beak, no eyes`를 프롬프트 끝에 한 번 더 붙이세요.
- 신사 얼굴과 손은 깨지기 쉬우니 **측면, 뒷모습, 실루엣** 위주로.
- 결과가 마음에 들면 최종본만 Flow에서 업스케일하거나 더 높은 해상도로 다시 생성하세요.
- 샷이 계획보다 짧게 나와도 다섯 개를 합치면 20초는 넘습니다. 모자라면 S3나 S4를 Extend로 늘리세요.
