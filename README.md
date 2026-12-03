> **한국어 번역본** (원본 문서: [README.zh.md](README.zh.md))

# Android Firmware QEMU Bench

[English](README.en.md) · [내용과 권리 경계](docs/BOUNDARIES.md) · [외부 입력 목록](docs/INPUTS.md)

**Windows x64 환경에서 "사용자가 직접 제공한 순정 차량용 Android 사용자 공간"을 실행하기 위한 호환성 실험 도구입니다.**

> **이 저장소는 어댑테이션 도구의 소스 코드 저장소이며, 차량용 펌웨어, Android 시스템 배포판, 고덕(Amap) 배포 패키지 또는 차량용 전체 기능 에뮬레이터가 아닙니다.**
> 저장소에는 어떠한 차량용 펌웨어 이미지, 펌웨어에서 추출한 파일, 제조사 바이너리, APK, 지도, 앱 리소스, 사용자 데이터 디스크 또는 실제 실행 로그도 포함되어 있지 않습니다. 이 저장소만 다운로드해서는 원본 시스템을 부팅할 수 없으며, 버전에 맞는 외부 입력을 직접 제공해야 합니다.

## 구성 요소별 출처와 경계

| 구성 요소 | 출처 및 경계 | 저장소 포함 여부 |
|---|---|---|
| 부팅 오케스트레이션, 읽기 전용 sparse/NBD, RAM 오버레이, 진단 채널, 실시간 픽셀 뷰어 | 본 프로젝트의 어댑테이션 코드(Android framework의 재구현이 아님) | 소스 코드 |
| `gralloc.bench.so` 구현 | 본 프로젝트 `native/gralloc-bench.c` 컴파일, ashmem 할당 및 소프트웨어 framebuffer 픽셀 전송 제공 | `.c` 소스만 포함, `.so` 없음 |
| gralloc/HAL 인터페이스 선언 | Android 9 AOSP 공개 헤더 파일(Apache-2.0 고지 유지) | 지정 헤더 파일 |
| `/init`, Bionic, ART/zygote, `system_server`, SurfaceFlinger, HIDL, Settings 등 | **순정 차량용 Android 펌웨어에 이미 포함된 내용**; 원본 시스템 프로세스가 실제로 실행되며 본 프로젝트가 창작한 것이 아님 | 없음(사용자의 system/vendor 이미지에서 읽음) |
| 순정 EGL/Mali, Exynos HWC, 차량 앱, 사전 컴파일된 SELinux policy | **순정 펌웨어에 이미 포함된 내용**; 일부 런타임 인터페이스를 임시 오버레이하며 원본은 되쓰지 않음 | 없음 |
| QEMU, 호환 커널, BusyBox/musl, SwiftShader, LLVM, Node.js, Python/Pillow | 제3자 구성 요소(본 프로젝트 원작 아님); 각 업스트림 라이선스가 별도 적용됨 | 바이너리 없음(체크섬 검증 다운로드 스크립트 제공) |
| 고덕(Amap) APK, UI, 상표, 약관, 지도 및 내비게이션 알고리즘 | 고덕 및 해당 권리자의 콘텐츠(**본 프로젝트 원작이 아니며 저장소와 함께 배포되지 않음**) | 없음(선택 사항으로 직접 제공) |

보다 자세한 런타임 대체 내역 및 라이선스 범위는 [BOUNDARIES.md](docs/BOUNDARIES.md)를 참고하세요. **MIT 라이선스는 펌웨어나 고덕(Amap)의 재배포 권한을 부여하지 않습니다.**

## 구현 방식

```text
Windows / QEMU ARM64 virt (TCG)
  → 별도 다운로드한 범용 Android 호환 커널 + 프로젝트 bootstrap
  → 사용자 순정 펌웨어의 init / ART / framework / 시스템 서비스
  → 원본 SurfaceFlinger + 원본 HIDL HWC2OnFbAdapter
  → 제3자 SwiftShader + 본 프로젝트 gralloc0/framebuffer 어댑테이션
  → 실제 합성 프레임 → loopback 실시간 웹페이지; 클릭 → 원본 Android input
```

원본 Exynos `boot.img`, DTB, VLM/QNX는 완전히 에뮬레이션되지 않습니다. 웹페이지는 Android/고덕 UI를 다시 그리거나 정적 스크린샷을 보여주는 방식이 아닙니다.

## 빠른 시작

1. Windows x64 환경을 준비합니다. [INPUTS.md](docs/INPUTS.md)의 이미지 레이아웃을 따라 경로를 **`config.local.json`**에 작성하거나 필수 이미지를 `local/firmware/`에 직접 배치하세요. 이 경로들은 기본적으로 Git에서 무시됩니다.
2. **`Setup-Dependencies.cmd`**를 더블 클릭합니다. 기존 Python/Node/LLVM과 설정에 지정된 QEMU/커널/initramfs를 우선 재사용하며, 누락된 항목만 `runtime/`에 다운로드하고 고정 다이제스트를 검증합니다. 차량용 펌웨어, 고덕 APK 또는 지도는 다운로드하지 않습니다.
3. `python doctor.py`를 실행하거나 **`Run-Amap.cmd`**를 더블 클릭합니다.

최초 준비 시 기존 파일을 명시적으로 재사용할 수 있습니다:

```powershell
./Setup-Dependencies.cmd --qemu "C:\Tools\qemu-system-aarch64.exe" --initramfs "C:\Inputs\initramfs-virt" --kernel "C:\Inputs\Image-4.14" --firmware-dir "C:\Inputs\firmware"
```

다운로드 전 목록 확인 및 기존 캐시 오프라인 재실행:

```powershell
python scripts/setup_dependencies.py --plan
python scripts/setup_dependencies.py --offline
```

최초 실행 시 APK를 직접 제공(선택 사항, 고덕 9.5 ARM64는 테스트된 사례):

```powershell
./Run-Amap.cmd --apk "C:\Inputs\amap.apk"
```

이미 설치된 후에는 `--apk`를 다시 제공할 필요가 없습니다. `LIVE_VIEWER_URL`은 이번 실시간 뷰어 주소이며 포트는 매번 변경됩니다. 기본적으로 30분 실행 후 종료됩니다. 부팅 및 최초 앱 리소스 로딩은 느리며, **30 Hz 디스플레이 모드가 실측 30 FPS를 의미하지는 않습니다**.

## 관찰된 결과 및 제한 사항

일치하는 한 가지 순정 펌웨어 Android 9 / ARM64 환경에서 원본 `sys.boot_completed=1`, 원본 SurfaceFlinger의 SwiftShader 렌더링, 고덕 9.5 원본 프로세스 및 실시간 메인 화면이 관찰되었으며, 클릭 이벤트가 원본 Android로 전달되었습니다. 최초 약관은 사용자가 확인한 후에야 진행됩니다.

이는 모든 펌웨어/앱에 대한 호환성 보증이 아닙니다. 현재 기본값은 `-nic none`이며 실제 GPS/차량 신호가 연결되어 있지 않습니다. **온라인 기본 지도, 검색, 경로 탐색, 위치 측정은 검증되지 않았으며**, 고덕에서 「사용 가능한 지도 데이터가 없습니다」가 표시될 수 있습니다. 런처/SystemUI와 특정 차량 앱은 차량 서비스 부재로 인한 크래시 루프를 피하기 위해 RAM 마운트 뷰에서 숨겨질 수 있습니다.

## 중지 및 로컬 데이터

```powershell
python control.py 'sync'
python rollback.py
```

본 프로젝트가 기록하고 신원이 일치하는 QEMU 프로세스만 중지합니다. 원본 이미지는 읽기 전용이며 로컬 SHA-256 기준선을 보존합니다. `data/userdata.ext4`는 새로 생성된 쓰기 가능 데이터 디스크로 설치, 캐시, 약관 및 설정을 보존하므로, **중지가 이 데이터의 삭제를 의미하지는 않습니다**. VM 내부 RAM 오버레이는 중지와 함께 폐기됩니다.

## 테스트 및 릴리스 검사

```powershell
python -m unittest discover -s tests -v
python scripts/audit_public.py
python scripts/package_source.py --output reports/source-release.zip
```

CI는 펌웨어에 접근하지 않으며 차량 프로세스를 시작하거나 `runtime`/`build`/`data`를 업로드하지 않습니다. 테스트 통과를 특정 사용자 펌웨어가 부팅되었다는 근거로 간주할 수 없습니다. 릴리스 패키지는 전체 작업 디렉터리를 압축하는 대신 감사된 소스 목록을 기반으로 생성됩니다.

본 프로젝트는 Volkswagen, LG, Samsung, 고덕(Amap), AGL 등과 어떠한 제휴나 보증 관계도 없습니다. 상표, UI, 펌웨어 및 앱의 권리는 각 권리자에게 귀속됩니다.
