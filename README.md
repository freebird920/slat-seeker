# 📚 LibGenius: Contextual AI for School Libraries
>
> Hyper-personalized Book Recommendation Engine powered by Gemini & RAG Architecture.

![Version](https://img.shields.io/badge/version-1.0.0--enterprise-blue.svg) ![Go](https://img.shields.io/badge/backend-Go-00ADD8.svg) ![AI](https://img.shields.io/badge/AI-Google%20Gemini-orange.svg) ![License](https://img.shields.io/badge/license-Proprietary-red.svg)

## 📖 Introduction

**LibGenius** (Project Code: *School-Library-AI*) is an advanced AI-driven library assistant designed specifically for K-12 educational environments.

Unlike traditional keyword search engines, LibGenius utilizes **Vector Embeddings** and **LLM-based Reranking** to understand the *context, emotion, and situation* of students. It provides safe, educational, and highly personalized reading suggestions in real-time.

**LibGenius**는 학교 도서관을 위한 차세대 AI 사서 솔루션입니다. 단순 키워드 검색을 넘어, 학생의 *상황, 감정, 독서 수준*을 문맥적으로 이해하여 최적의 도서를 추천합니다. 구글의 Gemini 아키텍처와 독자적인 벡터 검색 기술이 적용되었습니다.

---

## 🚀 Key Features

### 1. Contextual Query Understanding

- Analyzes natural language queries (e.g., "A book for a heartbroken middle schooler").
- Filters inappropriate content automatically using **Safety Filters**.
- 자연어 쿼리 분석 및 부적절한 콘텐츠 자동 필터링 (교육용 안전 모드).

### 2. Hybrid Retrieval System (Patented Logic)

- Combines **Vector Similarity Search** with **Metadata Filtering**.
- Powered by a proprietary Go-based backend orchestration.
- 벡터 유사도 검색과 메타데이터 필터링이 결합된 하이브리드 검색 엔진.

### 3. Real-time Streaming Interface

- Built with **Server-Sent Events (SSE)** for zero-latency responses.
- Dynamic quota management system for cost efficiency.
- SSE 기반의 실시간 스트리밍 응답 및 동적 할당량 관리 시스템.

---

## 🛠 Tech Stack

This project is built with high-performance technologies to ensure stability in school networks.

- **Core Engine:** Go (Golang)
- **AI Model:** Google Gemini 1.5 Flash & Pro (Optimized via CLI)
- **Auth:** Google OAuth 2.0 (Desktop/Native Flow)
- **Deployment:** Native Binary (Windows/macOS)

---

## 🔒 Privacy & Compliance

We take student privacy seriously. This application operates under strict compliance with educational data protection standards.

- **[Privacy Policy (개인정보처리방침)](./PRIVACY.md)**
- **[Terms of Service (이용약관)](./TERMS.md)**

> **Note:** This application does NOT store personal Google credentials. It utilizes OAuth 2.0 tokens strictly for authentication and API usage within the user's scope.

---

## 📥 Installation & Usage

**Note:** This repository is for **Documentation and Policy hosting only**.
Since the core logic is currently under patent review, the source code is **Closed Source**.

The executable binary is distributed directly to authorized schools. Please contact your library administrator for the installation file.

본 리포지토리는 문서 및 정책 고지용입니다. 핵심 로직의 특허 출원 관계로 소스 코드는 비공개입니다.
설치 파일(`library_ai.exe`)은 인가된 학교 담당자를 통해 배포됩니다.

### For Administrators

```bash
# Example verification command
./library_ai.exe --verify-auth
