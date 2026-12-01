# Day02 Mini Challenge - Banana 1

## 1. 데이터

- Banana Train 수: 417장
- 사용한 데이터: 1일차 Banana Train 재사용 (`../day01_image_aug_vae/data/banana/split/train`)

## 2. DCGAN

- Epoch: 5 (최종 Loss: `D=0.0085`, `G=8.1110`)
- 생성 특징: 5 Epoch 짧은 학습에서는 Discriminator가 빠르게 우세해지며 노란색 색감은 일부 나타나나 길고 휘어진 Banana 윤곽이 선명하지 않음
- 다양성: 낮음 (비슷한 노란색 덩어리/배경 패턴 반복)
- 대표 실패: 5 Epoch 기준 형태 수렴 부족 및 경계 흐림·노이즈

## 3. WGAN-GP

- Epoch: 5 (최종 Loss: `C=-105.2413`, `G=-24.2163`)
- 생성 특징: Critic 기반 학습으로 DCGAN 대비 다양한 밝기·형태 분포를 탐색하지만 5 Epoch에서는 아직 길고 매끄러운 바나나 형태가 충분히 정제되지 않음
- DCGAN과 달랐던 점: DCGAN처럼 Discriminator Loss가 0에 수렴해 학습이 정체되는 현상 없이 점진적으로 형태와 색 분포가 다양해짐
- 대표 실패: 일부 샘플의 형태 찌그러짐 및 거친 윤곽

## 4. GAN 비교

- 현재 5 Epoch에서 더 안정적으로 보인 방법: WGAN-GP
- 판단 이유: `results/banana/compare/dcgan_vs_wgan_gp.jpg` 비교 시 DCGAN은 D Loss가 급격히 0에 가까워지며 유사한 패턴을 반복한 반면, WGAN-GP는 상대적으로 더 다양한 색·형태 변화를 유지함 (단, 두 모델 모두 5 Epoch 결과를 그대로 학습데이터로 사용하기에는 품질 부족).

## 5. Diffusion

- Model: `stabilityai/sd-turbo`
- 비교한 Seed: 300 / 301 / 302 / 303
- 선택한 기준 Seed: `302`
- 선택 이유: `same_prompt_seed300~303` 중 단일 노란 바나나의 길고 휘어진 형태를 비교적 자연스럽게 표현하여 조명 Prompt 비교 기준으로 적합함
- Prompt 변경 결과: Seed 302 고정 상태에서 `neutral lighting` / `dim lighting` / `strong overhead lighting and reflections`로 조명 표현만 변경했을 때 배경 밝기와 표면 반사광 변화가 뚜렷하게 반영됨 (`neutral_light_seed302_step4.png`, `dim_light_seed302_step4.png`, `strong_light_seed302_step4.png`)
- 대표 Artifact: 일부 Seed 및 조명 변경 시 바나나 꼭지·끝부분 구조 변형이나 표면 반사 과장 가능성 존재

## 6. Domain Gap / QA

- DCGAN과 Real의 가장 큰 차이: 해상도(64×64)와 짧은 5 Epoch 학습으로 인해 길고 선명한 바나나 윤곽과 매끄러운 껍질 질감이 부족함
- WGAN-GP와 Real의 가장 큰 차이: 다양성은 높으나 실제 Fruits-360 Banana의 깔끔한 곡선 형태 대비 형태 왜곡과 거친 경계가 존재함
- Diffusion과 Real의 가장 큰 차이: 선명도와 사실감은 가장 높지만(512×512), 실제 Fruits-360 촬영 구도·조명·배경 톤과 다른 스튜디오 사진 스타일의 Domain Gap이 존재함
- Automatic QA Total / Pass / Fail: **Total 39 / Pass 37 / Fail 2** (`reports/banana/synthetic_qa.csv`)
  - Exact Duplicate 2건: `same_prompt_seed302_step4.png`와 `neutral_light_seed302_step4.png` (동일 Prompt+Seed로 생성되어 완전 중복)
- Human QA에서 발견한 문제: `results/banana/compare/human_qa_grid.jpg` 확인 시 Automatic QA를 통과한 GAN 샘플 중에서도 형태가 불완전한 이미지가 포함되어 있어 Human QA 필터링이 필수임

## 7. 학습데이터 사용 판단

- DCGAN:
  - `rejected`
  - 이유: 5 Epoch 기준 형태 완성도와 다양성이 실제 학습데이터로 쓰기에 부족함

- WGAN-GP:
  - `needs_review` (현재 5 Epoch 결과는 `rejected`)
  - 이유: DCGAN보다 다양성은 낫지만 5 Epoch에서는 형태 왜곡이 남아 있어 추가 학습 및 검수가 필요함

- Diffusion:
  - `일부 사용`
  - 이유: 가장 사실적이고 선명하지만 Exact Duplicate 제거 및 Human QA를 통과한 정상 단일 바나나 샘플만 선별해서 사용해야 함

## 8. 최종 결론

- 이번 Banana 실험에서 가장 적합해 보인 생성 방법: Pretrained Diffusion (`stabilityai/sd-turbo`) + Human QA 선별 조합
- 그대로 사용하기 어려운 방법과 이유: 5 Epoch DCGAN/WGAN-GP는 소규모 데이터(417장)와 짧은 학습으로 인해 형태 왜곡·저해상도 문제가 있어 즉시 투입하기 어려움
- 품질이 부족하다면 다음에 시도할 개선 또는 다른 생성모델: GAN 계열은 학습 Epoch 증가·데이터 증강·해상도 개선을 검토하고, Diffusion은 Fruits-360 도메인에 맞춘 Prompt 튜닝 또는 Img2Img / LoRA 미세조정과 엄격한 Human QA를 병행함