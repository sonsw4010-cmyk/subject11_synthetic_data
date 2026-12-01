# Subject 11 - Synthetic Data

## Day 01 - Augmentation · VAE

### Main Dataset

- Fruits-360 `Apple Red 1`

### Mini Challenge Dataset

- Fruits-360 `Banana 1`

### Day 01 Pipeline

```text
Real Image
→ Train / Validation / Test
        ├─ Train Augmentation → Metadata
        └─ 원본 Train → VAE
                    → Reconstruction
                    → Random Sample
→ Augmented Image QA
→ Leakage Check
```

### Main Scripts

```text
scripts/
├─ 00_check_env.py
├─ 01_check_dataset.py
├─ 02_prepare_split.py
├─ 03_augment_preview.py
├─ 04_augment_train.py
├─ 05_train_vae.py
├─ 06_qa_images.py
└─ 07_check_leakage.py
```

### Key Results

- Augmentation Preview
- Synthetic Metadata
- VAE Model
- VAE Loss
- Validation Reconstruction for Condition Selection
- Final Test Reconstruction
- VAE Random Samples
- QA Result
- Leakage Check
- Banana Mini Challenge Notes

### Next

Day 02에서는 GAN·WGAN-GP·Diffusion을 이용하여
새로운 이미지 생성 방식을 비교합니다.