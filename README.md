# 🎬 영상공장 (Video Factory)

**클로드에게 영상 편집을 직접 시키지 마세요. 도구를 쓰게 하면 토큰도 줄고 훨씬 효율적입니다.**

녹화본 하나, 글 하나, 줄거리 한 단락 → 바로 올릴 수 있는 유튜브 영상.  
편집·자막·목소리·버튜버 캐릭터·AI 영상·예약 업로드까지 한 창에서, 전부 내 PC 그래픽카드로 돌아가는 Windows 1인 영상 제작 앱입니다.

![영상공장](https://public-files.gumroad.com/pkcza9p0z7yyiyw3lbiexpcn7mik)

> 🚀 **판매 중 (선착순 30명 얼리버드 할인)**
> - **Gumroad (글로벌 / 카드·PayPal):** https://rlawndude8.gumroad.com/l/video-factory
> - **BOOTH (일본 / 엔화):** https://nomed.booth.pm/items/9180355
> - **크몽 (국내 원화):** https://kmong.com/gig/910095
> - **가격·기능 안내 / 게시판 / FAQ (한·영·일):** https://video-factory.ggosuni.workers.dev/
>
> 이 저장소는 **소개·문의 페이지**입니다. 설치 파일과 소스 코드는 위 판매처에서 받으실 수 있습니다.

---

## ▶ 풀 소개 영상 (YouTube)

- **한국어 (4분):** https://youtu.be/FdC3A5O-0TI
- **English (5 min):** https://youtu.be/xhZDerK2RdA
- **日本語 (5分):** https://youtu.be/BCsP5U91OG0
- 짧은 앱 시연 클립: [한국어](demo/VideoFactory_demo_ko.mp4) · [English](demo/VideoFactory_demo_en.mp4) · [日本語](demo/VideoFactory_demo_ja.mp4)

---

## 왜 만들었나 — 편집은 도구가, 대본·지시만 AI가

영상을 꾸준히 올리려면 비용이 쌓입니다. 편집 외주는 편마다, AI 영상 서비스는 샷마다 과금되고, Claude에게 편집 과정을 매번 직접 짜게 하면 토큰만 늘고 결과도 흔들립니다. **내 PC에서 · 비용을 줄이고 · 시행착오를 줄이며** 영상을 꾸준히 뽑기 위해 만든 프로그램입니다.

**① 로컬 처리로 추가 과금 최소화**
- AI 영상·목소리·음성 인식·자막·컷 편집이 모두 내 PC 그래픽카드에서 돌아갑니다. 장면이나 대사 한 줄을 다시 뽑아도 앱·클라우드 렌더 추가 비용이 들지 않습니다(Claude 계정 요금·전기료 별도).
- 프로그램은 **1회 구매·구독 없음**입니다.

**② 오래 걸리는 작업 전 사전 검증**
- 대본은 점수 미달 시 자동 재작성합니다.
- AI 드라마는 몇 시간 걸리는 영상 렌더 전에 **사진 스토리보드**로 구도·얼굴을 먼저 확인하고, 이상한 샷만 골라 다시 뽑습니다.

**③ 토큰 절약 구조**
- 무거운 영상·음성·편집 처리는 내 PC 도구가 맡고, Claude는 대본·기획과 도구 호출 지시만 담당합니다.
- 개발 중 1회 호출당 49만 토큰이 새던 설정·MCP 일괄 로딩을 막아 1,400 토큰 수준으로 줄였고, 작업별 토큰 사용량을 기록합니다.

---

## 주요 기능 한눈에 보기

| 기능 | 넣는 것 | 나오는 것 |
|---|---|---|
| 🎮 **통편 (녹화본 자동 편집)** | 게임 녹화본 · 방송 VOD | 무음 컷 · 자막(SRT) · 쇼츠 여러 편 · 썸네일 · 제목·설명·챕터 (치지직·유튜브 채팅 급증 구간 우선 추천) |
| 🏆 **POTG 탐지** | 탐지된 모든 PC 게임 녹화본·지원 리플레이 | 하이라이트 구간 자동 채점·시간 탐지 및 클립 자동 편집 |
| 📰 **쇼츠 공장 & 버츄얼 진행** | 커뮤니티 글 · 뉴스 기사 | 대본·더빙·자막·모션 그래픽 + **VTube Studio / Warudo / VSeeFace** 연동 캐릭터 진행·끝 총평 |
| 🎞 **AI 드라마** | 줄거리 한 단락 | 스토리보드 → 인물 시트(샷마다 같은 얼굴 유지) → 사진 스토리보드 확인 → 샷별 AI 영상 → 연기 지시 음성·효과음·BGM·다국어 자막 |

그 밖에 **세션(작업별 Claude 대화창 분리 + 소통방·기억 파일)**, **핫파인더(9개국 급상승 탐색)**, **1~3시간 BGM 플레이리스트**, **밤새 대기열·유튜브/인스타/스레드 예약 업로드**, **성과 분석(CTR·이탈률·제목 A/B)**까지 지원합니다. (앱 UI·제작 언어: 한국어 · English · 日本語)

---

## Claude Code 연동 & 기본 스킬북 5종 (권장 사용법)

모든 기능은 앱 버튼으로도 직접 쓸 수 있지만, **직접 조작하기보다 Claude Code에게 말로 시켜 앱의 도구를 호출해 돌리는 방식을 권장합니다.**

실전 채널 운영에서 다듬은 **스킬(작업 규칙 모음) 5종**이 기본 포함되어 있습니다.
- **카메라 워크** — 촬영감독처럼 샷 크기·앵글·카메라 움직임 결정
- **연기** — 표정·몸짓·대사 톤 지시
- **연출 지시** — 내가 준 지시를 모아 두어 반복 지시 방지
- **효과음** — 합성음 대신 실제 녹음된 효과음 선별
- **편집** — 다시 말한 구간·긴 쉼 컷과 자막·줌 분리 적용

앱 내 **[✉ Claude에게]** 기능으로 화면·로그를 함께 보며 바로 수정할 수 있습니다.

---

## 구성과 가격

| 옵션 | 가격 | 포함 내용 |
|---|---|---|
| **설치판** | **$89** (선착순 30명 얼리버드 $19 할인) / BOOTH ¥10,900(얼리버드) | Windows 설치 파일, 한·영·일 사용 설명서(PDF), 기본 스킬북 5종, 앱 내 업데이트(버전별 체크포인트 보관) |
| **설치판 + 소스** | **+$50** (합계 $139) / BOOTH ¥19,800 | 설치판 구성 전부 + Python 전체 소스(UI·엔진·프롬프트·ComfyUI 워크플로·설치 스크립트), 기술·인수인계 문서, `CLAUDE.md` |

---

## 필요 사양 & 안내

- **OS:** Windows 10/11 64비트 전용 (Mac · Linux 미지원)
- **GPU:** NVIDIA RTX 권장 (**VRAM 16GB 이상은 AI 영상 제작에만 필요**, 쇼츠·통편은 더 낮은 사양에서도 동작)
- **RAM / 저장 공간:** AI 영상 시 RAM **48GB 이상 권장**(12GB GPU는 64GB 이상) · 기본 약 10GB (AI 영상 모델 포함 약 100GB 여유)
- **필수 계정:** 본인 **Claude 유료 구독(Claude Pro / Max · Claude Code)** 또는 **Anthropic API 키** (계정 요금·전기료 별도)
- **AI 모델 고지:** 예시 드라마는 개발 PC에서 제작되었으며, **판매판 기본 영상 모델은 Wan 2.2(Apache-2.0, 상업 이용 가능)**이므로 결과물이 다를 수 있습니다.
- **라이선스 & 환불:** 구매자 1인의 본인 PC 여러 대 설치 가능, 제작한 영상은 상업적 이용·납품 가능(앱·소스 재배포/재판매/SaaS 금지). 디지털 상품 특성상 다운로드 후 단순 변심 환불 불가(결함 시 교환·환불). 구매 후 **1주일간 버그 수정 지원** (`tomcat_777@naver.com`, 소스 직접 수정본 제외).

---

<details>
<summary><b>English Summary</b></summary>

**Stop making Claude edit your videos directly — make it drive local tools instead.**

**Video Factory** is a one-time-purchase Windows desktop app where local GPU tools handle silence cutting, subtitles, voice cloning, VTuber hosts (VTube Studio / Warudo / VSeeFace), POTG highlight detection, and AI drama (ComfyUI + **Wan 2.2**, Apache-2.0), while Claude only writes scripts and calls tools via 5 bundled skills.

- **Full 5-min Walkthrough (YouTube):** https://youtu.be/xhZDerK2RdA
- **Gumroad (Global, early bird for first 30):** https://rlawndude8.gumroad.com/l/video-factory
- **BOOTH (Japan):** https://nomed.booth.pm/items/9180355

**Requirements:** Windows 10/11 64-bit, NVIDIA RTX GPU (16 GB VRAM & 48 GB+ RAM recommended for AI video; lower specs work for Shorts/VOD editing), and your own Claude subscription (Claude Code) or Anthropic API key.

</details>
