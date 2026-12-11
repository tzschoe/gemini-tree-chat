# Gemini 다단계 트리형 분할 채팅 (Tree Chat)

Google AI Studio(Gemini API)를 연동하여 메인 대화의 특정 텍스트를 드래그해 오른쪽 캔버스로 무한히 파생 질문 카드를 확장할 수 있는 단일 HTML 기반 트리형 채팅 인터페이스입니다.

## 주요 기능
- **Google AI Studio API 직접 연동:** 별도 백엔드 서버 없이 브라우저에서 `generativelanguage.googleapis.com` 스트리밍 API 직접 호출 (API 키는 브라우저 `localStorage`에만 저장)
- **다단계 트리형 분할 캔버스:** 답변 내 궁금한 문구를 드래그하면 우측 열에 연결된 파생 카드 생성 및 베지어 곡선 시각화
- **추론 제어 및 모델 자동 로드:** `연결 테스트` 버튼으로 사용 가능한 Gemini 모델 목록 자동 불러오기 및 `즉시 응답(추론 끔)` / `깊은 추론` 전환 지원
- **로컬 세션 저장:** 대화 히스토리 및 트리 구조 브라우저 자동 저장

## 사용 방법
1. [Google AI Studio](https://aistudio.google.com/)에서 API Key를 발급받습니다.
2. GitHub Pages 페이지 또는 `index.html`을 브라우저에서 엽니다.
3. 상단 `API Key` 입력란에 키를 붙여넣고 질문을 시작합니다.
