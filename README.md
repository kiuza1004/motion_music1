# NEON BEAT SLASHER

전면 카메라 모션 인식 기반 **에어 터치 / 비트 슬래셔** 리듬 게임 웹 앱 (단일 HTML5 Canvas + Vanilla JS + Web Audio API).

## 플레이 바로가기
- **GitHub Pages (HTTPS)**: https://kiuza1004.github.io/motion_music1/
- 카메라 권한(`getUserMedia`)은 HTTPS 또는 `localhost` 환경에서 동작합니다.

## 주요 기능
- **3종 조작 모드** (메인 메뉴 및 일시정지 화면에서 즉시 전환, 모든 모드에서 패드 직접 터치 + 키보드 `Q/E/A/D` 동시 지원)
  1. **AI 손끝·핀치 추적 (MediaPipe HandLandmarker, 추천 기본값)**: `@mediapipe/tasks-vision@0.10.14`, GPU 우선(CPU 자동 폴백), 320×240 / 50ms throttle. **엄지(#4)+검지(#8) 집게(핀치) 필터** 기본 탑재로 그림자·배경·빈 손바닥을 100% 무시하고 집게 모양일 때만 네온 커서 활성화 및 타격(스치기/제자리 집기 모두 지원). 자유 추적(검지 8·손바닥 9)으로 전환 가능.
  2. **초고속 움직임 감지 (Motion Diff)**: 숨겨진 160×120 캔버스 픽셀 밝기 차분, 60fps 저지연, 패드별 120ms 쿨타임
  3. **터치 전용**: 카메라 OFF, 직접 터치/클릭 및 키보드 플레이
- **메뉴 내 핀치 자세 SVG 그림 가이드**: 대기 상태(회색 점선 커서) vs 집게 활성 상태(네온 발광 커서) 도해 및 확대 모달 제공
- **모션 테스트 & 싱크 보정**: 실시간 4패드 움직임 게이지(%) + 드럼 효과음, 민감도 슬라이더, 판정 싱크 보정(-200ms~+200ms, 10ms 단위), 120 BPM 메트로놈 테스트, 실시간 FPS 표시
- **Web Audio API 실시간 합성 음원 & 채보 3종**: EASY(105 BPM), NORMAL(125 BPM), HARD(142 BPM)
- **판정 & 피버 연출**: PERFECT/GREAT/GOOD/MISS, 폭발 파티클, 20콤보 이상 FEVER 네온 보더, 결과 랭크(S/A/B/C)

## 로컬 실행
```bash
python -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```
