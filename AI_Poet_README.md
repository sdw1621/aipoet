# 인공지능 시인 (AI Poet)

## 📚 프로젝트 개요

**인공지능 시인**은 OpenAI의 GPT-4o-mini 모델을 활용하여 사용자가 입력한 주제에 대해 아름다운 한국 시를 자동으로 생성해주는 Streamlit 웹 애플리케이션입니다.

## ✨ 주요 기능

- **API 키 관리**: 사이드바에서 안전하게 OpenAI API 키 입력
- **시 주제 입력**: 사용자가 원하는 주제를 자유롭게 입력
- **AI 시 생성**: GPT-4o-mini를 활용한 고품질 한국 시 자동 생성
- **실시간 피드백**: 생성 진행 상황을 스피너로 표시
- **에러 처리**: API 키 및 입력값 검증 및 상세한 에러 메시지 제공

## 🛠️ 기술 스택

### 주요 라이브러리

| 라이브러리 | 버전 | 역할 |
|-----------|------|------|
| **Streamlit** | - | 웹 UI 프레임워크 |
| **LangChain** | 1.0.5 | LLM 오케스트레이션 |
| **LangChain-Core** | 1.0.4 | 핵심 LLM 인터페이스 |
| **LangChain-OpenAI** | 1.0.2 | OpenAI API 통합 |
| **OpenAI** | 2.7.2 | GPT 모델 접근 |
| **Python-dotenv** | 1.2.1 | 환경 변수 관리 |

### 전체 의존성
총 35개의 라이브러리가 `requirements.txt`에 명시되어 있으며, 자동 타입 검증, HTTP 통신, 데이터 직렬화 등을 지원합니다.

## 📁 파일 구조

```
project/
├── app.py              # 메인 애플리케이션 파일
├── requirements.txt    # Python 의존성 파일
└── README.md          # 이 문서
```

## 📝 코드 상세 설명

### app.py 구조

#### 1. 라이브러리 임포트
```python
from langchain.chat_models import init_chat_model
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
import streamlit as st
import os
```
- LangChain을 통한 LLM 모델 초기화 및 프롬프트 관리
- Streamlit을 통한 웹 인터페이스 구성
- OS 환경변수 설정을 위한 모듈

#### 2. 페이지 타이틀
```python
st.title("인공지능 시인")
```
웹 페이지의 메인 타이틀을 설정합니다.

#### 3. 사이드바 - API 키 입력
```python
with st.sidebar:
    st.header("설정")
    api_key = st.text_input("OpenAI API Key를 입력하세요:", 
                           type="password", 
                           help="sk-로 시작하는 OpenAI API 키를 입력하세요.")
    
    if api_key:
        st.success("API 키가 입력되었습니다.")
    else:
        st.warning("API 키를 입력해주세요.")
```
- 사이드바에 "설정" 섹션 생성
- 비밀번호 입력 필드로 API 키 안전하게 수집
- 입력 여부에 따른 시각적 피드백 제공

#### 4. 메인 화면 - 주제 입력
```python
content = st.text_input("시의 주제를 입력하세요.")
```
사용자가 시를 작성할 주제를 입력받습니다.

#### 5. 시 작성 요청 버튼 및 처리 로직

##### 입력값 검증
```python
if not api_key:
    st.error("먼저 사이드바에서 OpenAI API 키를 입력해주세요.")
elif not content:
    st.error("시의 주제를 입력해주세요.")
```
- API 키와 주제 입력 여부 확인
- 누락 시 에러 메시지 표시

##### LLM 초기화 및 프롬프트 설정
```python
os.environ['OPENAI_API_KEY'] = api_key

llm = init_chat_model("gpt-4o-mini", model_provider="openai")

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant that writes beautiful Korean poetry."),
    ("user", "{input}")
])
```
- 환경변수에 API 키 설정
- GPT-4o-mini 모델 초기화
- 시스템 프롬프트로 "한국 시를 잘 쓰는 어시스턴트" 역할 설정

##### 체인 구성 및 실행
```python
output_parser = StrOutputParser()
chain = prompt | llm | output_parser

result = chain.invoke({"input": f"{content}에 대한 아름다운 시를 써 줘"})
```
- LangChain의 LCEL(LangChain Expression Language) 문법으로 체인 구성
- 프롬프트 → LLM → 문자열 파싱의 파이프라인
- 주제를 포함한 프롬프트로 시 생성 요청

##### 결과 출력
```python
st.markdown("### 생성된 시")
st.markdown(f"**주제: {content}**")
st.markdown("---")
st.write(result)
```
- Markdown 형식으로 제목, 주제, 구분선 표시
- 생성된 시의 내용 출력

##### 에러 처리
```python
except Exception as e:
    st.error(f"오류가 발생했습니다: {str(e)}")
    if "api" in str(e).lower() or "key" in str(e).lower():
        st.error("API 키가 올바르지 않거나 권한이 없습니다...")
```
- 모든 예외 상황 캐치 및 사용자 친화적 에러 메시지 제공
- API 관련 에러에 대한 추가 안내

## 🚀 설치 및 실행

### 1. 사전 요구사항
- Python 3.8 이상
- OpenAI API 키 (https://platform.openai.com/api-keys)

### 2. 설치 방법

```bash
# 저장소 클론
git clone <repository-url>
cd project

# 가상환경 생성 (권장)
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 의존성 설치
pip install -r requirements.txt
```

### 3. 실행 방법

```bash
streamlit run app.py
```

- 브라우저에서 자동으로 `http://localhost:8501` 열림
- 사이드바에서 OpenAI API 키 입력
- 시의 주제 입력 후 "시 작성 요청하기" 버튼 클릭

## 📋 requirements.txt 분석

### 핵심 의존성 (Core Dependencies)

**LangChain 관련 (7개)**
- `langchain`: 메인 프레임워크
- `langchain-core`: LLM 인터페이스
- `langchain-openai`: OpenAI 통합
- `langgraph`, `langgraph-checkpoint`, `langgraph-prebuilt`, `langgraph-sdk`: 워크플로우 관리

**API 통신 (4개)**
- `openai`: OpenAI API 클라이언트
- `httpx`, `httpcore`: HTTP 통신
- `requests`: HTTP 라이브러리

**데이터 처리 (5개)**
- `pydantic`: 데이터 검증
- `orjson`, `ormsgpack`: JSON 직렬화
- `tiktoken`: 토큰 카운팅
- `xxhash`: 해싱

**유틸리티 (10개)**
- `python-dotenv`: 환경 변수 로딩
- `packaging`, `typing-extensions`: 패키지 관리
- `tqdm`: 진행률 표시
- `tenacity`: 재시도 로직
- 외 기타 지원 라이브러리

## 💡 사용 예시

### 예제 1: 봄에 대한 시

**입력**: 봄
**생성된 시 예상 결과**:
```
봄날의 햇빛이 소복이 내려와
겨울의 차가운 땅을 살살 감싸네
...
```

### 예제 2: 사랑에 대한 시

**입력**: 사랑
**생성된 시 예상 결과**:
```
그대의 눈빛 속에
온 세상이 빛나는 것 같아
...
```

## ⚙️ 커스터마이징 가이드

### 모델 변경
```python
# gpt-4o-mini 대신 다른 모델 사용
llm = init_chat_model("gpt-4", model_provider="openai")
```

### 프롬프트 수정
```python
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a professional poet writing haiku."),
    ("user", "{input}")
])
```

### 결과 형식 변경
```python
# 특정 형식의 시 생성 요청
result = chain.invoke({
    "input": f"{content}에 대한 5행 시를 써 줘"
})
```

## 🔐 보안 주의사항

1. **API 키 관리**
   - 절대 코드에 API 키를 하드코딩하지 마세요
   - `.env` 파일 사용 시 `.gitignore`에 추가
   - 프로덕션 환경에서는 환경 변수 또는 시크릿 관리 서비스 사용

2. **API 키 재설정**
   - 실수로 노출된 경우 OpenAI 대시보드에서 즉시 재설정

## 🐛 문제 해결

### API 키 오류
```
API 키가 올바르지 않거나 권한이 없습니다.
```
**해결방법**: OpenAI 대시보드에서 API 키 확인 및 활성 상태 확인

### 모델을 찾을 수 없음
```
Model 'gpt-4o-mini' not found
```
**해결방법**: OpenAI 계정의 API 접근 권한 확인 또는 다른 모델 사용

### Streamlit 포트 충돌
```
Port 8501 is already in use
```
**해결방법**:
```bash
streamlit run app.py --server.port 8502
```

## 📊 성능 최적화 팁

1. **캐싱 활용**: 동일 주제의 중복 요청 방지
```python
@st.cache_data
def generate_poem(topic):
    # 시 생성 로직
    pass
```

2. **응답 시간 개선**: 더 빠른 모델 사용 고려
```python
llm = init_chat_model("gpt-3.5-turbo", model_provider="openai")
```

## 🌐 배포 옵션

### Streamlit Cloud 배포
```bash
# GitHub에 코드 푸시 후
# https://share.streamlit.io에서 배포
```

### Heroku 배포
```bash
git push heroku main
```

### Docker 배포
```bash
docker build -t ai-poet .
docker run -p 8501:8501 ai-poet
```

## 📚 참고 자료

- [Streamlit 공식 문서](https://docs.streamlit.io)
- [LangChain 공식 문서](https://python.langchain.com)
- [OpenAI API 문서](https://platform.openai.com/docs)

## 📝 라이선스

이 프로젝트는 MIT 라이선스를 따릅니다.

## 👤 작성자

- 프로젝트명: 인공지능 시인 (AI Poet)
- 기반 기술: OpenAI GPT-4o-mini + LangChain + Streamlit

## 🔄 향후 개선 예정 사항

- [ ] 사용자가 시의 형식 선택 기능 (자유시, 정형시, 하이쿠 등)
- [ ] 생성 이력 저장 기능
- [ ] 여러 언어 지원 (영어, 중국어 등)
- [ ] 시의 음성 낭송 기능
- [ ] 생성된 시에 대한 평점 및 공유 기능
- [ ] 고급 프롬프트 커스터마이징 옵션

---

**마지막 업데이트**: 2024년
**버전**: 1.0.0
