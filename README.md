# n8n Study

n8n 자동화 워크플로우 학습 저장소입니다.

## 워크플로우 목록

| 파일 | 이름 | 설명 |
|------|------|------|
| `01_hello_world.json` | 안녕하세요! - 첫 번째 n8n 워크플로우 | Manual Trigger → Set → Code → Set 기본 흐름 실습 |
| `02_daily_weather_check.json` | 매일 아침 서울 날씨 체크 | Schedule Trigger → wttr.in API → 날씨 데이터 가공 |
| `03_daily_ai_briefing_slack.json` | 매일 아침 AI 브리핑 → Slack | 날씨 + 뉴스 + 환율 수집 → GPT 요약 → Slack 전송 |
| `04_js_react_news_briefing_slack.json` | JS/React 기술 뉴스 브리핑 → Slack | JavaScript Weekly + React Status + GeekNews RSS → GPT 요약 → Slack 전송 |

## 시작하기

### 1. n8n 실행

```bash
cd n8n
docker compose up -d
```

n8n 접속: http://localhost:5678

### 2. 워크플로우 임포트

n8n UI → **워크플로우** → **임포트** → `workflows/` 폴더의 JSON 파일 선택

### 3. API 키 설정

워크플로우 임포트 후 아래 플레이스홀더를 실제 값으로 교체하세요.

| 플레이스홀더 | 발급처 |
|---|---|
| `YOUR_OPENAI_API_KEY` | https://platform.openai.com/api-keys |
| `YOUR_SLACK_BOT_TOKEN` | https://api.slack.com/apps |
| `YOUR_OPENWEATHERMAP_API_KEY` | https://openweathermap.org/api |

## 기술 스택

- **n8n** v2.57+ (Docker)
- **OpenAI** gpt-4o-mini
- **Slack** Bot API
- **RSS** JavaScriptWeekly / ReactStatus / GeekNews
