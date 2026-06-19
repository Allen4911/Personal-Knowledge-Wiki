---
title: Embedded Linux
tags:
  - Embedded System
  - Embedded Linux
  - Linux
  - 임베디드OS
draft: false
---

# Embedded Linux

> 자원이 제한된 임베디드 장치에서 동작하도록 구성·최적화된 Linux. 커널·루트 파일시스템·부트로더·드라이버를 통합해 완전한 소프트웨어 플랫폼을 구성한다.

관련 개념: [[Linux Driver]] · [[Device Tree]] · [[DMA]] · [[Interrupt System]] · [[Zynq MPSoC]] · [[PetaLinux]] · [[RTOS]]

---

## 1. Embedded Linux 구성 요소

```
[부트로더]       [커널]          [루트 파일시스템]
   U-Boot    →  Linux Kernel  →  /bin /lib /etc …
                    ↓
              [디바이스 트리]
               system.dtb
                    ↓
              [디바이스 드라이버]
               .ko 모듈들
```

| 구성 요소 | 역할 | 예시 |
|-----------|------|------|
| **부트로더** | 하드웨어 초기화, 커널 로딩 | U-Boot, FSBL |
| **커널** | 프로세스·메모리·드라이버 관리 | Linux 5.x, 6.x |
| **[[Device Tree]]** | 하드웨어 토폴로지 기술 | `.dtb` 바이너리 |
| **루트 파일시스템** | 사용자 공간 프로그램·라이브러리 | BusyBox, Yocto |
| **드라이버** | 주변장치 추상화 | [[Linux Driver]] |

---

## 2. 부트 시퀀스

```
전원 ON
  ↓
ROM 부트로더 (내장, 수정 불가)
  → FSBL / SPL (First/Secondary Program Loader) 실행
  → DDR 초기화, 클럭 설정
  ↓
U-Boot (Second Stage Bootloader)
  → 환경변수 로드 (bootcmd, bootargs)
  → 커널 이미지 (uImage / Image) 로드 (eMMC / TFTP / SD)
  → DTB 로드
  ↓
Linux Kernel
  → start_kernel()
  → 스케줄러, 메모리 관리자, 드라이버 초기화
  → of_platform_populate() — DTB로 platform_device 생성
  ↓
init 프로세스 (PID 1)
  → systemd / BusyBox init
  → 사용자 공간 서비스 시작
```

---

## 3. 빌드 시스템

### Yocto Project

- 레이어(layer) 기반 구성: BSP 레이어 + 애플리케이션 레이어
- `bitbake` 빌드 엔진으로 커널·드라이버·패키지 동시 빌드
- 결과물: 커널 이미지 + 루트 파일시스템 이미지 (`.wic`, `.ext4`)

```bash
source poky/oe-init-build-env build
bitbake core-image-minimal      # 최소 이미지 빌드
```

### Buildroot

- Makefile 기반, 단순한 구조
- 소규모 프로젝트·빠른 프로토타입에 적합

### [[PetaLinux]]

- Xilinx/AMD 전용 Yocto 기반 도구
- Vivado XSA → DTS 자동 생성 + 커널/U-Boot 빌드 통합

```bash
petalinux-create -t project -n myproject
petalinux-config --get-hw-description ./system.xsa
petalinux-build
petalinux-package --boot --fsbl --u-boot --dtb
```

---

## 4. 루트 파일시스템 유형

| 유형 | 특징 | 적합 용도 |
|------|------|----------|
| **initramfs** | RAM에 압축 마운트, 휘발성 | 부트 초기화, 경량 시스템 |
| **ext4** | 저널링 파일시스템, 읽기·쓰기 | eMMC·SD 루트 파티션 |
| **SquashFS** | 압축 읽기 전용 | 불변 루트, OTA 업데이트 |
| **JFFS2 / UBIFS** | NOR/NAND Flash 전용 | 웨어 레벨링 필요 장치 |
| **NFS** | 네트워크 마운트 | 개발·디버깅 환경 |

---

## 5. 커널 설정 및 최적화

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- menuconfig
# 주요 최적화 항목:
#   CONFIG_MODULES=y           # 동적 모듈 지원
#   CONFIG_OF=y                # Device Tree 지원
#   CONFIG_PREEMPT=y           # 선점 스케줄러 (응답성 개선)
#   CONFIG_HZ_1000=y           # 타이머 해상도 1ms
#   CONFIG_DEBUG_INFO=n        # 배포용: 디버그 심볼 제거
```

실시간 응답이 필요한 경우 **PREEMPT_RT 패치**를 적용해 커널 임계 구역까지 선점 가능하게 만든다.

---

## 6. [[Zynq MPSoC]] 에서의 Embedded Linux

```
BOOT.BIN
  = FSBL.elf + bitstream(.bit) + U-Boot.elf

부팅 후:
  Cortex-A53 (APU) : Linux 실행
  Cortex-R5  (RPU) : [[RTOS]] 또는 [[Bare Metal]] (실시간 태스크)
  PL (FPGA)        : 커스텀 로직 → [[Linux Driver]]로 PS와 인터페이스
```

OpenAMP 프레임워크로 APU(Linux)와 RPU(베어메탈/RTOS) 간 통신이 가능하다.

---

## 7. 개발·디버깅 환경 구성

```bash
# TFTP 부팅 (개발 중 빠른 이터레이션)
setenv serverip 192.168.1.100
setenv ipaddr   192.168.1.10
tftpboot ${kernel_load_addr} Image
tftpboot ${fdt_load_addr} system.dtb
booti ${kernel_load_addr} - ${fdt_load_addr}

# NFS 루트 파일시스템
setenv bootargs "root=/dev/nfs nfsroot=192.168.1.100:/nfsroot rw ip=dhcp"
```

```bash
# 타깃에서 드라이버 동적 로딩 (개발 중)
scp mydrv.ko root@target:/tmp/
ssh root@target insmod /tmp/mydrv.ko
dmesg | tail
```

---

## 8. Embedded Linux vs RTOS vs Bare Metal

| 기준 | [[Bare Metal]] | [[RTOS]] | Embedded Linux |
|------|--------------|---------|----------------|
| 메모리 최소 | 수 KB | 수십 KB | 32 MB+ |
| 최악 응답 시간 | ns급 | μs급 | ms급 (RT패치: 수백 μs) |
| 파일시스템 | 없음 | 선택적 | 완전 지원 |
| 네트워크·UI | 직접 구현 | 스택 선택 | 완전 지원 |
| 드라이버 생태계 | 없음 | 제한적 | 방대함 |
| 보안 업데이트 | 수동 | 어려움 | 패키지 관리 가능 |

---

## 9. 활용 사례

- **산업용 게이트웨이**: Ethernet·CAN·Modbus를 통합하는 IIoT 장치
- **카메라 시스템**: V4L2 드라이버 + GStreamer 파이프라인
- **[[Zynq MPSoC]] 기반 FPGA 가속**: Linux에서 [[DMA]]로 PL 가속기 데이터 전달
- **의료 기기**: 안전 인증(IEC 62304)을 위한 커스텀 Linux 배포판
- **라우터·AP**: OpenWrt (Embedded Linux 기반)

---

## 참고

- [[Linux Driver]] — 주변장치 추상화 드라이버 개발
- [[Device Tree]] — 하드웨어 토폴로지 기술 및 드라이버 바인딩
- [[PetaLinux]] — Xilinx 플랫폼 전용 Embedded Linux 빌드 도구
- [[Zynq MPSoC]] — APU(Linux) + RPU(RTOS/Bare Metal) 이중 구조
- [[RTOS]] — 실시간 요구사항이 더 엄격한 경우의 대안
- [[Interrupt System]] — Linux 상단부·하단부 인터럽트 처리 구조
- [[DMA]] — Embedded Linux에서 고속 데이터 이동
