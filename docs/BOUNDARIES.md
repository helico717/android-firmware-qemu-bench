> **한국어 번역본** (원본 문서: [BOUNDARIES.zh.md](BOUNDARIES.zh.md))

# 내용, 실행 및 라이선스 경계 / Content and licensing boundaries

## 1. 저장소는 완전한 시스템이 아닙니다

본 프로젝트의 기능은 **외부의 순정 펌웨어 사용자 공간**을 QEMU/Linux 실행 환경에 넣고 부팅, 소프트웨어 그래픽 및 입출력을 어댑테이션하는 것입니다. Android의 주요 실행 기능은 본 프로젝트의 창작물이 아닙니다:

| 런타임 객체 | 출처 | 본 프로젝트가 수행하는 작업 |
|---|---|---|
| `/init`, `ueventd`, Bionic, ART, `zygote`, `system_server` | 사용자가 제공한 순정 펌웨어 `system.img` | 마운트, 부팅, 상태 기록; 원본 이미지나 추출 도구는 포함하지 않음 |
| framework/JAR/ODEX/VDEX, 시스템 리소스, `SettingsProvider` 등 | 순정 펌웨어 | 원본 구현 실행; 재라이선스하거나 배포하지 않음 |
| SurfaceFlinger, graphics HIDL 서비스, `HWC2OnFbAdapter` | 순정 펌웨어에 이미 존재하는 Android 구성 요소 | 그대로 사용하여 소프트웨어 framebuffer에 연결; 완전한 HWC2 서비스를 자체 구현한 것이 아님 |
| Exynos/Mali 순정 디스플레이 라이브러리, vendor fstab, 원본 init RC, 사전 컴파일된 policy | 순정 vendor/system 이미지 | 읽기 전용 입력; RAM 오버레이에서 설정/라이브러리를 선택적으로 대체/숨김 처리하며 원본 사본이나 펌웨어 패치 팩은 포함하지 않음 |
| gralloc0, ashmem 픽셀 버퍼, framebuffer post→virtio-serial | `native/gralloc-bench.c` | 본 프로젝트에서 새로 추가한 어댑테이션으로, 컴파일 후 개인 용도로 사용; 저장소에는 소스 코드만 포함 |
| 범용 ARM64 커널 | AOSP 사전 컴파일 다운로드 | 원본 하드웨어 커널 대체; 원본 `boot.img`가 QEMU에서 부팅되었다고 주장하지 않음 |
| EGL/GLES 소프트웨어 렌더링 | Google 공식 SDK 패키지의 SwiftShader | 별도 다운로드 및 검증하고 출처 유지; 원작이라 주장하거나 소스 패키지에 동봉하지 않음 |
| APK 화면, 지도, 검색/내비게이션 서비스, 약관 및 상표 | 고덕(Amap) 또는 기타 앱 및 데이터 권리자 | 사용자의 선택적 입력으로만 실행하며 코드/리소스를 복사하거나 APK/지도를 동봉하지 않음 |

파일명, 패키지명, 표준 인터페이스명 및 실행 경로 설명은 위 바이너리/리소스에 대한 권한 이전을 의미하지 않습니다.

## 2. 원본 시스템과 실험 환경의 차이

- 머신은 Exynos Auto V9 하드웨어 모델이 아니라 QEMU `virt`, ARM64 TCG입니다.
- 범용 호환 커널을 실행하며, 전체 순정 bootloader, VLM/QNX 또는 차량 네트워크를 부팅하지 않습니다.
- headless/graphics는 실험용 bootstrap을 사용해 마운트를 완료하고 원본 init 2단계로 진입합니다.
- 원본 vendor policy를 로드하지만 이 guest는 permissive로 설정되며, 로컬 임시 환경에서만 사용합니다.
- 원본 UFS 경로/fstab, init import 및 디스플레이 라이브러리 선택은 메모리 오버레이 계층에서 어댑테이션됩니다. graphics 모드에서는 런처, SystemUI, 차량 전용 앱을 숨기고 필수 시스템 앱만 유지할 수 있습니다.
- `data/userdata.ext4`는 **새로 생성한 데이터 디스크**이며 순정 차량 사용자 데이터의 공개 사본이 아닙니다. 원본 `userdata.img`는 읽기 전용 외부 입력으로 사용되며, graphics 모드는 별도의 쓰기 가능 디스크를 사용합니다.
- 800×480은 bench의 선택 값이며 순정 차량 화면 해상도와 같지 않고, 소프트웨어 렌더링 모드와 성능도 다릅니다.
- root shell, viewer, NBD는 모두 loopback에 바인딩되며, 이는 프로덕션 환경을 위한 접근 제어 설계가 아닙니다.
- APK 설치, 앱 약관 및 설정은 로컬 데이터 디스크에만 기록됩니다. 스크립트는 사용자를 대신해 약관에 동의하지 않으며 계정이나 지도 데이터를 포함하지 않습니다.

따라서 "고덕(Amap) 실제 UI가 표시되었다"는 것은 원본 앱이 실제로 실행되어 출력이 보인다는 의미일 뿐, 차량 하드웨어, 서비스, 위치, 지도 라이선스 또는 전체 내비게이션 기능이 재현되었음을 뜻하지 않습니다.

## 3. 공개 내용 및 혼입 금지 디렉터리

공개 패키지에는 `scripts/public-files.json`의 감사 목록에 해당하는 항목만 포함됩니다: 자체 작성 소스 코드, 문서, 테스트, 업스트림 의존성 **다이제스트/URL** 및 AOSP 공개 인터페이스 헤더 파일.

`local/`, `runtime/`, `build/`, `data/`, `output/`, `reports/`, `original/`, `modified/`, `changes/`, 캐시 및 로컬 설정은 모두 공개 배포물에 포함되지 않습니다.

특히 다음 항목은 제외됩니다: system/vendor/userdata/boot/dtb/vbmeta 이미지, 추출된 모든 ELF/SO/JAR/APK/DEX/ODEX/VDEX, 제조사 RC/policy 원본 및 대량 발췌 내용, 서명 키, 토큰, 계정, 로그, 실시간 프레임, 지도 및 제3자 artwork. **배포 시에도 data 디스크나 이전 실험 디렉터리를 첨부하지 마세요.**

`.gitignore`는 1차 방어선일 뿐입니다. `audit_public.py`는 실제 Git 인덱스와 소스 ZIP 매니페스트를 추가로 감사하여, 알 수 없는 파일·바이너리 매직 넘버·민감 경로/자격 증명 패턴 및 출처 불명 파일을 거부합니다. `git add -f`로도 이 감사를 우회할 수 없습니다.

## 4. English summary

This is an adaptation layer, not an original Android implementation or a firmware/app distribution. The supplied firmware's init, ART, framework, SurfaceFlinger, HIDL adapter and system resources do the actual Android work. The project supplies boot orchestration, a small gralloc/framebuffer transport and live viewing/input tooling. Original firmware files remain private and read-only; temporary configuration/HAL substitutions occur in RAM.

The MIT license covers original bench code only. Identified AOSP headers retain Apache-2.0. Downloaded open-source tools keep their separate licenses and notices. Firmware-derived components, third-party apps, UI, trademarks and maps are not relicensed or redistributed. SDK download availability and hash verification do not grant broader redistribution rights.
