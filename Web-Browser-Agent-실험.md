## 브라우저 AI 에이전트란?

최근 웹 브라우저에 **AI 기능을 내장**하거나 **플러그인 형태로 연결**하는 “브라우저 AI 에이전트”가 각광받고 있습니다. 사용자는 별도의 애플리케이션을 실행하지 않아도, 브라우저 안에서 자연어 질문을 하거나, 페이지 내용을 요약·분석·자동화하는 등 다양한 작업을 수행할 수 있습니다.

### 1. 핵심 개념
| 요소 | 설명 |
|------|------|
| **AI 모델** | OpenAI, Anthropic, Google Gemini 등 클라우드 기반 대형 언어 모델(LLM)을 호출하거나, 로컬에 경량화된 모델을 탑재합니다. |
| **브라우저 인터페이스** | 확장 프로그램, 웹 페이지 스크립트, 혹은 Electron·NW.js 같은 데스크톱 웹 프레임워크를 통해 UI를 제공합니다. |
| **데이터 흐름** | 사용자가 입력한 텍스트 → AI 엔진에 전송 → 응답 반환 → 브라우저 화면에 표시. 필요 시 페이지 DOM을 읽어와 추가 정보를 제공할 수 있습니다. |
| **보안·프라이버시** | AI 에이전트가 페이지 내용, 쿠키, 로그인 정보 등에 접근할 경우 민감 데이터가 외부 서버로 전송될 위험이 존재합니다. 따라서 **권한 관리와 전송 암호화**가 필수입니다. |

### 2. 구현 시 주요 고려사항

#### 2.1. 안전한 콘텐츠 실행
Electron 같은 프레임워크에서는 기본적으로 **HTTPS로 로드된 콘텐츠만 실행**하도록 제한합니다. 이는 악성 스크립트가 로컬 파일이나 HTTP 페이지에서 무단으로 실행되는 것을 방지합니다.
- **`allowRunningInsecureContent`** 옵션을 `true` 로 설정하면 이 제한이 해제돼, **보안에 취약한 HTTP 콘텐츠**도 실행됩니다.
- 브라우저 AI 에이전트를 개발할 때는 **절대로 이 옵션을 켜지 말아야** 합니다. 그렇지 않으면 악성 스크립트가 AI 에이전트의 권한을 악용해 사용자 데이터를 탈취할 수 있습니다.

#### 2.2. 최소 권한 원칙 (Principle of Least Privilege)
AI 에이전트가 필요로 하는 권한만 부여합니다. 예를 들어, 페이지 요약만 필요하다면 **DOM 읽기** 권한만 허용하고, **네트워크 요청**은 제한된 엔드포인트(예: OpenAI API)만 허용합니다.

#### 2.3. 데이터 암호화 및 익명화
- **전송 중 암호화(TLS)**: 모든 API 호출은 HTTPS를 사용합니다.
- **민감 정보 마스킹**: 로그인 토큰, 쿠키, 개인 식별 정보(PII)는 AI에 전달하기 전에 마스킹하거나 제거합니다.

#### 2.4. 사용자 동의와 투명성
AI가 어떤 데이터를 수집·전송하는지 명시하고, **옵션을 끄는 스위치**를 UI에 제공해야 합니다.

### 3. 구현 예시 (Electron 기반)
```javascript
// main.js – Electron 메인 프로세스
const { app, BrowserWindow, ipcMain } = require('electron');
const fetch = require('node-fetch'); // OpenAI API 호출용

function createWindow() {
  const win = new BrowserWindow({
    width: 1200,
    height: 800,
    webPreferences: {
      // 보안을 위해 기본값 유지 (allowRunningInsecureContent는 false)
      nodeIntegration: false,
      contextIsolation: true,
      preload: `${__dirname}/preload.js`
    }
  });
  win.loadURL('https://your-app-domain.com'); // HTTPS 페이지만 로드
}

ipcMain.handle('ai-query', async (event, prompt) => {
  const safePrompt = prompt.replace(/[\w.-]+@[\w.-]+/g, '[email]');
  const response = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${process.env.OPENAI_API_KEY}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ model: 'gpt-4o-mini', messages: [{ role: 'user', content: safePrompt }] })
  });
  const data = await response.json();
  return data.choices[0].message.content;
});

app.whenReady().then(createWindow);
```
```javascript
// preload.js – 렌더러와 메인 사이의 안전한 브리지
const { contextBridge, ipcRenderer } = require('electron');
contextBridge.exposeInMainWorld('aiAgent', { ask: (q) => ipcRenderer.invoke('ai-query', q) });
```
```html
<!-- index.html – 간단 UI -->
<!DOCTYPE html>
<html lang="ko">
<head><meta charset="UTF-8"><title>브라우저 AI 에이전트</title></head>
<body>
  <h1>AI에게 물어보기</h1>
  <textarea id="question" rows="4" cols="60" placeholder="예: 현재 페이지 요약해줘"></textarea><br>
  <button id="send">전송</button>
  <pre id="answer"></pre>
  <script>
    document.getElementById('send').onclick = async () => {
      const q = document.getElementById('question').value;
      const ans = await window.aiAgent.ask(q);
      document.getElementById('answer').textContent = ans;
    };
  </script>
</body>
</html>
```
> **핵심 포인트**
> - `allowRunningInsecureContent`를 **절대 켜지 않는다**.
> - 모든 외부 통신은 HTTPS이며, **민감 데이터는 사전 처리**한다.
> - 사용자에게 **데이터 사용 내역을 투명하게** 보여주고, 언제든 끌 수 있는 옵션을 제공한다.

### 4. 결론

브라우저 AI 에이전트는 웹 환경에 AI를 자연스럽게 녹여 사용자 생산성을 크게 높여줍니다. 하지만 **보안·프라이버시**가 가장 중요한 전제 조건이므로, **기본 보안 정책을 유지하고 최소 권한 원칙을 적용**하는 것이 필수입니다. 위와 같은 설계 원칙을 따르고, `allowRunningInsecureContent`와 같은 위험 옵션을 비활성화한다면, 안전하면서도 강력한 AI 기반 브라우저 경험을 제공할 수 있습니다.