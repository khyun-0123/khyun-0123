# ⚖️ TraChat

> **교통사고 상황을 말로 적으면, 실제 판결문으로 학습한 AI가 예상 형벌과 형량을 알려 주는 카카오톡 챗봇**

팀 프로젝트 · 2023.05.16 – 09.20 개발 · 2023.11 전시 · AWS · KT AICE 빅데이터·AI 경진대회 · 4인 팀 「트래블러」 · **데이터 수집·전처리 · 챗봇·서버 개발**

🏆 **KT 부문 TOP 3** — 2023 AWS · KT AICE 빅데이터·AI 경진대회 · [Certificate](./award-trachat.png)  
🏫 **교내 대표작** — 2023 SW인재페스티벌(킨텍스, 2023.11.3–4) 상명대학교 우수작품관 출품  
🤖 **THE AI SHOW 2023 (TAS)** — 2023.11.16–17 DDP 아트홀 출품·부스 운영

<p>
  <b>🏫 <a href="https://www.instagram.com/p/CzdMbSzxgBM/">학교 공식 Instagram 소개 →</a></b> &nbsp;·&nbsp;
  <sub>🔒 팀 프로젝트라 코드는 공개하지 않습니다</sub>
</p>

<p align="left">
  <img src="./pipeline.jpg" width="48%" alt="TraChat 프로젝트 구성: 데이터 수집, 데이터 전처리, 모델링, 챗봇 구현">
  <img src="./festival.jpg" width="48%" alt="2023 SW인재페스티벌 상명대학교 우수작품관 TraChat 부스">
  <br>
  <sub>학교 공식 소개에 실린 프로젝트 구성 · 2023 SW인재페스티벌 우수작품관 부스</sub>
</p>

교통사고 당사자는 자기 상황에서 어떤 처벌이 나올지 가늠하기 어렵고, 기존 서비스는 정해진 질문에만 답합니다.
TraChat은 사용자가 사고 상황을 직접 문장으로 입력하면 **과거 판결문으로 학습한 KoBERT 모델이 형벌 종류와 형량 범위를 예측**해 카카오톡으로 알려 줍니다. 별도 앱 설치나 가입 없이 쓰던 카카오톡에서 바로 쓸 수 있고, 답변까지 평균 약 5초가 걸립니다.

---

## 🔍 Project Overview

`판결문 수집` → `데이터 전처리` → `AI 모델 학습` → `서버 연동` → `카카오 챗봇 결과 제공`

## 🗂 Data Collection & Preprocessing

교통사고 판결문은 두 가지 방식으로 모았습니다.

- **국가법령정보센터 OPEN API** — 판결문 전문 2,693건 (XML)
- **법원 판결문 미리보기 크롤링** — 판결문 구매 비용(건당 1,000원)을 피하려고 미리보기를 수집. 대신 `이유`·`주문`이 중간에 잘려 있었습니다.

잘린 데이터는 온전한 API 데이터와 함께 정리하고, **GPT-3.5 Turbo로 판결 이유를 복원·요약**했습니다.

`Crawling Data` + `API Data` → `교통 사건만 남기기 · 예외 제거` → `GPT-3.5 요약` → `형벌·형량 정보 추출` → `학습 데이터셋`

- 원본 약 31,019건 → 전처리 후 **28,325건**

## 🧠 AI Modeling

SKTBrain **KoBERT**로 전이학습해 두 단계로 예측합니다.

- 형벌 종류 분류 — 징역 / 벌금 / 금고 / 각각의 집행유예 등
- 형종별 형량 범위 분류 — 징역 · 벌금 · 금고 · 집행유예 모델을 따로 학습

연속형인 형량은 구간별 클래스로 나눠 다중분류로 학습했고, 데이터 불균형을 줄이려고 라벨 수에 반비례한 가중치를 손실함수에 적용했습니다.

## 💬 Chatbot

`Kakao Chatbot` → `Webhook (Flask)` → `KoBERT 추론` → `Callback` → `Kakao Chatbot`

카카오 챗봇은 5초 안에 응답해야 하는데, CPU 서버에서 KoBERT 추론은 그보다 오래 걸렸습니다. 그래서 웹훅은 먼저 콜백 사용을 알리고, 백그라운드에서 추론한 뒤 콜백 URL로 결과를 보내도록 만들었습니다.

---

## 👨‍💻 My Role

4인 팀에서 **데이터 수집·전처리와 챗봇·서버**를 맡았습니다. 모델 학습은 팀원이 주도했습니다.

### Data Collection & Preprocessing
- 국가법령정보센터 API로 판결문 전문 **2,693건** 수집
- 태그로 나뉘지 않은 XML에서 `주문`·`이유`를 뽑는 추출 코드 작성
- 크롤링 데이터 전처리 — 교통 사건만 남기고, 원심 파기 등 코드로 거르기 어려운 예외 정리, 형량 분리
- GPT-3.5 요약을 팀이 나눠 처리 — 내 몫 **7,100건**을 API 키 2개로 병렬 실행하고, 여러 줄로 나온 결과를 다시 검수

### Chatbot & Server
- 카카오 i 오픈빌더 대화 흐름 설계 (되묻기 질문, 처음으로·종료하기 메뉴, 입력 가이드)
- Flask 웹훅 서버와 **비동기 콜백** 구현
- 팀원이 학습한 KoBERT 모델을 CPU 서버(네이버 클라우드)에 올려 서비스, 메모리에 맞춰 서버 사양 조정
- 발표 자료의 챗봇 시연 화면과 TraChat 로고 제작

## 📌 Result

- 전처리 후 학습 데이터 **28,325건**
- 형벌 종류 → 형량 범위 2단계 KoBERT 예측을 카카오톡 챗봇으로 제공
- **2023 AWS · KT AICE 빅데이터·AI 경진대회 KT 부문 TOP 3** 🏆
- **교내 대표작**으로 2023 SW인재페스티벌(킨텍스, 11.3–4) 상명대학교 우수작품관 출품, 이틀간 방문객 대상 현장 시연
- 이어 THE AI SHOW 2023(TAS, DDP, 11.16–17)에 출품해 부스 운영

<p align="left">
  <img src="./award-trachat.png" width="32%" alt="AWS · KT AICE 빅데이터·AI 경진대회 KT 부문 TOP 3 상장">
  <img src="./promo.jpg" width="32%" alt="TraChat 홍보 이미지">
</p>

---

## 🛠 Tech Stack

**AI · Data** `Python` `PyTorch` `KoBERT` `GPT-3.5 Turbo` `Selenium` `Google Colab` `Kaggle`  
**Service** `Flask` `Kakao i Open Builder` `Webhook` `Naver Cloud`
