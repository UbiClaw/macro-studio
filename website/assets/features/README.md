# 기능 화면 출처

Macro Studio 1.4.0의 실제 `dist-store` UI를 격리된 Chrome에서 렌더링했다. 확장 API만 메모리 fixture로 대체했으며, 모든 캡처에 예시 데이터임을 표시했다. 개인 매크로·계정·업무 입력값은 사용하지 않았다.

| 파일 | 크기 | 화면 |
| --- | --- | --- |
| `recording.webp` | 2560×2000 | 같은 오른쪽 패널에서 작업 기록 |
| `agent.webp` | 2560×2000 | 작업 설명과 지시문 복사 완료 |
| `launcher.webp` | 2560×2000 | 입력 잠금·숨김과 제목의 이름 수정 아이콘 |

실제 UI를 1024×800, 픽셀 밀도 2.5로 촬영해 2560×2000 WebP로 저장했다. 사이트용 캡처와 README의 1280×1000 기록 화면은 모서리가 투명하다. 스토어용 1280×800 PNG 4장은 `docs/store-assets/`에 별도로 보관한다.

재생성: `npm run build:store` → `npm run screenshots`. 소스는 [캡처 도구](../../../tools/render-store-assets.mjs), 스토어 제출 이미지의 규격·빌드 식별자는 [스토어 캡처 기록](../../../docs/store-assets/capture-manifest.json)에서 확인한다. 임시 서버와 Chrome 프로필은 도구가 정리한다.
