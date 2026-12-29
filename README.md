# STT QC Pipeline | 보이스피싱 음성인식 검수

**2026.07–2026.10 · EXEM × ASAC 기업연계 프로젝트**

Whisper 음성인식 결과의 오류 의심 구간을 먼저 추출하고, 화자 구분·검수 범위 결정·사람 검토를 연결해 후속 AI 분석에 사용할 신뢰도 높은 데이터를 구축하는 품질관리 파이프라인입니다.

[![STT QC tests](https://github.com/Westzer00/voice-phishing-stt-qc-pipeline/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Westzer00/voice-phishing-stt-qc-pipeline/actions/workflows/tests.yml)

[오류 선별 코드](src/qc_router.py) · [화자 정렬](src/speaker_alignment.py) · [검수 화면](app/review_app.py) · [개인 기여](CONTRIBUTION.md)

## 실제 프로젝트 성과

| 음성 처리 | 오류 의심 구간 | 전체 재검토 대상 | 최종 Gold 데이터셋 |
| :---: | :---: | :---: | :---: |
| **509건** | **5,152개** | **37건** | **398건** |
| STT 실제 처리 건수 | 자동 선별 후보 | 구간만으로 판단하기 어려운 통화 | **개인 단독 구축** |

*5,152개는 검수 후보이지 확정 오류 수가 아닙니다. 398건은 원음 대조·수정·검수·정제 후 확정한 통화 데이터셋이며, 후보 수와 단위가 다릅니다. 후속 RAG/LLM 워크플로우는 팀 공동 개발입니다.*

## 01. 해결한 문제

Whisper 신뢰도가 높게 표시된 문장이어도 기관명, 금액, 금융용어 등이 잘못 인식되는 경우가 있었습니다. 이러한 오류가 이후 검색·분류·생성까지 전파될 수 있어, 모델이 낸 신뢰도만으로 확정하지 않고 확인이 필요한 구간을 먼저 찾는 방식을 선택했습니다.

### 전체 파이프라인

```mermaid
flowchart LR
    A["음성"] --> B["Whisper large-v3"]
    A --> C["NeMo 화자 구분"]
    B --> D["오류 후보 선별"]
    B --> E["단어별 화자 정렬"]
    C --> E
    D --> F["검수 범위 결정"]
    E --> G["사람 검토"]
    F --> G
    G --> H["검수·정제 결과"]
```

[전체 아키텍처](docs/architecture.md)

## 02. 개인 담당 및 구현

| 기능 | 구현 원리 | 실제 코드 |
| --- | --- | --- |
| 오류 의심 구간 선별 | 신뢰도·반복·무음·중요 표현 등 조합 | [flags_for_segment · route_segments](src/qc_router.py) |
| 시간 구간 병합 | 인접한 후보와 앞뒤 맥락을 묶어 검수 구간 생성 | [merge_spans](src/qc_router.py) |
| 화자 정렬 | Whisper 단어 시간과 NeMo 화자 구간의 overlap | [speaker_alignment.py](src/speaker_alignment.py) |
| 검수 범위 | LOCAL / MULTI_LOCAL / FULL로 확인 범위 분류 | [review_planner.py](src/review_planner.py) |
| 검수 화면 및 기록 | 검수 화면 개발 참여 및 사람 판정·수정 기록 관리 | [review_app.py](app/review_app.py) · [review_records.py](src/review_records.py) |
| NeMo 실행 보조 및 결과 파싱 | WAV 검증, manifest, RTTM 처리 | [nemo_diarization.py](src/nemo_diarization.py) |

## 03. 실제 실행 예제

Python 3.11 이상. 원음·실제 전사 데이터 없이 저장소의 합성 샘플로 실행할 수 있습니다.

```bash
python -m pip install -r requirements.txt
python -m src.qc_router examples/sample_asr.json
python -m src.speaker_alignment examples/sample_asr.json examples/sample_diarization.json
python -m pytest -q
```

합성 샘플을 선별기에 전달했을 때 반환되는 결과 일부입니다. 검수 시간 범위, 해당 segment ID와 판정 이유를 함께 제공하므로 사람이 확인할 근거를 볼 수 있습니다.

```json
{
  "start_sec": 6.0,
  "end_sec": 21.2,
  "reasons": [
    "CRITICAL_TERM_LOWCONF",
    "LOW_SEG_LOGPROB",
    "LOW_WORD_CONF"
  ],
  "segment_ids": [1, 2]
}
```

*합성 예제 출력의 일부이며 실제 통화나 성능 측정 결과가 아닙니다.*

### Streamlit 사람 검토 화면

```bash
streamlit run app/review_app.py
```

합성 전사 및 검수 계획을 화면에 표시하고 판정·수정 문장을 세션에 보관해 JSON으로 내려받을 수 있습니다. 실제 프로젝트에서 사용한 원음 구간 비교, ffmpeg 구간 추출, 자동 저장 기능과 달리 **공개 데모에는 실제 음성 재생 및 서버 저장 기능이 없습니다.**

[검수 기록 코드](src/review_records.py) · [UI 테스트](tests/test_streamlit_app.py)

## 04. 설계에서 중요했던 판단

### 신뢰도 하나로 오류를 확정하지 않기

| 선별 신호 | 확인 목적 |
| --- | --- |
| Segment log-probability | 전체 발화 신뢰도 저하 |
| Compression ratio / Repetition | 반복·환각 가능성 |
| No-speech probability | 무음·비음성 구간의 텍스트 생성 |
| Word confidence | 낮은 신뢰도 단어 확인 |
| Critical-term check | 숫자·금액·기관 표현이 있는 발화에서 낮은 신뢰도 단어가 공존하는 경우 우선 검수 |
| Segment length | 과도하게 긴 구간 |

중요 표현 자체가 틀렸다고 확정하는 규칙은 아닙니다. 확인이 필요한 후보를 놓치지 않기 위한 보수적 기준입니다. [QC 규칙 상세](docs/qc-rules.md)

### Segment가 아닌 단어별 화자 정렬

단어 timestamp와 diarization interval의 실제 overlap을 이용합니다. 시간 경계가 조금 어긋나면 단어 중간 시점 기준 0.5초 이내의 가장 가까운 구간을 fallback으로 사용하고, 음수·역전·비유한 시간값은 오류 처리합니다. [화자 정렬 코드](src/speaker_alignment.py)

### 사람이 전체 통화를 듣는 경우를 구분

| 범위 | 설명 |
| --- | --- |
| LOCAL | 짧은 한 구간 확인 |
| MULTI_LOCAL | 서로 떨어진 여러 구간 확인 |
| FULL | 전체 통화의 구조를 확인해야 하는 경우 |

가까운 issue는 하나로 병합하고, 전체 청취는 보수적으로 지정합니다. [검수 계획 코드](src/review_planner.py)

<details>
<summary>NeMo 화자 구분 구성</summary>

- 16 kHz mono WAV validation, inference manifest 생성
- oracle speaker count 사용 안 함, max speaker 8
- RAM-safe worker / batch 설정 및 RTTM parsing
- 실제 NeMo 추론은 모델 checkpoint 및 telephonic diarization config를 별도 준비해야 합니다.

</details>

## 05. 검증 및 공개 범위

**기술:** Python · Whisper large-v3 · NeMo · Streamlit · pandas · pytest · GitHub Actions

자동 테스트는 합성 데이터에서 후보 선별·시간 구간 병합·화자 정렬·검수 기록·RTTM 파싱·Streamlit 화면 동작을 확인합니다. 실제 음성 인식 정확도 또는 오류 감소율을 재현하거나 보장하지 않습니다.

- [자동 테스트](tests/) · [테스트 실행 결과](https://github.com/Westzer00/voice-phishing-stt-qc-pipeline/actions)
- [기여 내역](CONTRIBUTION.md) · [설계 구조](docs/architecture.md) · [공개 범위](docs/public-release-notes.md) · [변경 기록](docs/change-log.md)
- 실제 통화·전사·개인정보·원본 corpus·서버 주소·비공개 프롬프트와 팀 전체 코드는 포함하지 않습니다.
