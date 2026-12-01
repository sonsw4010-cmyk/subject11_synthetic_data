# Subject 11 - Day 02
## GAN · WGAN-GP · Diffusion Synthetic Data Lab

## 1. 실습 목적

같은 Real Image를 기준으로 여러 생성방법을 비교하고,
생성된 이미지가 실제 AI 학습데이터로 사용할 수 있는지
Domain Gap과 QA를 통해 판단합니다.

---

## 2. Dataset

### Main Lab

Day 01의 `Apple Red 1` Train을 그대로 사용합니다.

```text
../day01_image_aug_vae/data/apple/split/train/
```

### Mini Challenge

Day 01의 `Banana 1` Train을 그대로 사용합니다.

```text
../day01_image_aug_vae/data/banana/split/train/
```

새로운 Real Image를 다시 수집하지 않습니다.

---

## 3. Pipeline

```text
Real Train
        ↓
 ┌──────┴──────┐
 ↓             ↓

DCGAN       WGAN-GP
 ↓             ↓
Generated Image
        ↓
GAN 결과 비교


Pretrained Diffusion
        ↓
Prompt + Seed
        ↓
Generated Image


Real
VS
Synthetic
        ↓
Domain Gap
        ↓
Automatic QA
        ↓
Human QA
        ↓
사용 후보 판단
```

---

## 4. Main Scripts

```text
scripts/
├─ 00_check_day02.py
├─ 01_train_dcgan.py
├─ 02_train_wgan_gp.py
├─ 03_compare_gan_results.py
├─ 04_diffusion_generate.py
├─ 05_domain_gap_review.py
└─ 06_synthetic_qa.py
```

---

## 5. Apple 실제 결과

### DCGAN

```text
Apple 특징
→ 생성됨

문제
→ 결과가 서로 매우 비슷함
→ 다양성 부족
→ 흐리고 거친 표면
```

### WGAN-GP

```text
DCGAN보다
→ 다양성 증가

문제
→ 일부 형태 왜곡
→ 찌그러지거나 각진 Apple 발생
```

### Diffusion

```text
장점
→ 가장 선명하고 사실적인 이미지

문제
→ 객체 수 오류
→ 여러 꼭지
→ 구조적 Artifact
→ Exact Duplicate 발생
```

Automatic QA 결과:

```text
Total : 40
Pass  : 38
Fail  : 2
```

따라서 이번 Apple 실험에서는

```text
DCGAN / WGAN-GP
→ 현재 결과 전체 사용은 어려움

Diffusion
→ Human QA를 통과한 일부 결과만 사용 후보
```

로 판단했습니다.

---

## 6. 핵심 결론

```text
보기 좋은 이미지
≠
좋은 학습데이터
```

Synthetic Data는 다음 기준을 함께 확인해야 합니다.

```text
형태
다양성
Artifact
Domain Gap
Duplicate
Metadata
QA
```

Automatic QA를 통과했다고
학습데이터 사용이 자동 승인되는 것은 아닙니다.

실제 객체의 형태와 의미는
Human QA로 다시 확인해야 합니다.

---

## 7. Mini Challenge

`Banana 1`에서는 같은 스크립트를 재사용하여

```text
DCGAN
→ WGAN-GP
→ Diffusion
→ Domain Gap
→ Automatic QA
→ Human QA
```

를 수행했습니다. (Automatic QA: Total 39 / Pass 37 / Fail 2)

---

## 8. Main Outputs

```text
results/
→ 생성 이미지와 비교 Grid

models/
→ 학습된 GAN Model

reports/
→ Loss
→ Metadata
→ Domain Gap Review
→ Automatic QA 결과
```

상세한 실험 결과는 다음 파일에 기록했습니다.

```text
day02_notes.md
reports/banana/challenge_notes.md
```

---

## 9. Next

Day 03에서는 단순히 이미지를 생성하는 단계를 넘어

```text
Background
+
Object PNG
        ↓
Cut-Paste
        ↓
Synthetic Image
+
Bounding Box
        ↓
YOLO Label
```

형태로 Detection 학습데이터를 자동 생성합니다.