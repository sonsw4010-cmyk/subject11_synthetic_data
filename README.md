# Synthetic Data & Generative Lab — 5종 합성 기법 비교 및 QA·Leakage 검증

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Generative](https://img.shields.io/badge/VAE%20%C2%B7%20DCGAN%20%C2%B7%20WGAN--GP%20%C2%B7%20Diffusion-7C3AED)
![Data QA](https://img.shields.io/badge/Data%20QA%20%26%20Leakage%20Check-059669)

> 제한된 실데이터(Fruits-360 `Apple Red 1`, `Banana 1`)를 보완하기 위해 **전통 Augmentation · VAE · DCGAN · WGAN-GP · Diffusion(`stabilityai/sd-turbo`)** 5종 합성 방식을 동일 분할 기준에서 실험하고, **Automatic QA + Human QA + Leakage 검증**으로 실제 학습 투입 가능성을 판단한 재현형 파이프라인입니다.

> **핵심 결론:** *"보기 좋은 이미지 ≠ 좋은 학습데이터."* Automatic QA(파일·해상도·밝기·해시 중복) 통과만으로는 학습 투입을 승인할 수 없으며, 객체 수·형태 왜곡·Artifact를 점검하는 **Human QA**와 **Train/Val/Test 누수 0건 검증**이 반드시 병행되어야 합니다.

---

## 1. 5종 합성 데이터 기법 비교 결과 (`Apple Red 1` · `Banana 1`)

| 기법 | 실험 설정 (Apple 기준) | 주요 관찰 결과 | 학습 투입 판단 |
| :--- | :--- | :--- | :--- |
| **Augmentation** | Brightness·Rotation(±10°)·Blur·Noise, Train 419→**838장** | 실데이터의 색·형태를 유지하며 현실적 변동 확보, Metadata 추적 가능 | **즉시 사용 가능** (QA 838/838 PASS) |
| **VAE** | Latent 32, Epoch 10~20 (`Val Loss 0.0882 → 0.0053`) | 전체 실루엣·색상 복원은 안정적이나 표면 질감·경계가 흐릿함 | 복원/표현 학습 참고용 (직접 투입 보류) |
| **DCGAN** | Epoch 15 (`D=0.8895`, `G=4.7990`) | 사과 특징은 학습되나 모드 유사성 높고 표면 거침·다양성 부족 | **부적합** (다양성·선명도 부족) |
| **WGAN-GP** | Epoch 15 (`C=-14.6182`, `G=-17.9687`) | DCGAN 대비 다양성 개선, 단 일부 찌그러지거나 각진 형태 왜곡 발생 | **보류** (추가 학습·후속 검수 필요) |
| **Diffusion** | `stabilityai/sd-turbo` (4 steps, Seed 100~103 / 302) | 가장 선명하고 사실적이나 다중 객체·꼭지 Artifact·동일 Seed 중복 발생 | **조건부 후보** (중복 제거 + Human QA 통과분만) |

---

## 2. 정량 QA 및 Leakage 검증 요약

| 실험 단계 | 대상 클래스 | 데이터 / 생성 규모 | Automatic QA | Leakage / 중복 검증 |
| :--- | :--- | :--- | :--- | :--- |
| **Day 01** | `Apple Red 1` | Split 419 / 73 / 164 · 증강 838장 | **838 / 838 PASS (100%)** | **Leakage 0건** (`train_val=0`, `train_test=0`, `val_test=0`) |
| **Day 01 Mini** | `Banana 1` | Split 417 / 73 / 166 · 증강 834장 | Rotation 10° vs 15° 비교 후 10° 채택 | Latent 32(`0.0128`) vs Latent 16(`0.0282`) 비교 → **Latent 32 선정** |
| **Day 02** | `Apple Red 1` | DCGAN 16 + WGAN-GP 16 + Diffusion 8 = 40장 | **38 / 40 PASS (Fail 2)** | 동일 Prompt+Seed **Exact Duplicate 2건 자동 검출** |
| **Day 02 Mini** | `Banana 1` | 총 39장 (DCGAN · WGAN-GP · Diffusion) | **37 / 39 PASS (Fail 2)** | 동일 Prompt+Seed **Exact Duplicate 2건 자동 검출** |

---

## 3. 전체 파이프라인 아키텍처

```mermaid
flowchart LR
    Real["Real Dataset<br/>(Fruits-360 Apple / Banana)"] --> Split["Train / Val / Test Split<br/>(Test 완전 격리)"]

    subgraph D1 ["Day 01 · Augmentation & VAE"]
        Split --> Aug["Train Augmentation<br/>+ Metadata CSV"]
        Split --> VAE["VAE Training<br/>(Latent 16 vs 32)"]
    end

    subgraph D2 ["Day 02 · Generative Comparison"]
        Split --> DCGAN["DCGAN"]
        Split --> WGAN["WGAN-GP"]
        Split --> Diff["Pretrained Diffusion<br/>(sd-turbo, Prompt+Seed)"]
    end

    Aug --> QA["Automatic QA<br/>(크기·밝기·해시 중복)"]
    VAE --> QA
    DCGAN --> QA
    WGAN --> QA
    Diff --> QA

    QA --> Leak["Leakage Check<br/>(Split 경계 0건 검증)"]
    Leak --> Human["Human QA & Domain Gap Review<br/>(학습 투입 후보 최종 선별)"]
```

---

## 4. 프로젝트 구조 및 스크립트

```text
subject11_synthetic_data/
├── day01_image_aug_vae/
│   ├── scripts/
│   │   ├── 00_check_env.py          # 실행 환경 점검
│   │   ├── 01_check_dataset.py      # 원본 데이터셋 무결성 확인
│   │   ├── 02_prepare_split.py      # Train / Val / Test 분할 및 manifest 저장
│   │   ├── 03_augment_preview.py    # 증강 파라미터(Rotation 등) 사전 비교
│   │   ├── 04_augment_train.py      # Train 증강 및 synthetic_metadata.csv 생성
│   │   ├── 05_train_vae.py          # VAE 학습, 복원 및 랜덤 샘플링
│   │   ├── 06_qa_images.py          # 이미지 자동 품질 점검(QA)
│   │   └── 07_check_leakage.py      # 분할 간 해시·원본 출처 누수(Leakage) 검증
│   ├── reports/                     # split_manifest.csv, challenge_notes.md
│   └── day01_notes.md               # Day 01 상세 실험 기록
├── day02_generative_models/
│   ├── scripts/
│   │   ├── 00_check_day02.py        # Day 01 Train 재사용 및 환경 확인
│   │   ├── 01_train_dcgan.py        # DCGAN 학습 및 loss/metadata 기록
│   │   ├── 02_train_wgan_gp.py      # WGAN-GP 학습 및 loss/metadata 기록
│   │   ├── 03_compare_gan_results.py# DCGAN vs WGAN-GP 비교 그리드 생성
│   │   ├── 04_diffusion_generate.py # sd-turbo Prompt·Seed 조건별 생성
│   │   ├── 05_domain_gap_review.py  # Real vs Synthetic Domain Gap 비교표 생성
│   │   └── 06_synthetic_qa.py       # 생성 이미지 Automatic QA & 중복 탐지
│   ├── reports/                     # loss, metadata, domain_gap_review, synthetic_qa CSV
│   ├── README.md                    # Day 02 실험 가이드
│   └── day02_notes.md               # Day 02 상세 실험 기록
├── requirements.txt                 # Day 01 의존성
└── requirements_day02.txt           # Day 02 (Diffusion 포함) 의존성
```

### 상세 실험 노트 및 리포트
- [Day 01 실험 노트 (Augmentation · VAE · QA · Leakage)](day01_image_aug_vae/day01_notes.md)
- [Day 02 실험 가이드 & 결과 요약 (DCGAN · WGAN-GP · Diffusion)](day02_generative_models/README.md)
- [Day 02 상세 실험 노트 (Loss · Seed 비교 · Duplicate 분석)](day02_generative_models/day02_notes.md)
- [Apple Domain Gap 리뷰 CSV](day02_generative_models/reports/apple/domain_gap_review.csv) / [Apple QA CSV](day02_generative_models/reports/apple/synthetic_qa.csv)

---

## 5. 실행 방법

```bash
# 1. 가상환경 구성
python -m venv .venv
source .venv/bin/activate  # Windows PowerShell: .venv\Scripts\Activate.ps1

# 2. Day 01 실행 (Augmentation · VAE · QA · Leakage)
pip install -r requirements.txt
cd day01_image_aug_vae
python scripts/00_check_env.py
# Fruits-360 데이터 배치 후 01 ~ 07 순서대로 실행

# 3. Day 02 실행 (DCGAN · WGAN-GP · Diffusion · QA)
cd ../day02_generative_models
pip install -r ../requirements_day02.txt
python scripts/00_check_day02.py
# Day 01의 Train 분할을 그대로 재사용하여 01 ~ 06 순서대로 실행
```

---

## 6. 한계 및 확장 방향

- **도메인 범위:** 단일 과일 클래스(소규모 해상도, 흰 배경) 중심 실험이므로 복합 배경이나 산업 결함 이미지에 대한 일반화 검증이 추가로 필요합니다.
- **다운스트림 정량 평가:** 현재는 생성 품질·Domain Gap·QA 기준 비교까지 수행했으며, 향후 **합성 데이터 혼합 비율(Real only vs Real + Aug vs Real + Diffusion)에 따른 분류기 Test Accuracy/F1 변화**를 정량 측정하는 실험으로 확장할 수 있습니다.
- **객체 검출용 합성 확장:** 배경 이미지 + Object PNG Cut-Paste 합성을 통해 Bounding Box와 YOLO 라벨을 자동 생성하는 파이프라인으로 확장할 계획입니다.
