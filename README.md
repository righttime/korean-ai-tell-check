<div align="center">

<p align="center"><img src="assets/hero.png" alt="한국어 AI 흔적 판정기" width="640"></p>



# korean-ai-tell-check

**한국어 AI 흔적 판정기** — LLM 없이, 0.1초, 결정적으로 채점합니다.

[🇰🇷 한국어](README.md) · [🇬🇧 English](README.en.md)

</div>

## 왜 만들었나

기존 한국어 humanizer(`epoko77-ai/im-not-ai`, 7,024★)는 **고치기(윤문)** 가 중심입니다.
이 도구는 **판정·점수·배치 감사** 전용입니다.

| | 기존 humanizer | 이 도구 |
|---|---|---|
| 목적 | AI 티를 지운다 | AI 티가 **얼마나 있는지** 채점한다 |
| LLM 필요 | O (여러 번 호출) | **X** — 순수 규칙 + 정규식 |
| 속도 | 수십 초~수 분 | **파일당 0.1초** |
| 결과 위치 | 없음 | **span(문자 위치) + 심각도 + 규칙 ID** |
| 배치 감사 | 부적합 | **폴더 전수 + CI 게이트** |

## 설치

```bash
# ClawHub
openclaw skills install @<owner>/korean-ai-tell-check

# GitHub (직접)
git clone https://github.com/righttime/korean-ai-tell-check.git
node korean-ai-tell-check/skills/korean-ai-tell-check/scripts/check.mjs <파일|폴더>
```

**외부 의존성 없음.** Node 내장 모듈만 사용. 네트워크·API 키·LLM 필요 없음.

## 사용

```bash
node scripts/check.mjs <파일|폴더 ...>          # 사람이 읽는 리포트
node scripts/check.mjs <경로> --json            # 기계용 JSON
node scripts/check.mjs <경로> --min-score 40    # 평균 40 미만 → exit 3
node scripts/check.mjs <경로> --fail-over 60    # 60 초과 문서 존재 → exit 4
```

### 출력 예시

```
검사 12개 · 평균 사람스러움 판정 41.2 / 100 (낮을수록 AI 티가 강함)

🔴  78  docs/보고서.md
     흔적 문자율 12.4% · 31건 · {"A":6,"D":9,"F":8,"H":4}
     [S1] D-1 @124 AI 시그니처 구문 · "결론적으로" D-1 (총 4회)
     [S1] A-1 @88 번역투 · "문제에 대하여" A-1 (총 3회)
     [S2] F-4 @203 과잉 수정 · "핵심적" F-4 (총 5회)
```

### CI 게이트로 쓰기

```yaml
- name: 한국어 AI 흔적 검사
  run: |
    node skills/korean-ai-tell-check/scripts/check.mjs docs/ --fail-over 60
```

종료 코드: `0` 통과 / `2` 인자 오류 / `3` `--min-score` 미달 / `4` `--fail-over` 초과

## 판정 기준

| 점수 | 해석 |
|---|---|
| 0~25 | 사람 글 — 통과 |
| 26~45 | 약간의 AI 티 — 선택적 수정 |
| 46~70 | AI 티 강함 — 수정 권장 |
| 71~100 | AI로 보임 — 필수 수정 |

- **판정 점수** = 심각도 가중 합(S1=5, S2=2, S3=0.5) 을 0~100 으로 정규화
- **흔적 문자율** = 검출된 span 이 차지하는 문자 비율
- **severity** = S1 결정적 / S2 강함 / S3 약함
- **@숫자** = 파일 시작 기준 문자 위치. 그대로 편집하면 됨

## 규칙 10대분류 (A~J)

| 코드 | 분류 | 예시 |
|---|---|---|
| A | 번역투 | `~에 대하여`, `~를 통해`, `가지고 있다` |
| B | 영어 과용어 | 미번역 영문 용어 남용 |
| C | 구조·서식 | `먼저–반면–결국`, `1) 2) 3)`, `X: Y` 라벨 나열 |
| D | AI 시그니처 구문 | `결론적으로`, `시사하는 바가 크다`, `혁신적`, `~할 때입니다` |
| E | 리듬·문장길이 | 문장 길이 과도한 균일, `~고 있다` 반복, 쉼표 밀도 |
| F | 과잉 수정 | `-성/-적/-화` 명사 남발, `전략적`, 같은 부사 반복 |
| G | 헤징 | `~로 보인다`, `할 가능성이 있을 수 있다`, `양쪽 모두` |
| H | 접속사 스팸 | `또한`, `나아가`, `게다가`, `즉,` |
| I | 더미 명사·어미 | `~한 것이다`, `주목할 점은`, `~해야 한다` 남발 |
| J | 시각 장식 | 문장마다 굵은 글씨, 따옴표 남용, 대시 남용 |

## 장르 가드

기술 문서(코드블록·표·인라인 코드)는 **원래 그런 형태**이므로, 형식상 성립하는 규칙
(나열·라벨·접속어 반복·문장길이·영문 밀도 등)은 기술 문서에서 자동 제외됩니다.

## 실측 분리도

| 표본 | 판정 |
|---|---|
| AI 작성 샘플 (`samples/ai-written.md`) | **100** 🔴 |
| 사람 쓴 샘플 (`samples/hand-written.md`) | **0** 🟢 |
| 실제 프로젝트 README | **18** 🟢 |
| 실제 스킬 문서 | **21** 🟢 |

→ **사람 글은 걸리지 않고 AI 글만 걸립니다.**

## 규칙 출처 / 라이선스

규칙은 [`epoko77-ai/im-not-ai`](https://github.com/epoko77-ai/im-not-ai) 의 `docs/en/taxonomy.md`
(v2.0.1, **MIT**) 에서 가져왔습니다. 한국어 패턴 문자열이 그 프로젝트의 자산입니다.
본 저장소는 그중 **오탐을 줄이도록 임계값을 조정한 큐레이션본**만 사용합니다.
조정 근거와 실측은 [`references/CURATION.md`](skills/korean-ai-tell-check/references/CURATION.md) 참고.

이 저장소 자체는 MIT 입니다.

## 라이선스

MIT
