# Day01 Mini Challenge - Banana 1

## 1. 데이터
- Source Training: 490장
- Source Test: 166장
- Train: 417장
- Validation: 73장
- Test: 166장

## 2. Augmentation
- 비교한 Rotation: 10° / 15°
- 선택한 Rotation: 10° (`--rotation-max 10`)
- 선택 이유: Banana 1은 사과와 달리 길고 휘어진 비대칭 형태이므로 15° 회전 시 모서리 부근에서 끝부분이 잘리거나 여백 왜곡이 커질 위험이 있음. 10° 범위가 바나나의 고유 형태를 자연스럽게 유지하면서 다양한 각도를 확보하기에 적절함.
- 생성된 Augmented Image 수: 834장 (Train 417장 × 2)
- Metadata 확인 결과: `reports/banana/synthetic_metadata.csv`에 `file`, `method`, `source`, `source_hash`, `parameter`, `seed`, `approved` 열이 모두 정상 기록됨.

## 3. VAE
- 고정 Epoch: 10
- 비교한 Latent: 32 / 16
- Latent 32 Validation 결과: 최종 Train Loss `0.012962` / Validation Loss `0.012837` (길고 휘어진 바나나의 윤곽과 노란색 톤이 비교적 안정적으로 복원됨)
- Latent 16 Validation 결과: 최종 Train Loss `0.027036` / Validation Loss `0.028188` (Latent 32 대비 손실이 2배 이상 높고 형태·경계가 더 흐려짐)
- 선택한 Latent: `32`
- 선택 이유: 동일한 Epoch 10 조건에서 Latent 32의 Validation Loss(`0.012837`)가 Latent 16(`0.028188`)보다 현저히 낮고 안정적이며, 바나나의 곡선 형태와 색감을 더 잘 보존함.
- Final Test Reconstruction 결과: `results/banana/vae/reconstruction_test_latent32_e10.png`에서 처음 보는 Banana Test 이미지에서도 노란색과 길고 휘어진 바나나 형태가 일관되게 복원됨을 확인.

## 4. QA
- Automatic QA: 총 834장 중 **834장 PASS / 0장 FAIL** (`reports/banana/qa_results.csv`)
- Human QA: `results/banana/augmentation/human_qa_grid.jpg` (method별 4장씩 총 16장 확인)
- 학습용으로 사용하기 어려운 이미지가 있었는가?: 없음
- 이유: Brightness, Rotation(±10°), Blur, Noise 모두 바나나의 노란색과 길고 휘어진 형태를 해치지 않는 현실적인 범위 내에서 적용되었음.

## 5. Leakage
- Leakage Check: **PASS** (`train_val_duplicate=0`, `train_test_duplicate=0`, `val_test_duplicate=0`, `augmented_source_error=0`, `leak_count=0`)
- Test를 Train에 섞지 않은 이유: 평가용 Test 데이터가 학습이나 보강 과정에 포함되면 모델이 이미 본 데이터를 다시 평가하게 되어 실제 일반화 성능을 과대평가하는 Data Leakage가 발생하기 때문임.

## 6. Apple과 Banana 비교
- Augmentation에서 공통으로 적용할 수 있었던 점: Brightness, Blur, Noise 변형 파이프라인과 Metadata 기록·QA·Leakage 검증 구조는 그대로 재사용 가능함.
- Banana에서 다시 판단해야 했던 점: 둥근 사과와 달리 길고 휘어진 바나나의 형태 특성 때문에 회전 각도(10° vs 15°)가 객체를 자르지 않는지 Preview로 다시 검증해야 했음.
- Apple VAE 결과와 Banana VAE 결과의 차이: 동일한 Epoch 10, Latent 32 조건에서 Apple(Val Loss `0.008529`)보다 Banana(Val Loss `0.012837`)의 복원 손실이 다소 높았으며, 비대칭적이고 긴 형태일수록 Latent 차원 축소(32→16)에 따른 정보 손실 영향이 더 크게 나타남.

## 7. 오늘의 결론
- Augmentation과 VAE의 가장 큰 차이: Augmentation은 사람이 정의한 규칙으로 기존 이미지를 직접 변형하고, VAE는 모델이 여러 이미지의 분포와 특징을 Latent Space로 학습하여 복원·생성함.
- Validation을 사용한 이유: 하이퍼파라미터(Epoch, Latent 등) 비교와 조건 선택을 Validation으로만 수행하고 Test는 최종 확인용으로 보호하여 공정한 성능 평가를 유지하기 위함.
- 오늘 가장 중요하다고 생각한 데이터 관리 원칙: Split 분리 후 Train에만 보강을 적용하고, Metadata 기록 → Automatic/Human QA → Hash 기반 Leakage 검증을 거쳐 승인된 데이터만 사용하는 원칙.