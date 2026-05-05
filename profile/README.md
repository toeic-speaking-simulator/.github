# 토스스: AI 토익스피킹 모의고사

> AI가 채점하는 토익스피킹 실전 모의고사 앱

<br>

## 서비스 소개

토스스는 실제 토익스피킹 시험과 동일한 구성으로 모의고사를 응시하고,  
AI가 발음·억양·문법·어휘·유창성을 즉시 채점하여 상세한 피드백을 제공하는 Android 앱입니다.

<br>

## 주요 기능

| 기능 | 설명 |
|------|------|
| 실전 모의고사 | 실제 시험과 동일한 11문항 구성 (Part 1~5) |
| AI 자동 채점 | 발음, 억양, 문법, 어휘, 완성도, 유창성 항목별 채점 |
| 파트별 점수 | 도넛 차트로 파트별 성취도 시각화 |
| 모범 낭독 듣기 | 강세·억양 표시와 함께 모범 답안 제공 |
| 내 답변 다시 듣기 | 녹음된 답변 재청취 |
| 결과 공유 | 카카오톡 등으로 결과 카드 공유 |
| 응시 이력 관리 | 회차별 점수 및 등급 이력 확인 |

<br>

## 기술 스택

### Server
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)

### Android
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white)

### AI / External API
- **Deepgram** — 음성 → 텍스트 변환 (STT)
- **Gemini** — AI 채점 및 피드백 생성

<br>

## 아키텍처

```
Android App
    │
    ▼
Spring Boot API Server (EC2)
    ├── Deepgram API  → STT 변환
    ├── Claude API    → AI 채점
    ├── PostgreSQL    → 데이터 저장
    └── AWS S3        → 음성/이미지 저장
                      (CloudFront CDN)
```

<br>

## 스크린샷

| 시험 화면 (Part 1) | 시험 화면 (Part 2) |
|:---:|:---:|
| <img width="2340" height="1080" alt="image" src="https://github.com/user-attachments/assets/1f36cd67-da42-446e-bdd9-f4deb49be600" /> | <img width="2340" height="1080" alt="image" src="https://github.com/user-attachments/assets/98b57591-9129-4d76-bb8c-0b4350a0e728" /> |


| 모의고사 목록 | 채점 결과 | 피드백 상세 | 결과 공유 |
|:---:|:---:|:---:|:---:|
|<img width="1080" height="2340" alt="image" src="https://github.com/user-attachments/assets/98828620-d529-4346-acfe-284ab55b6873" />| <img width="1080" height="2340" alt="image" src="https://github.com/user-attachments/assets/7b7b0867-dc72-4a12-86f3-c990ad5fe7a0" /> | <img width="1080" height="2340" alt="image" src="https://github.com/user-attachments/assets/761d0c10-c850-4b24-8a20-a3b16a88c8a4" /> | <img width="1080" height="2082" alt="image" src="https://github.com/user-attachments/assets/90c17c1b-eadd-4501-b6f9-328e64b82f0f" /> |

<br>

## 유의사항

본 앱의 AI 채점 결과는 학습 참고용이며, 실제 ETS TOEIC Speaking 공인 시험 점수와 다를 수 있습니다.
