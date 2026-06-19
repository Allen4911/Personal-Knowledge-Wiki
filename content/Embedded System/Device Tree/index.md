---
title: Device Tree
tags:
  - Embedded System
  - Device Tree
  - Linux
  - 하드웨어기술
draft: false
---

# Device Tree

> 하드웨어 토폴로지를 커널 코드와 분리해 기술하는 데이터 구조. SoC·보드 레이아웃을 텍스트(DTS)로 표현하고 컴파일된 바이너리(DTB)를 부트로더가 커널에 전달한다.

관련 개념: [[Embedded Linux]] · [[Linux Driver]] · [[Zynq MPSoC]] · [[PetaLinux]] · [[ARM]]

---

## 1. 탄생 배경

ARM 기반 SoC는 버스 열거(enumeration)가 불가능한 주변장치가 많다. 초기에는 하드웨어 정보를 커널 소스(`arch/arm/mach-*`)에 C 코드로 하드코딩했다. 이 방식은 보드가 늘어날수록 커널 코드베이스가 폭발적으로 증가하는 문제를 낳았다. Device Tree는 하드웨어 기술(description)과 드라이버 로직을 분리해 이 문제를 해결한다.

---

## 2. 파일 형식 및 도구 체계

| 파일 | 역할 |
|------|------|
| `.dts` | Device Tree Source — 사람이 읽는 텍스트 |
| `.dtsi` | 공통 SoC 정의 — `#include`로 재사용 |
| `.dtb` | Device Tree Blob — 커널이 읽는 바이너리 |
| `dtc` | DTS ↔ DTB 컴파일러 (`dtc -I dts -O dtb`) |
| `fdtdump` | DTB를 사람이 읽을 수 있게 덤프 |

```bash
dtc -I dts -O dtb -o my_board.dtb my_board.dts   # 컴파일
dtc -I dtb -O dts -o decoded.dts my_board.dtb     # 역컴파일
```

---

## 3. DTS 문법 핵심

```dts
/dts-v1/;
#include "zynqmp.dtsi"          /* SoC 공통 정의 포함 */

/ {                             /* 루트 노드 */
    model = "My ZCU102 Board";
    compatible = "xlnx,zynqmp";

    memory@0 {                  /* 노드: <이름>@<주소> */
        device_type = "memory";
        reg = <0x0 0x00000000 0x0 0x80000000>;   /* 베이스, 크기 */
    };

    &uart0 {                    /* 기존 노드 오버레이 (& 참조) */
        status = "okay";
        current-speed = <115200>;
    };

    myip@a0000000 {
        compatible = "myvendor,myip-1.0";     /* 드라이버 매칭 키 */
        reg = <0x0 0xa0000000 0x0 0x10000>;   /* MMIO 주소·크기 */
        interrupts = <0 89 4>;                /* GIC SPI 89, 레벨 */
        clocks = <&clkc 15>;
        status = "okay";
    };
};
```

---

## 4. 핵심 속성

| 속성 | 의미 |
|------|------|
| `compatible` | 드라이버 매칭 문자열. `"vendor,model"` 형태 |
| `reg` | MMIO 베이스 주소와 크기. `#address-cells`·`#size-cells`로 셀 수 결정 |
| `interrupts` | IRQ 번호·트리거 타입. GIC 기준 `<타입 번호 플래그>` |
| `clocks` | 클럭 소스 참조 (`phandle`) |
| `status` | `"okay"` 이면 활성화, `"disabled"` 이면 드라이버 미등록 |
| `#address-cells` | 자식 노드 `reg`의 주소 셀 수 |
| `#size-cells` | 자식 노드 `reg`의 크기 셀 수 |

---

## 5. 부트로더에서 커널로의 전달

```
U-Boot / FSBL
  ↓
DTB를 메모리에 로드 (예: 0x00100000)
  ↓
커널 시작 시 r2 (ARM32) 또는 x1 (ARM64) 레지스터로 DTB 주소 전달
  ↓
커널 unflatten_device_tree()
  ↓
of_platform_populate() → 각 노드별 platform_device 생성
  ↓
compatible 문자열로 드라이버(module) 매칭 → probe() 호출
```

---

## 6. Device Tree Overlay (DTO)

런타임에 DTB를 동적으로 수정하는 메커니즘. FPGA 부분 재구성(PR)이나 핫플러그 장치에 유용하다.

```bash
# /sys/kernel/config/device-tree/overlays/ 경로 사용
mkdir /sys/kernel/config/device-tree/overlays/myip
cat myip_overlay.dtbo > /sys/kernel/config/device-tree/overlays/myip/dtbo
```

[[Zynq MPSoC]]에서 [[FPGA]] PL 비트스트림 로딩 후 Overlay로 새 IP 노드를 동적 추가하는 패턴에 자주 쓰인다.

---

## 7. [[PetaLinux]]에서의 Device Tree 관리

```bash
petalinux-config -c kernel          # 커널 설정
petalinux-config --get-hw-description  # HDF/XSA → DTS 자동 생성
petalinux-build                     # DTB 포함 빌드
# 결과물: images/linux/system.dtb
```

Vivado Export Hardware → XSA 파일을 PetaLinux가 읽어 `system-top.dts`를 자동 생성한다.
커스텀 IP는 `project-spec/meta-user/recipes-bsp/device-tree/files/system-user.dtsi`에 추가한다.

---

## 8. 활용 사례

- **[[Zynq MPSoC]] 보드 포팅**: SoC DTSI + 보드별 DTS로 하드웨어 계층 분리
- **커스텀 IP 등록**: `compatible` 속성으로 [[Linux Driver]]의 platform 드라이버와 자동 매칭
- **[[DMA]] 채널 할당**: `dmas` 속성으로 DMA 엔진 채널을 드라이버에 바인딩
- **[[Interrupt System]] 설정**: GIC 트리거 방식(레벨/엣지)과 IRQ 번호를 커널에 전달

---

## 참고

- [[Embedded Linux]] — DTB를 전달받아 부팅하는 OS 환경
- [[Linux Driver]] — `compatible`로 매칭되는 드라이버 구현
- [[PetaLinux]] — Xilinx 플랫폼 DTS 자동 생성 도구
- [[Zynq MPSoC]] — DTS 계층 구조(SoC DTSI + 보드 DTS)의 실제 적용 대상
- [[DMA]] — `dmas` 속성으로 채널 할당
