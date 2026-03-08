# 🚀 Investment AI Setup Guide / 투자 AI 설정 가이드

Welcome to your professional Investment AI project! This guide will help you set up the necessary components to unlock deep market insights, use Antigravity, and Cursor as an investment assistant.
이 프로젝트는 Antigravity, Cursor를 투자 도우미처럼 사용할 수 있게 도와주는 설정 모음입니다. API를 통해 실시간으로 자산 가격을 불러오고, 전문 투자자의 투자 원칙에 따라 투자 조언을 해줍니다.

![Investment AI Dashboard](./assets/hero.png)

---

## 🌎 English

### 1. 🔑 Financial Modeling Prep (FMP) API Key
The system uses the FMP API for deep fundamental analysis.

#### Why use the FMP API?
- **Deep Fundamental Data**: Access detailed financial statements, cash flow, and valuation ratios.
- **Institutional Level Insights**: Get real-time analyst ratings, price targets, and institutional ownership.
- **Strategic Implementation**: Powers advanced investment frameworks like "Dalio Mode" or "Lynch Mode" with solid data.
- **Secure & Local**: Your API keys are stored only on your local machine and are never shared.

#### How to get your API Key:
1.  Go to [Financial Modeling Prep](https://site.financialmodelingprep.com/developer/docs/dashboard).
2.  Sign up for a free account (includes 250 requests/day).
3.  Copy your **API Key** from the dashboard.

### 2. 🛠 Project Setup
1. **Environment Variables**: Duplicate `.env.example` to `.env` and paste your key: `FMP_API_KEY=your_key_here`.
2. **MCP Configuration**: Update `.agents/mcp_config.json` with your FMP key if your environment doesn't support `.env` auto-loading.

### 3. 📈 Yahoo Finance (yfinance)
- Used for **real-time price pulses** and technical indicators.
- **No API key required** for basic market data.

---

## 🇰🇷 Korean

### 1. 🔑 Financial Modeling Prep (FMP) API 키 설정
정교한 종목 분석과 펀더멘털 분석을 위해 FMP API 연결이 꼭 필요해요.

#### FMP API를 연결하면 무엇이 달라지나요?
- **재무제표를 속속들이**: 단순히 주가만 보는 게 아니라, 기업의 상세한 재무제표와 현금 흐름, 주요 밸류에이션 지표까지 한눈에 분석할 수 있어요.
- **기관 투자자의 시각**: 월가 애널리스트들의 등급, 목표 주가, 그리고 기관 투자자들이 얼마나 보유하고 있는지 실시간으로 확인이 가능해요.
- **전략적 투자 프레임워크**: '레이 달리오'의 매크로 전략이나 '피터 린치'의 성장주 분석 같은 고급 기능을 데이터 기반으로 제대로 활용할 수 있게 됩니다.
- **철저한 보안**: 입력하신 API 키는 오직 본인의 컴퓨터(로컬)에만 안전하게 저장되니 안심하고 사용하세요!

#### API 키는 어떻게 받나요?
1. [Financial Modeling Prep](https://site.financialmodelingprep.com/developer/docs/dashboard) 사이트에 접속하세요.
2. 무료 계정으로 가입합니다 (하루 250번이나 요청할 수 있어서 개인용으론 충분해요!).
3. 대시보드에 있는 **API Key**를 복사해두세요.

### 2. 🛠 프로젝트 설정하기
1. **환경 변수 설정**: 프로젝트 루트 폴더에서 `.env.example` 파일을 복사해 `.env`로 이름을 바꾼 뒤, 발급받은 키를 입력하세요: `FMP_API_KEY=여기에_키_입력`.
2. **MCP 설정 확인**: 사용하는 환경에서 환경 변수가 자동으로 안 읽힌다면, `.agents/mcp_config.json` 파일에 키를 직접 업데이트해주시면 됩니다.

### 3. 📈 야후 파이낸스 (yfinance)
- 실시간 주가 흐름과 기술적 지표를 파악하는 데 사용해요.
- 이건 공개 데이터를 쓰는 거라 **별도의 API 키 없이도** 바로 시장 데이터를 불러올 수 있답니다!

---

### Getting Started / 시작하기
"I'm here to help you build wealth with data-driven strategies. Tell me your holdings or a ticker to analyze!"
"데이터 기반의 전략으로 당신의 자산 증식을 돕겠습니다. 보유 자산이나 분석을 원하는 종목을 알려주세요! 😉"
