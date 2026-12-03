> **한국어 번역본** (원본 문서: [INPUTS.zh.md](INPUTS.zh.md))

# 비공개 입력 / User-supplied inputs

## 필수 이미지

버전이 일치하는 Android 9 / ARM64 순정 펌웨어 세트를 직접 확보하여 로컬에 제공하세요:

| 파일 | 용도 | 다운로드/배포 여부 |
|---|---|---|
| `system.img` | 루트 `/init` 및 `/system`을 포함한 system-as-root ext4/sparse; 원본 Android framework/ART/서비스/리소스 | 다운로드 안 함, 배포 안 함 |
| `vendor.img` | `/lib64/hw`, `/etc/init`, 원본 사전 컴파일 SELinux policy 및 필요한 제조사 라이브러리를 포함한 ext4/sparse | 다운로드 안 함, 배포 안 함 |
| `userdata.img` | 출고 시 제공되는 공장 데이터 이미지, 읽기 전용 마운트; 공개 데이터셋 아님 | 다운로드 안 함, 배포 안 함 |

본 프로젝트는 기존 실험 패키지의 레이아웃에 맞추어 작성되었으며, vendor policy가 `/etc/selinux/precompiled_sepolicy`에, fstab이 `/etc/fstab.exynosauto9`에, system 이미지 루트에 `/init`이 있다고 가정합니다. 다른 Android 버전, 파티션 레이아웃 또는 API/ABI는 파일명만 바꾸어 사용할 수 없으며 새로 어댑테이션해야 합니다.

**저장소에 복사할 필요 없는 항목:** `boot.img`, `dtb.img`, `vbmeta.img`, VLM, QNX, 전체 펌웨어 디렉터리. bench는 별도로 다운로드한 범용 호환 커널을 사용하며 전체 보안 부트 체인을 재현하지 않습니다.

## 로컬 컴파일 시 읽는 순정 펌웨어 라이브러리

사용자가 제공한 `system.img:/system/lib64/`에서 `libc.so`, `liblog.so`, `libhardware.so`, `libcutils.so`, `libsync.so`, `libdl.so`를 읽으며, 이는 원본 Bionic ABI에 맞춘 로컬 링크 용도로만 사용됩니다. 이 추출 파일들은 무시되는 `build/link/`에 남으며 **소스 프로젝트에 속하지 않으므로 GitHub Release에 업로드할 수 없습니다**.

이는 "본 프로젝트가 Android SDK/제조사 런타임 라이브러리를 자체 포함한다"는 뜻이 아니며, 이 라이브러리들이 모두 동일한 라이선스임을 의미하지도 않습니다. 사용자는 실제 버전에 따라 권리와 라이선스를 확인해야 합니다.

## APK (선택 사항)

기존 테스트 사례: 고덕(Amap) 차량용 버전 `9.5.0.600013`, `com.autonavi.amapauto`, ARM64. APK는 직접 제공해야 하며 다운로드/미러 링크나 리패키징은 제공하지 않습니다. `--apk`는 로컬 설치 디스크 뷰에서 원본 Android 패키지 관리자에 제출되며, APK 원본은 읽기 전용으로 유지됩니다.

지도, 오프라인 데이터, 계정, 라이선스 및 앱 약관은 도구와 함께 제공되지 않습니다. 최초 약관은 사람이 직접 확인해야 합니다. 지도 데이터가 없으면 실제 고덕 앱이 메인 화면을 표시하더라도 기본 지도가 비어 있으며, 이는 내비게이션 검증 완료를 의미하지 않습니다.

## 설정 예시

```json
{
  "firmware_dir": "C:/Inputs/private-firmware",
  "qemu": "C:/Tools/qemu-system-aarch64.exe",
  "initramfs": "C:/Inputs/initramfs-virt",
  "kernel": "C:/Inputs/Image-4.14",
  "node": "node",
  "clang": "clang",
  "linker": "ld.lld"
}
```

무시되는 `config.local.json`으로 저장하세요. 실제 절대 경로를 공개 README, Issues 또는 로그 첨부 파일에 넣지 마세요. 설정이 없을 때의 경로는 `config.example.json`을 참조합니다.

## English

Supply matching private `system.img`, `vendor.img`, and factory `userdata.img`. The system image must contain a root `/init` and `/system`; the vendor image must match the tested Android 9 ARM64 layout and policy. No bootloader/VLM/QNX image is required or provided. Six original system shared libraries are privately extracted for linking and stay in ignored `build/link/`. Optional APKs, maps, accounts and terms remain outside the repository. A generic public kernel is used instead of the original hardware boot image.
