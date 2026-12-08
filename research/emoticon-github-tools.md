# 이모티콘 제작용 GitHub 자료 모음

- 조사일: 2026-12-08 (GitHub 공개 저장소 검색, ★ = 조사 시점 스타 수)
- ⚠️ 플랫폼 규격(크기·장수·용량)은 저장소 README에 적힌 값이다. 일부 저장소는 "예시값"이라고 직접 밝혔다. 제출 전에 반드시 공식 안내로 확인한다.
  - 카카오: https://emoticonstudio.kakao.com
  - 네이버 OGQ: https://ogqmarket.naver.com
  - 라인: https://creator.line.me


## ⚠️ 카카오 + AI 생성 조합 확인 결과 (2026-12-08)

- 카카오 이모티콘 스튜디오 작가 안내서에 "생성형 AI 콘텐츠의 저작권 및 창작 책임 이슈에 대한 우려로, 관련 기준이 마련되기 전까지는 생성형 AI 활용 이미지 제안이 어렵습니다"라는 문구가 있다(검색 결과에 인용된 원문, 공식 페이지는 이 환경에서 직접 열리지 않아 🟡 재확인 필요).
  - 출처: https://emoticonstudio.kakao.com/guide , https://emoticonstudio.kakao.com/guideline
- 카카오는 2023년 9월부터 생성형 AI 이모티콘 입점을 잠정 제한했다(언론 보도: https://v.daum.net/v/yjv2d5MUSG).
- AI를 아이디어 구상에만 쓰는 경우는 운영 원칙에 명시가 없다 → 제안 전 스튜디오 고객센터 문의 🟡
- 규격(360×360 PNG 등)도 공식 원문으로 확인하지 못했다. 업체·공모전 자료에서 나온 값이다. 🟡


## AI 생성 이모티콘을 낼 수 있는 플랫폼 (2026-12-08 검색 기준)

| 플랫폼 | AI 생성물 | 근거 |
|---|---|---|
| 카카오 | ❌ 제안 제한 | 작가 안내서 문구(위 참조) |
| 네이버 OGQ(밴드 포함) | ❌ 반려 | OGQ 공지 "단순 변형 및 생성 AI 콘텐츠에 대한 반려 안내" https://creators.ogq.me/notice/view/37 (날짜 미표시 🟡) |
| LINE 크리에이터스 마켓 | ⭕ 가능(조건부) | 제출 시 "AI 사용" 체크 필수 → 판매 페이지에 AI 표시, 심사 중 프롬프트 제출 요청 가능, 기존 캐릭터·유명인 연상 금지. 출처는 2026년 제3자 블로그(https://stampo.jp/en/blog/ai-line-sticker-rules 등), 공식 원문 미확인 🟡 |
| 텔레그램·왓츠앱·시그널 | 판매 아닌 무료 배포 | 심사 없이 직접 올림(sticker-convert로 자동 업로드 가능). 수익 없음 |

## 0. 한 번에 다 해주는 통합 도구 (기획 → AI 생성 → 후처리 → ZIP)

| 저장소 | 내용 | 비고 |
|---|---|---|
| [MJbae/sticker-studio](https://github.com/MJbae/sticker-studio) | 한국어. 컨셉 입력 → AI 전략 → 캐릭터 → 45종 생성 → 배경 제거·외곽선 → 메타데이터 → ZIP. **OGQ(740×640)·LINE 내보내기** | Gemini API 키 필요(무료 발급). 웹: line-sticker-master.vercel.app |
| [revfactory/emoticon-maker](https://github.com/revfactory/emoticon-maker) | 한국어. 사진 1장 → 캐릭터화 → 24종. 3×2 시트로 생성 후 분할, 360×360 투명 PNG, 메인 240×240 | Gemini API 키 필요, 설치 없이 정적 웹 |
| [iamvista/line-sticker-maker-skill](https://github.com/iamvista/line-sticker-maker-skill) ★12 | **Claude Code 스킬**. 테마 기획 → 스타일 고정 프롬프트 → 일괄 생성 → 품질 점검표 → 후처리 → 규격 검증 | LINE 기준이지만 흐름은 카카오·OGQ에도 그대로 쓸 수 있음 |
| [dawith-ai/emoticon](https://github.com/dawith-ai/emoticon) (VibeMoji) | 카카오·OGQ·라인 동시 패키징, 흰 테두리 생성기, 멀티 규격 리사이저 | README 기준 **목업 단계**, 실사용은 어려움 |
| [UT-operator/dalkakcon](https://github.com/UT-operator/dalkakcon) | AI 기반 **움직이는** 이모티콘 제작 | 상세 미확인 |
| [MICL-Legal/line-sticker-maker](https://github.com/MICL-Legal/line-sticker-maker) | 설치 없는 웹. AI 생성·시트 분할 → 배경 제거 → 규격 → ZIP | 정적 이미지 전용 |

## 1. 배경 제거 (투명 PNG 만들기)

| 저장소 | 내용 |
|---|---|
| [danielgatis/rembg](https://github.com/danielgatis/rembg) ★26k | 사실상 표준. `pip install rembg` 후 `rembg i in.png out.png`, 폴더 일괄 처리(`rembg p`) |
| [imgly/background-removal-js](https://github.com/imgly/background-removal-js) ★7.4k | 브라우저 안에서 배경 제거(서버 전송 없음) |
| [addyosmani/bg-remove](https://github.com/addyosmani/bg-remove) ★1k | 클라이언트 전용 무료 웹앱 |
| [1038lab/ComfyUI-RMBG](https://github.com/1038lab/ComfyUI-RMBG) ★2.3k | ComfyUI 노드. RMBG-2.0·BiRefNet 등 최신 모델 |

## 2. 규격 맞추기·검수·형식 변환

| 저장소 | 내용 |
|---|---|
| [laggykiller/sticker-convert](https://github.com/laggykiller/sticker-convert) ★643 | 스티커 변환·압축의 사실상 표준(GUI/CLI/Colab). 카카오·OGQ·라인은 **다운로드만** 지원하고, 업로드는 직접 심사 제출해야 함 |
| [jeong-jihyun/kakao-emoticon-studio](https://github.com/jeong-jihyun/kakao-emoticon-studio) | 카카오 규격 검수·크기 맞춤·파일명 정리·구성표 CSV·제안 문구 초안 | 
| [AnJunghee/emoticon-tool](https://github.com/AnJunghee/emoticon-tool) | 카카오 이모티콘 리사이징 저장 |
| [jung-dong-gyu/kakao-emoticon-manager](https://github.com/jung-dong-gyu/kakao-emoticon-manager) | 카카오 이모티콘 제작·출시 관리 웹앱 |
| [kqrla/pack-splitter](https://github.com/kqrla/pack-splitter) | 한 장에 여러 개 그린 시트를 개별 이미지로 자르기(Figma 플러그인·웹) |

## 3. 움직이는 이모티콘 (GIF / APNG / WebP)

| 저장소 | 내용 |
|---|---|
| [kohler/gifsicle](https://github.com/kohler/gifsicle) ★4.4k | GIF 생성·최적화·용량 줄이기(`gifsicle -O3 --lossy=80`) |
| [vvo/gifify](https://github.com/vvo/gifify) ★6.3k | 영상 → 최적화 GIF |
| [apngasm/apngasm](https://github.com/apngasm/apngasm) ★356 | PNG 연속 프레임 → APNG 조립·분해(라인 애니메이션 스티커가 APNG) |
| [yancongya/iSparta-next](https://github.com/yancongya/iSparta-next) | APNG·WebP·GIF 변환·압축 GUI, 용량 상한 지정 |
| [ed-asriyan/lottie-converter](https://github.com/ed-asriyan/lottie-converter) ★1k | Lottie(.json) → GIF/APNG/WebP |

## 4. 추천 작업 흐름 (무료·로컬 기준)

1. **기획**: 캐릭터 1종 + 표정·상황 목록(카카오 멈춰있는 이모티콘 32종 기준). line-sticker-maker-skill의 기획 단계·품질 점검표 참고
2. **그리기/생성**: 직접 그리거나 AI 생성. AI라면 "스타일 고정 프롬프트 + 기준 캐릭터 이미지"로 일관성 유지(sticker-studio, emoticon-maker 방식)
3. **배경 제거**: rembg로 폴더 일괄 처리
4. **외곽선·규격**: 흰 테두리 → 플랫폼 크기로 리사이즈 → 파일명 정리(kakao-emoticon-studio 참고)
5. **움직이는 버전**: 프레임 PNG → gifsicle(GIF) 또는 apngasm(APNG)으로 조립, 용량 확인
6. **제출**: 각 플랫폼 스튜디오에서 직접 제안(자동 업로드 도구는 없음)

## 5. 주의

- AI 생성 이모티콘은 플랫폼마다 허용·표기 정책이 다를 수 있다 → 제출 전 공식 정책 확인 🟡
- 기존 캐릭터를 닮게 만들면 심사 탈락·저작권 문제 → 자체 캐릭터로 만든다
- `KakaoEmoticonDownloader`류(남의 이모티콘 추출·복호화) 저장소도 검색되지만 제작과 무관하고 약관 위반 소지가 있어 목록에서 제외했다
