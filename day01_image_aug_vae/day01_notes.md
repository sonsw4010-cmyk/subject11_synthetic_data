# Subject 11 - Day 01

## 1. 본 실습 데이터

- Dataset: Fruits-360
- Class: Apple Red 1
- Source Training: 492장
- Source Test: 164장
- Train: 419장
- Validation: 73장
- Test: 164장

## 2. 사용한 Augmentation

- Brightness: 밝기/대비 계수(`alpha`) 조절로 조명 변화 표현
- Rotation: 최대 ±10° 회전으로 촬영 각도 변화 표현
- Blur: 가우시안 블러(`kernel`)로 초점 흔들림 표현
- Noise: 가우시안 노이즈(`sigma`)로 센서 잡음 표현

## 3. Metadata

- 생성 이미지 수: 838장 (Train 419장 × 2)
- 기록한 주요 항목: `file`, `method`, `source`, `source_hash`, `parameter`, `seed`, `approved`
- Seed: 42 기반 순차 시드 기록 (`reports/apple/synthetic_metadata.csv`)

## 4. VAE

- Epoch: 기본 10 (중간문제 비교: 1 / 5 / 10 / 20)
- Latent: 32
- Train Loss 특징: Epoch 1(`0.106141`) → 5(`0.022007`) → 10(`0.009221`) → 20(`0.005271`)로 꾸준히 감소
- Validation Loss 특징: Epoch 1(`0.088214`) → 5(`0.017877`) → 10(`0.008529`) → 20(`0.005315`)로 과적합 없이 안정적으로 수렴
- Reconstruction에서 유지된 특징: 사과의 붉은색, 둥근 실루엣, 전체적인 명암 분포
- 사라지거나 흐려진 특징: 표면의 미세한 질감, 선명한 경계선 및 세부 반사광
- Random Sample에서 확인한 특징: 원본 없이 Latent Space에서 샘플링해도 사과와 유사한 붉은 둥근 형태가 생성되나 다소 흐릿함

## 5. QA

- Automatic QA 결과: 838 / 838 전체 PASS (실패 0건, `reports/apple/qa_results.csv`)
- Human QA에서 확인한 내용: `results/apple/augmentation/human_qa_grid.jpg` 16장 확인 결과 모든 변형에서 사과의 색과 형태가 자연스럽게 유지됨

## 6. Leakage

- Leakage Check 결과: PASS (`train_val=0`, `train_test=0`, `val_test=0`, `augmented_source_error=0`, `leak_count=0`)
- Test를 그대로 유지한 이유: 모델의 일반화 성능을 공정하게 평가하기 위해 학습·보강·조건 선택 과정에서 평가 데이터를 완전히 격리해야 하기 때문

## 7. Mini Challenge

- Dataset: Banana 1 (Source Train 490 / Test 166 → Split Train 417 / Val 73 / Test 166)
- 선택한 Rotation: 10° (10° vs 15° 비교 후 길고 휘어진 형태 보존에 유리한 10° 선택, 834장 생성)
- Latent 32 Validation 결과: 최종 Train Loss `0.012962` / Val Loss `0.012837`
- Latent 16 Validation 결과: 최종 Train Loss `0.027036` / Val Loss `0.028188`
- 선택한 Latent: `32`
- 선택 근거: 동일 Epoch 10에서 Latent 32가 Validation Loss가 절반 이하로 낮고 바나나의 곡선 형태와 노란색 톤을 더 잘 유지함
- Final Test Reconstruction: `results/banana/vae/reconstruction_test_latent32_e10.png`에서 바나나의 색과 곡선 형태가 안정적으로 복원됨
- Apple과 다른 점: 길고 휘어진 비대칭 객체여서 회전 범위 검토가 더 중요했고, Latent 차원 축소(32→16)에 따른 복원 손실 증가 폭이 더 크게 나타남

## 8. 오늘의 결론

- Augmentation: 기존 실데이터를 현실적인 범위에서 규칙 기반으로 변형해 다양성을 확보하는 방법
- VAE: 데이터의 잠재 특징을 Latent Space로 압축·학습하여 이미지를 복원하거나 새 샘플을 생성하는 생성모델
- 가장 중요한 데이터 관리 원칙: Train/Val/Test 철저한 분리, Metadata 추적성 확보, Automatic·Human QA 통과 및 Leakage 0건 검증