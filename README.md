# Local LLM + Local RAG Hands-on Lab Guide (Windows)

A practical, beginner-friendly lab for building a **fully local** LLM + RAG application on Windows without cloud quota dependency.  
This guide walks you through setup, indexing, retrieval, and answer generation with clear, reproducible steps.  
By the end, you will run a working local RAG chatbot using Foundry Local, ChromaDB, and Python.

## Who This Guide Is For

- New hires and junior engineers with limited AI/LLM experience  
- Solution engineers preparing internal demos or customer-facing technical walkthroughs  
- Teams that need a quota-free, privacy-friendly local development workflow

## Quick Start (Table of Contents)

- [0. What You Will Build in This Lab](#0-이-문서로-무엇을-하게-되나요)
- [1. Lab Architecture Overview](#1-전체-실습-아키텍처-쉽게-이해하기)
- [2. Prerequisites](#2-사전-준비사항)
- [3. Folder Setup and Core Tool Installation](#3-폴더-준비-및-기본-도구-설치)
- [4. Install Foundry Local and Verify Model Runtime](#4-foundry-local-설치-및-모델-실행-확인)
- [5. Create Python Virtual Environment and Install Packages](#5-python-가상환경-및-패키지-설치)
- [6. Create Project Files](#6-프로젝트-파일-생성)
- [7. Write the Code](#7-코드-작성)
- [8. Runbook (Follow in Order)](#8-실행-절차-중요-순서대로)
- [9. Validation Checklist](#9-결과-확인-체크리스트)
- [10. Common Errors and Fixes](#10-신입이-가장-많이-겪는-오류와-해결법)
- [11. Optional Extension Tasks](#11-실습-확장-과제-선택)
- [12. Security and Operations Notes](#12-운영보안-관점-주의사항)
- [13. Quick Re-run Commands](#13-빠른-재실행-요약-다음날-복습용)
- [14. Lab Completion Criteria](#14-완료-기준-hands-on-종료)
- [Appendix A. Using VS Code](#부록-a-vs-code로-진행하는-방법)
- [Appendix B. Using Jupyter Notebook](#부록-b-jupyter-notebook-버전으로-바꾸고-싶다면)

> 목표: Azure quota 없이도 **로컬 PC에서 LLM + RAG를 직접 구현**하고, 챗봇 형태로 질의응답까지 완성

---

## 0. 이 문서로 무엇을 하게 되나요?

이 실습이 끝나면 아래를 할 수 있습니다.

1. 로컬 환경(Windows)에 개발 도구 설치
2. Foundry Local에서 로컬 LLM 실행
3. 문서를 벡터화(Embedding)해서 로컬 벡터DB(Chroma)에 저장
4. 질문 시 관련 문서 검색 + LLM 답변 생성(RAG)
5. 간단한 CLI 챗봇으로 동작 확인

---

## 1. 전체 실습 아키텍처 (쉽게 이해하기)

질문 → (1) 임베딩 모델로 질문 벡터화 → (2) Chroma에서 유사 문서 검색 →  
(3) 검색 문서를 프롬프트에 넣어 LLM 호출 → (4) 근거 기반 답변 생성

구성요소:

- **LLM 서버**: Foundry Local (`phi-4` 예시)
- **임베딩 모델**: `sentence-transformers/all-MiniLM-L6-v2`
- **벡터 저장소**: ChromaDB (로컬 파일 저장)
- **앱 코드**: Python

---

## 2. 사전 준비사항

## 필수

- Windows 11 권장
- 관리자 권한이 있는 PowerShell 사용 가능
- 인터넷 연결 (초기 설치/모델 다운로드 시 필요)
- 디스크 여유 공간 최소 15GB 권장

## 선택(권장)

- VS Code 설치 (노트북/코드 편집 편리)

---

## 3. 폴더 준비 및 기본 도구 설치

아래 명령은 **PowerShell**에서 실행합니다.

```powershell
# 1) 실습 폴더 생성
New-Item -ItemType Directory -Path C:\Lab\local-rag -Force
Set-Location C:\Lab\local-rag

# 2) uv 설치
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# 3) PowerShell 창을 닫고 새로 열기 후 확인
uv --version
```

> `uv`가 인식되지 않으면 PowerShell 재시작 또는 재로그인 후 다시 확인하세요.

---

## 4. Foundry Local 설치 및 모델 실행 확인

```powershell
# 1) Foundry Local 설치
winget install Microsoft.FoundryLocal

# 2) 새 PowerShell 열기 후 버전 확인
foundry --version

# 3) 사용 가능한 모델 목록 확인
foundry model list

# 4) 모델 다운로드 (5)항 실행 시, 자동으로 다운로드 되기에 본 단계는 생략 가능)
foundry model download phi-4-mini

# 5) 모델 로드 (백그라운드 서버에 올리기)
foundry model load phi-4-mini

# 4) 대화 시작 (LLM 실행)
foundry run phi-4-mini
# 또는
foundry chat phi-4-mini
```

성공 기준:

- 터미널에서 모델이 로드되고 입력 대기 상태가 됨
- 이 창은 **계속 켜둡니다** (LLM 서버 역할)

---

## 5. Python 가상환경 및 패키지 설치

**새 PowerShell 창**을 하나 더 열고 실행:

```powershell
Set-Location C:\Lab\local-rag

# 1) 가상환경 생성/활성화
uv venv
.\.venv\Scripts\activate

# 2) 패키지 설치
uv pip install openai python-dotenv chromadb sentence-transformers jupyterlab ipykernel

# 3) Jupyter 커널 등록
python -m ipykernel install --user --name=.venv --display-name "Python (.venv)"
```

---

## 6. 프로젝트 파일 생성

아래 구조를 만듭니다.

```text
C:\Lab\local-rag
 ├─ .env
 ├─ data
 │   └─ health_tips.txt
 ├─ src
 │   ├─ 01_build_index.py
 │   ├─ 02_chat_rag.py
 │   └─ utils.py
 └─ chroma_db
```

## 6-1) `.env` 생성

`C:\Lab\local-rag\.env`

```env
LOCAL_OPENAI_BASE_URL=http://localhost:5272/v1
LOCAL_OPENAI_API_KEY=not-needed
LOCAL_CHAT_MODEL=phi-4
LOCAL_EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
CHROMA_DIR=C:\Lab\local-rag\chroma_db
CHROMA_COLLECTION=healthtips
```

## 6-2) 데이터 파일 생성

`C:\Lab\local-rag\data\health_tips.txt`

```text
규칙적인 유산소 운동은 심폐 지구력 향상에 도움이 된다.
근력 운동은 주 2~3회로 시작하고 점진적으로 강도를 높이는 것이 좋다.
수면은 하루 7~9시간을 권장하며, 근육 회복과 집중력에 중요하다.
수분 섭취는 활동량에 따라 늘려야 하며, 운동 전후 충분한 물 섭취가 필요하다.
균형 잡힌 식단은 단백질, 복합탄수화물, 건강한 지방, 채소를 포함해야 한다.
무리한 다이어트보다 지속 가능한 식습관 변화가 장기적으로 효과적이다.
초보자는 스트레칭과 워밍업으로 부상 위험을 낮출 수 있다.
```

---

## 7. 코드 작성

## 7-1) `src\utils.py`

```python
import os
from pathlib import Path
from dotenv import load_dotenv
from openai import OpenAI
from sentence_transformers import SentenceTransformer
import chromadb


def load_config():
    base_dir = Path(__file__).resolve().parent.parent
    load_dotenv(base_dir / ".env")
    return {
        "base_url": os.getenv("LOCAL_OPENAI_BASE_URL", "http://localhost:5272/v1"),
        "api_key": os.getenv("LOCAL_OPENAI_API_KEY", "not-needed"),
        "chat_model": os.getenv("LOCAL_CHAT_MODEL", "phi-4"),
        "embedding_model": os.getenv(
            "LOCAL_EMBEDDING_MODEL", "sentence-transformers/all-MiniLM-L6-v2"
        ),
        "chroma_dir": os.getenv("CHROMA_DIR", str(base_dir / "chroma_db")),
        "collection": os.getenv("CHROMA_COLLECTION", "healthtips"),
    }


def get_openai_client(cfg):
    return OpenAI(base_url=cfg["base_url"], api_key=cfg["api_key"])


def get_embedder(cfg):
    return SentenceTransformer(cfg["embedding_model"])


def get_chroma_collection(cfg):
    chroma_client = chromadb.PersistentClient(path=cfg["chroma_dir"])
    return chroma_client.get_or_create_collection(name=cfg["collection"])
```

## 7-2) `src\01_build_index.py`

```python
from pathlib import Path
from utils import load_config, get_embedder, get_chroma_collection


def split_lines(text: str):
    return [line.strip() for line in text.splitlines() if line.strip()]


def main():
    cfg = load_config()
    embedder = get_embedder(cfg)
    collection = get_chroma_collection(cfg)

    data_file = Path(__file__).resolve().parent.parent / "data" / "health_tips.txt"
    raw_text = data_file.read_text(encoding="utf-8")
    docs = split_lines(raw_text)

    ids = [f"doc-{i+1}" for i in range(len(docs))]
    embs = embedder.encode(docs).tolist()

    # 컬렉션 중복 방지: 기존 데이터 삭제 후 재적재
    existing = collection.get()
    if existing and existing.get("ids"):
        collection.delete(ids=existing["ids"])

    collection.add(ids=ids, documents=docs, embeddings=embs)
    print(f"Indexed {len(docs)} documents into Chroma collection '{cfg['collection']}'.")


if __name__ == "__main__":
    main()
```

## 7-3) `src\02_chat_rag.py`

```python
from utils import load_config, get_openai_client, get_embedder, get_chroma_collection


SYSTEM_PROMPT = """당신은 건강/운동 도우미입니다.
반드시 제공된 context에 근거해 답변하세요.
근거가 부족하면 모른다고 말하고 추가 정보를 요청하세요.
의학적 진단/처방은 하지 말고 일반 정보만 제공하세요."""


def retrieve_context(question, embedder, collection, top_k=3):
    q_emb = embedder.encode([question]).tolist()[0]
    result = collection.query(query_embeddings=[q_emb], n_results=top_k)
    docs = result.get("documents", [[]])[0]
    return docs


def ask_rag(question, client, model, embedder, collection):
    docs = retrieve_context(question, embedder, collection, top_k=3)
    context = "\n".join([f"- {d}" for d in docs]) if docs else "(no context)"

    user_prompt = f"""질문: {question}

context:
{context}

지시:
1) context 기반으로 답변
2) 한국어로 답변
3) 마지막 줄에 '참고 근거:' 섹션으로 사용한 핵심 문장 요약"""

    response = client.chat.completions.create(
        model=model,
        messages=[
            {"role": "system", "content": SYSTEM_PROMPT},
            {"role": "user", "content": user_prompt},
        ],
        temperature=0.2,
    )
    return response.choices[0].message.content


def main():
    cfg = load_config()
    client = get_openai_client(cfg)
    embedder = get_embedder(cfg)
    collection = get_chroma_collection(cfg)

    print("Local RAG Chat 시작. 종료하려면 exit 입력")
    while True:
        question = input("\n질문> ").strip()
        if question.lower() in {"exit", "quit"}:
            print("종료합니다.")
            break
        if not question:
            continue

        answer = ask_rag(
            question=question,
            client=client,
            model=cfg["chat_model"],
            embedder=embedder,
            collection=collection,
        )
        print("\n답변:\n", answer)


if __name__ == "__main__":
    main()
```

---

## 8. 실행 절차 (중요: 순서대로)

## Step A. Foundry Local 모델 실행 상태 유지

첫 번째 PowerShell 창에서:

```powershell
foundry model run phi-4
```

## Step B. 인덱스 생성

두 번째 PowerShell 창에서:

```powershell
Set-Location C:\Lab\local-rag
.\.venv\Scripts\activate
python .\src\01_build_index.py
```

성공 메시지 예:

```text
Indexed 7 documents into Chroma collection 'healthtips'.
```

## Step C. 챗봇 실행

```powershell
python .\src\02_chat_rag.py
```

질문 예시:

- `운동 초보자가 부상 줄이려면?`
- `근육 회복을 위해 가장 중요한 생활습관은?`
- `균형 잡힌 식단 핵심을 알려줘`

---

## 9. 결과 확인 체크리스트

아래가 되면 실습 성공입니다.

1. `01_build_index.py`가 오류 없이 종료됨
2. `02_chat_rag.py`에서 질문에 한국어 답변 생성됨
3. 답변 마지막에 `참고 근거:` 형식으로 근거 요약이 보임
4. `C:\Lab\local-rag\chroma_db` 폴더가 생성됨

---

## 10. 신입이 가장 많이 겪는 오류와 해결법

## 오류 1) `uv : ... not recognized`

원인: PATH 미반영  
해결:

1. PowerShell 완전 종료 후 재실행
2. `uv --version` 재확인

## 오류 2) `foundry : ... not recognized`

원인: 설치 후 PATH 미반영  
해결:

1. `winget install Microsoft.FoundryLocal` 재확인
2. 새 터미널에서 `foundry --version`

## 오류 3) 모델 호출 실패 (`connection refused`)

원인: Foundry Local 모델 미실행  
해결:

1. 별도 창에서 `foundry model run phi-4` 실행
2. 해당 창 종료하지 않기

## 오류 4) 임베딩 모델 다운로드 지연

원인: 최초 실행 시 모델 다운로드 필요  
해결:

- 네트워크 안정 상태에서 1회 완료 후 재시도

## 오류 5) 한글 깨짐

해결:

```powershell
chcp 65001
```

---

## 11. 실습 확장 과제 (선택)

1. `health_tips.txt`를 100개 문장으로 확장해 검색 정확도 비교
2. `top_k`를 3 → 5로 바꿔 답변 품질 변화 확인
3. 프롬프트에 답변 형식(표/목록) 강제
4. 질의 로그를 파일(`logs\chat.log`)에 저장

---

## 12. 운영/보안 관점 주의사항

- 로컬 실습 데이터라도 민감정보(주민번호/계좌번호 등) 입력 금지
- 의료 조언은 일반 정보 수준으로 제한
- 사내 데모 시 “의료 진단이 아닌 참고 정보” 문구 유지

---

## 13. 빠른 재실행 요약 (다음날 복습용)

```powershell
# 창1
Set-Location C:\Lab\local-rag
foundry model run phi-4

# 창2
Set-Location C:\Lab\local-rag
.\.venv\Scripts\activate
python .\src\01_build_index.py
python .\src\02_chat_rag.py
```

---

## 14. 완료 기준 (Hands-on 종료)

아래 3가지를 캡처하면 교육 완료로 인정:

1. `foundry model run phi-4` 실행 화면
2. `Indexed N documents...` 로그
3. RAG 질문/답변 2건 이상 결과 화면

---

## 부록 A. VS Code로 진행하는 방법

1. VS Code 열기 → `C:\Lab\local-rag` 폴더 Open
2. Terminal에서 `.\.venv\Scripts\activate`
3. Python Interpreter를 `.venv`로 선택
4. `Run Python File`로 `01_build_index.py`, `02_chat_rag.py` 실행

---

## 부록 B. Jupyter Notebook 버전으로 바꾸고 싶다면

1. `jupyter lab` 실행
2. 새 Notebook 생성 (커널: `Python (.venv)`)
3. 코드 셀을 `utils`, 인덱싱, 챗 순서로 분리
4. 셀 실행 순서 관리:
   - 환경 로드
   - 임베딩/Chroma 초기화
   - 인덱싱
   - 질의 함수
   - 테스트 질문

---

이 문서는 **“Azure quota 없이 로컬에서 LLM+RAG를 끝까지 구현”**하는 데 초점을 맞춘 교육용 가이드입니다.
