# The Work That Comes With It

**사면 생기는 일** — See the maintenance before you buy.

## 소개

“알아서 해 준다”는 가전을 사기 전에, 제품별로 사람이 직접 해야 하는 관리 일을 미리 보여 주는 서비스입니다. GenRank.com의 AI 답변에 언급된 제품과 제조사 설명서의 관리 안내를 연결해 연간 관리 횟수와 일정을 비교하는 것을 목표로 합니다.

> GenRank.com 순위는 제품의 품질이나 판매 순위가 아니라, 측정한 AI 답변에서 제품이 언급된 정도를 나타냅니다.

## 현재 상태

이 저장소는 초기 Next.js 프로젝트입니다. GenRank API 연동, 설명서 데이터, 관리 일정 계산, 캘린더 내보내기 기능은 아직 구현되지 않았습니다.

## 계획된 기능

- 로봇청소기 추천 질문에서 GenRank API로 실제 답변과 언급된 제품을 가져옵니다.
- 모델명이 확인된 제품만 제조사 설명서와 연결합니다.
- 사용 빈도에 따라 관리 항목과 연간 횟수를 계산합니다.
- 제품별 관리 횟수와 예상 시간을 비교하고, 일정 파일(`.ics`)로 저장합니다.
- 설명서에서 확인되지 않은 내용은 추정하지 않고 별도로 표시합니다.

첫 버전은 설명서 근거를 확인한 로봇청소기 3~4개 모델을 대상으로 합니다. 공기청정기와 가습기는 모델명과 관리 근거를 충분히 확인한 뒤 추가합니다.

## 데이터 출처

- [GenRank 로봇청소기 질문 결과](https://www.genrank.com/ko-kr/q/home-vacuums-best-robot-vacuum)
- [GenRank API 문서](https://www.genrank.com/data/api)
- 제품별 제조사 설명서: 모델 조사 후 각 제품 페이지에 출처를 추가합니다.

예정된 GenRank API 경로:

```text
GET /api/v2/questions/home-vacuums-best-robot-vacuum/results?language=ko
```

## 로컬 실행

```bash
npm install
npm run dev
```

브라우저에서 `http://localhost:3000`을 엽니다.

## API 키

GenRank API 키는 서버에서만 사용합니다. 키를 코드, 화면, README, 공개 저장소에 넣지 마세요. 로컬 개발용 키는 `.env.local`에 보관하고 GitHub에 올리지 않습니다.

## 사용 기술

- Next.js App Router
- TypeScript
- Tailwind CSS
