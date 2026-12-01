# Subject 11 - Day 02
## GAN · WGAN-GP · Diffusion

## 1. Apple 데이터

- Dataset: Apple Red 1
- 사용 데이터: 1일차 Train 재사용 (`../day01_image_aug_vae/data/apple/split/train`, 419장)
- GAN 학습: Train만 사용
- Validation / Test: GAN 학습에 사용하지 않음

---

## 2. DCGAN 결과

- Epoch: 15 (최종 Loss: `D=0.8895`, `G=4.7990`)
- 빨간 Apple 특징: 나타남
- 형태: 대부분 비슷한 둥근 형태
- 다양성: 낮음
- 반복 패턴: 많이 보임
- 표면: 거칠고 흐림

### 판단

Apple의 큰 특징은 학습했지만
생성 결과가 서로 매우 비슷하여
현재 결과를 그대로 합성 학습데이터로 사용하기에는
다양성이 부족했다.

---

## 3. WGAN-GP 결과

- Epoch: 15 (최종 Loss: `C=-14.6182`, `G=-17.9687`)
- 빨간 Apple 특징: 나타남
- 다양성: DCGAN보다 높음
- 형태: 더 다양한 형태가 생성됨
- 실패 사례: 일부 이미지가 길쭉하거나 찌그러지고 각진 형태로 생성됨

### 판단

DCGAN보다 다양성은 증가했지만
형태 안정성이 충분하지 않았다.

현재 결과 전체를 그대로 학습데이터로 사용하기보다는
추가 개선과 검수가 필요하다.

---

## 4. Diffusion 결과

- Model: `stabilityai/sd-turbo`
- Steps: 4
- Guidance: 0.0
- Prompt 고정 Seed 비교: 100 / 101 / 102 / 103 (+ Smoke Test Seed 42)
- 비교 기준으로 선택한 Seed: 102

### 실제 관찰

- Seed 100: Apple 구조가 다소 부자연스러움
- Seed 101: 한 개의 Apple Prompt인데 여러 객체가 생성됨
- Seed 102: 비교적 자연스러운 한 개의 Apple 생성
- Seed 103: Apple은 한 개지만 표면 질감 확인 필요

조명 Prompt를 변경했을 때도
밝기뿐 아니라 Apple 구조가 함께 달라지는 경우가 있었다.

특히 일부 결과에서는
여러 꼭지와 같은 구조적 Artifact가 확인되었다.

### 판단

Diffusion은 가장 선명하고 사실적인 결과를 만들었지만
모든 생성 이미지를 그대로 사용할 수는 없었다.

Human QA를 통과한 이미지 일부만
학습데이터 후보로 사용할 수 있다고 판단했다.

---

## 5. Automatic QA 결과

- QA Total: 40 (DCGAN 16 + WGAN-GP 16 + Diffusion 8)
- QA Pass: 38
- QA Fail: 2

Exact Duplicate:

- `neutral_light_seed102_step4.png`
- `same_prompt_seed102_step4.png`

두 이미지는 같은 Prompt와 Seed 조건으로 생성되어
파일 내용이 완전히 동일했다.

### 중요한 해석

Automatic QA 통과는
좋은 학습데이터라는 의미가 아니다.

Automatic QA
→ 파일·크기·밝기·중복 검사

Human QA
→ 객체 수·형태·Artifact·현실성 검사

---

## 6. 생성방법 비교

| 방법 | 이번 실험에서 확인한 결과 |
|---|---|
| Augmentation | Real Image를 현실적인 범위에서 직접 변형 |
| VAE | Apple의 특징은 보였지만 Random Sample이 흐림 |
| DCGAN | Apple은 생성했지만 다양성이 낮음 |
| WGAN-GP | 다양성은 증가했지만 일부 형태 왜곡 발생 |
| Diffusion | 가장 선명하지만 구조적 Artifact와 중복 가능 |

---

## 7. Banana Mini Challenge

- Banana Train 수: 417장
- DCGAN Epoch: 5 (`D=0.0085`, `G=8.1110`)
- DCGAN 결과: 노란색 톤은 나타나나 5 Epoch에서 D가 빠르게 우세해지며 형태 수렴 및 다양성 부족
- WGAN-GP Epoch: 5 (`C=-105.2413`, `G=-24.2163`)
- WGAN-GP 결과: DCGAN보다 다양한 색·형태 변화를 탐색했으나 5 Epoch 기준 형태 왜곡 잔존
- 현재 더 안정적으로 보인 방법: WGAN-GP (단, 두 GAN 모두 추가 학습 필요)
- Diffusion 기준 Seed: 302 (`neutral_light` / `dim_light` / `strong_light` 비교)
- Diffusion 대표 Artifact: 일부 Seed 및 조명 변경 시 끝부분 구조 변형·동일 Prompt+Seed 완전 중복
- Automatic QA Total / Pass / Fail: Total 39 / Pass 37 / Fail 2 (Exact Duplicate 2건)
- Human QA 판단: GAN 5 Epoch 결과는 학습데이터 투입 부적합, Diffusion은 중복 제거 및 Human QA 통과 샘플만 일부 사용 가능
- 현재 가장 사용 가능성이 높은 방법: Pretrained Diffusion (`stabilityai/sd-turbo`) + Human QA 선별

---

## 8. 최종 결론

이번 실험에서는
VAE·DCGAN·WGAN-GP 결과를 그대로 합성 학습데이터로 사용하기에는
품질 또는 다양성 측면에서 부족한 부분이 있었다.

Diffusion은 더 현실적인 결과를 생성했지만
Artifact와 중복이 발생했기 때문에
Human QA를 통과한 일부 결과만 사용 후보가 될 수 있었다.

따라서 합성데이터는 생성 후 바로 사용하는 것이 아니라

생성
→ 기록
→ Real과 비교
→ Automatic QA
→ Human QA
→ 사용 여부 판단

과정을 거쳐야 한다.

현재 모델의 품질이 부족하다면
다른 생성모델이나 생성 조건을 같은 기준으로 다시 실험하고
업무 목적에 맞는 방법을 선택해야 한다.