---
title: PetaLinux
tags:
  - Embedded
  - Linux
  - BuildSystem
  - Yocto
  - Xilinx
  - PetaLinux
draft: false
---

# PetaLinux

> Xilinx(AMD) 하드웨어 위에 올라가는 임베디드 Linux를 한 줄의 명령으로 빌드하는 Yocto 기반 도구 모음.

관련 개념: [[Zynq MPSoC]] · [[ZCU102]] · [[ARM]] · [[FPGA]] · [[Embedded Linux]] · [[Device Tree]]

---

## 1. 정의 및 개념

**PetaLinux Tools**는 Xilinx(AMD)가 공식 제공하는 임베디드 Linux 개발 환경이다. 내부적으로 **Yocto Project** 기반이지만, Xilinx 하드웨어에 최적화된 메타레이어와 커맨드라인 워크플로를 제공해 복잡한 Yocto 직접 설정 없이도 [[Zynq MPSoC]] 등 Xilinx 디바이스에 Linux를 빌드할 수 있게 한다.

- 입력: Vivado로 내보낸 하드웨어 XSA 파일
- 출력: BOOT.BIN, image.ub(커널+DTB), rootfs → [[ZCU102]] SD 카드 배포

---

## 2. 지원 플랫폼

| 디바이스 | 아키텍처 | 비고 |
|---------|---------|------|
| Zynq-7000 | ARM Cortex-A9 (AArch32) | 이전 세대 |
| Zynq UltraScale+ MPSoC ([[Zynq MPSoC]]) | ARM Cortex-A53 (AArch64) | 주력 플랫폼 |
| Versal ACAP | ARM Cortex-A72 | 최신 세대 |
| MicroBlaze | 소프트코어 | PL 전용 |

---

## 3. 설치 및 환경 요구사항

### 3.1 호스트 OS 요구사항

- **지원 OS**: Ubuntu 18.04 / 20.04, RHEL 7.4~8.x (64비트만 지원)
- **디스크**: 프로젝트당 최소 100 GB 권장
- **RAM**: 최소 8 GB, 권장 16 GB 이상
- **인터넷**: 패키지 다운로드 (최초 빌드 시 수십 GB)

### 3.2 설치

```bash
# 다운로드: xilinx.com에서 버전별 installer 제공
chmod +x petalinux-v202x.x-final-installer.run
./petalinux-v202x.x-final-installer.run --dir ~/petalinux

# 환경변수 설정 (셸마다 필요)
source ~/petalinux/settings.sh
```

---

## 4. 프로젝트 워크플로

### 4.1 프로젝트 생성

```bash
# BSP(Board Support Package)로 생성 - 빠른 시작
petalinux-create -t project -s xilinx-zcu102-v202x.x-final.bsp

# 템플릿으로 생성 후 XSA 직접 설정
petalinux-create -t project --template zynqMP -n my_project
cd my_project
petalinux-config --get-hw-description=/path/to/design_1.xsa
```

### 4.2 설정 메뉴

```bash
# 시스템 전체 설정 (부트로더, 커널, rootfs 선택)
petalinux-config

# 개별 컴포넌트 설정
petalinux-config -c kernel    # Linux 커널 menuconfig
petalinux-config -c rootfs    # 루트 파일시스템 패키지 선택
petalinux-config -c u-boot    # U-Boot 설정
```

### 4.3 빌드

```bash
# 전체 빌드 (FSBL + PMU + U-Boot + Kernel + rootfs)
petalinux-build

# 특정 컴포넌트만 빌드
petalinux-build -c kernel
petalinux-build -c rootfs

# 빌드 결과물 패키징
petalinux-package --boot --fpga ../pl.bit --u-boot --force
# → images/linux/BOOT.BIN 생성
```

### 4.4 SD 카드 배포

```bash
# SD 카드 파티션 마운트 후 복사
cp images/linux/BOOT.BIN /media/boot/
cp images/linux/image.ub /media/boot/
cp images/linux/boot.scr /media/boot/

# rootfs 배포
sudo tar -xzf images/linux/rootfs.tar.gz -C /media/rootfs/
sync && umount /media/boot /media/rootfs
```

---

## 5. 빌드 결과물 구조

```
<project>/images/linux/
├── BOOT.BIN          ← PMU + FSBL + Bitstream + U-Boot 패키지
├── image.ub          ← FIT Image (Kernel + DTB + initrd)
├── boot.scr          ← U-Boot 자동 부팅 스크립트
├── rootfs.tar.gz     ← 루트 파일시스템 압축본
├── rootfs.ext4       ← EXT4 이미지 (SD 직접 dd 사용 가능)
├── system.dtb        ← Device Tree Blob
└── vmlinux           ← 미압축 커널 (디버깅용)
```

---

## 6. Device Tree 관리

[[Device Tree]]는 PetaLinux 프로젝트에서 반자동으로 생성된다:

### 6.1 자동 생성 흐름

```
XSA (Vivado 하드웨어 정의)
  → petalinux-config --get-hw-description
  → XSCT가 XSA 파싱
  → system-top.dts 자동 생성 (PS 기본 주변장치)
```

### 6.2 커스텀 노드 추가

자동 생성된 DTB에 사용자 정의 IP를 추가:

```
<project>/project-spec/meta-user/recipes-bsp/device-tree/files/
  └── system-user.dtsi   ← 사용자 오버라이드 파일
```

```dts
/* system-user.dtsi */
&amba {
    my_ip@a0000000 {
        compatible = "xlnx,my-ip-1.0";
        reg = <0x0 0xa0000000 0x0 0x10000>;
        interrupts = <0 89 4>;   /* PL_PS_IRQ[0] = GIC SPI 121번 */
        interrupt-parent = <&gic>;
    };
};
```

---

## 7. 커스텀 애플리케이션 및 레시피

### 7.1 애플리케이션 추가

```bash
# 사용자 애플리케이션 레시피 생성
petalinux-create -t apps --template c --name myapp

# 생성 위치
# project-spec/meta-user/recipes-apps/myapp/
#   ├── myapp.bb        ← BitBake 레시피
#   └── files/
#       └── myapp.c
```

### 7.2 rootfs에 포함

```bash
petalinux-config -c rootfs
# → user packages → myapp 선택 (y)
```

### 7.3 커널 모듈 추가

```bash
petalinux-create -t modules --name mydriver
# project-spec/meta-user/recipes-modules/mydriver/
```

---

## 8. QEMU 에뮬레이션

실제 보드([[ZCU102]]) 없이도 빌드 결과를 테스트 가능:

```bash
# QEMU로 부팅 시뮬레이션
petalinux-boot --qemu --prebuilt 3
# prebuilt 레벨: 1=FSBL, 2=U-Boot, 3=Linux
```

한계: PL 기능(FPGA 로직, 커스텀 IP)은 QEMU로 시뮬레이션 불가 — 실제 보드 필수.

---

## 9. 주요 버전과 Vivado 호환성

PetaLinux는 반드시 **동일 연도 Vivado 버전**과 매칭해야 한다:

| PetaLinux 버전 | Vivado 버전 | Linux 커널 |
|--------------|------------|-----------|
| 2022.2 | 2022.2 | 5.15 |
| 2023.1 | 2023.1 | 6.1 |
| 2023.2 | 2023.2 | 6.1 |
| 2024.1 | 2024.1 | 6.6 |

버전 불일치 시 XSA 파싱 오류 또는 드라이버 불일치 발생.

---

## 10. 자주 발생하는 문제

| 증상 | 원인 | 해결책 |
|------|------|--------|
| `petalinux-build` 중단 (네트워크 오류) | Yocto 패키지 다운로드 실패 | 미러 설정 또는 offline SDK 사용 |
| BOOT.BIN 부팅 후 U-Boot 멈춤 | DDR 초기화 실패 또는 XSA 불일치 | XSA 재생성, DDR 설정 확인 |
| `/dev/ttyUSB` 없음 | FTDI 드라이버 문제 | `sudo modprobe ftdi_sio` |
| rootfs 마운트 실패 | SD 파티션 크기 부족 | EXT4 파티션 최소 4 GB 확보 |
| 커스텀 IP DTB 노드 미인식 | `system-user.dtsi` 미설정 | 수동 dtsi 추가 후 재빌드 |

---

## 참고

- [[Zynq MPSoC]] — PetaLinux가 실행되는 SoC 아키텍처
- [[ZCU102]] — PetaLinux 빌드 배포 대상 보드
- [[ARM]] — AArch64 Cortex-A53 크로스컴파일 타깃
- [[Embedded Linux]] — PetaLinux의 기반이 되는 임베디드 Linux 개념
- [[FPGA]] — Vivado 비트스트림을 BOOT.BIN에 포함하는 연결
- [[Device Tree]] — PetaLinux에서 하드웨어를 커널에 기술하는 방법
- [[RTOS]] — R5에서 실행되는 FreeRTOS (A53 Linux와 OpenAMP로 통신)
- [[Linux Driver]] — PetaLinux 환경에서 커스텀 드라이버 작성
