# MetaOn-Lab

> **Medical AI Research & Development Laboratory**
> 의료 영상 AI 연구 및 개발 전문 기관

---

## Overview

MetaOn-Lab은 **의료 영상 AI** 분야의 연구 및 제품 개발에 집중하는 기술 연구소입니다.

흉부 X-ray, 소화기내과 영상, 가래(객담) 분석 등 다양한 임상 도메인에서 딥러닝 기반 진단 보조 솔루션을 연구·개발합니다. 데이터 수집부터 레이블링, 모델 학습, 서비스 배포까지 의료 AI 파이프라인 전 과정을 자체적으로 구축하고 운영합니다.

### 핵심 연구 분야

| 분야 | 설명 |
|------|------|
| **흉부 X-ray 분석** | NG Tube 삽관 상태 자동 탐지 (세그멘테이션 + 분류 + GradCAM 시각화) |
| **소화기내과 AI** | 내시경 영상 기반 병변 분석 및 진단 보조 시스템 |
| **객담(가래) 분석** | 호흡기 질환 진단을 위한 객담 영상 AI 분류 |
| **의료 데이터 인프라** | 레이블링 툴, 데이터 웨어하우스, PACS 연동 파이프라인 |

### 기술 스택

**AI / ML**
`Python` `PyTorch` `Jupyter` `Docker` `NVIDIA GPU` `Celery` `Redis`

**Backend**
`FastAPI` `Django` `Node.js` `PostgreSQL`

**Frontend / Mobile**
`React` `TypeScript` `Kotlin`

**Infra**
`Docker Compose` `Nginx` `WebSocket` `PACS (C-FIND / C-MOVE)`

---

## 주요 프로젝트

- **TuBa** — 흉부 X-ray 비위관(NG Tube) AI 탐지 플랫폼 (FastAPI + Vue 3 + Celery + PACS)
- **Gastroenterology Platform** — 소화기내과 영상 분석 백엔드 (Django + Docker)
- **SputumApplication** — 객담 영상 분석 안드로이드 앱 (Kotlin)
- **MetaOnLab-DWH** — 웹 기반 의료 데이터 웨어하우스 & 레이블링 툴 (TypeScript)
- **MetaOnLab-Workbench** — WSL2 + Docker + NVIDIA GPU 기반 AI 학습 환경 (Jupyter + TensorBoard)
- **PyQtLabelingTool** — 의료 영상 레이블링을 위한 데스크탑 툴 (PyQt5)

---

## 블로그

기술 아티클, 연구 회고, 개발 경험을 공유합니다.

**[https://metaonlab.co.kr](https://metaonlab.co.kr)**
