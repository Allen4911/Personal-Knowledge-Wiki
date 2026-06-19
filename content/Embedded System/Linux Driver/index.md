---
title: Linux 디바이스 드라이버
tags:
  - Embedded System
  - Linux Driver
  - 커널
  - 디바이스드라이버
draft: false
---

# Linux 디바이스 드라이버

> 커널과 하드웨어 사이의 번역기. 사용자 공간 프로그램이 `/dev` 파일을 통해 하드웨어를 일관된 인터페이스로 접근하도록 추상화한다.

관련 개념: [[Embedded Linux]] · [[Device Tree]] · [[Interrupt System]] · [[DMA]] · [[Zynq MPSoC]]

---

## 1. 드라이버의 역할과 구조

Linux는 모든 하드웨어를 **파일**로 추상화한다. 드라이버는 이 추상화를 구현하는 커널 모듈이다.

```
사용자 공간         커널 공간           하드웨어
─────────────────────────────────────────────
open("/dev/uart")
read() / write()  →  VFS
  ioctl()              ↓
  mmap()           파일 오퍼레이션
                    (file_operations)
                        ↓
                    디바이스 드라이버
                    (character / block / net)
                        ↓
                    레지스터·IRQ·DMA  →  실제 장치
```

---

## 2. 드라이버 종류

| 종류 | 특징 | 예시 |
|------|------|------|
| **Character** | 바이트 스트림, 순차 접근 | UART, GPIO, I2C, SPI |
| **Block** | 블록 단위, 임의 접근, 파일시스템 지원 | eMMC, NVMe, SD카드 |
| **Network** | 패킷 기반, `net_device` 구조체 | Ethernet, Wi-Fi |
| **Platform** | SoC 내장 장치 (메모리 맵) | 대부분의 임베디드 IP 블록 |
| **PCI/USB** | 버스 열거(enumeration) 기반 | PCIe 장치, USB 호스트 |

---

## 3. 커널 모듈 기본 구조

```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>

static int __init mydrv_init(void)
{
    pr_info("mydrv: loaded\n");
    return 0;   /* 0 = 성공, 음수 = 에러 코드 */
}

static void __exit mydrv_exit(void)
{
    pr_info("mydrv: unloaded\n");
}

module_init(mydrv_init);
module_exit(mydrv_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Allen");
MODULE_DESCRIPTION("예제 드라이버");
```

```bash
make -C /lib/modules/$(uname -r)/build M=$(pwd) modules
insmod mydrv.ko          # 모듈 로드
rmmod mydrv              # 모듈 언로드
dmesg | tail -5          # 커널 로그 확인
```

---

## 4. Character 드라이버 핵심 구현

```c
#include <linux/cdev.h>
#include <linux/fs.h>
#include <linux/uaccess.h>

static int     mydrv_major;
static struct cdev mydrv_cdev;

static ssize_t mydrv_read(struct file *f, char __user *buf,
                           size_t len, loff_t *off)
{
    char kbuf[] = "hello from kernel\n";
    if (copy_to_user(buf, kbuf, sizeof(kbuf)))
        return -EFAULT;
    return sizeof(kbuf);
}

static const struct file_operations mydrv_fops = {
    .owner = THIS_MODULE,
    .read  = mydrv_read,
};

static int __init mydrv_init(void)
{
    dev_t dev;
    alloc_chrdev_region(&dev, 0, 1, "mydrv");
    mydrv_major = MAJOR(dev);
    cdev_init(&mydrv_cdev, &mydrv_fops);
    cdev_add(&mydrv_cdev, dev, 1);
    return 0;
}
```

---

## 5. Platform 드라이버와 Device Tree 바인딩

임베디드 SoC의 내장 IP 블록은 **Platform 드라이버** 모델을 사용한다.
[[Device Tree]]의 `compatible` 문자열로 드라이버와 하드웨어가 매칭된다.

```c
static const struct of_device_id myip_of_ids[] = {
    { .compatible = "myvendor,myip-1.0" },
    { }
};
MODULE_DEVICE_TABLE(of, myip_of_ids);

static int myip_probe(struct platform_device *pdev)
{
    struct resource *res;
    void __iomem *base;

    res  = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    base = devm_ioremap_resource(&pdev->dev, res);
    if (IS_ERR(base)) return PTR_ERR(base);

    /* IRQ, DMA 채널 획득도 여기서 수행 */
    return 0;
}

static struct platform_driver myip_driver = {
    .probe  = myip_probe,
    .driver = {
        .name           = "myip",
        .of_match_table = myip_of_ids,
    },
};
module_platform_driver(myip_driver);
```

---

## 6. 주요 커널 API 패턴

| 패턴 | 함수 | 설명 |
|------|------|------|
| 메모리 매핑 | `devm_ioremap_resource()` | MMIO 영역을 커널 가상 주소로 매핑 |
| IRQ 등록 | `devm_request_irq()` | 인터럽트 핸들러 등록 |
| DMA 채널 | `dma_request_chan()` | [[DMA]] 엔진 API 채널 획득 |
| 사용자↔커널 복사 | `copy_to/from_user()` | 사용자 공간 버퍼 안전 접근 |
| 동기화 | `mutex`, `spinlock` | 임계 구역 보호 |
| 지연 작업 | `tasklet`, `workqueue` | [[Interrupt System]] 하단부 처리 |
| 장치 클래스 | `device_create()` | `/dev` 노드 자동 생성 (udev) |

---

## 7. 디버깅 도구

```bash
lsmod                          # 로드된 모듈 목록
cat /proc/devices              # 등록된 캐릭터/블록 장치
cat /sys/bus/platform/devices  # 플랫폼 장치 목록
cat /proc/interrupts           # IRQ 통계
strace ./myapp                 # 사용자 공간 시스템 콜 추적
ftrace / perf                  # 커널 함수 추적
```

---

## 8. 활용 사례

- **[[Zynq MPSoC]] PL IP 드라이버**: AXI 기반 커스텀 IP를 platform 드라이버로 노출
- **[[DMA]] 엔진 드라이버**: VDMA, CDMA 채널을 Linux DMA 엔진 API로 래핑
- **센서 드라이버**: I2C/SPI 온도·가속도 센서를 IIO(Industrial I/O) 서브시스템으로 등록
- **V4L2 카메라 드라이버**: MIPI CSI 수신기를 영상 캡처 장치로 추상화

---

## 참고

- [[Embedded Linux]] — 드라이버가 동작하는 OS 환경
- [[Device Tree]] — 드라이버·하드웨어 바인딩 메커니즘
- [[Interrupt System]] — IRQ 처리 상단부·하단부 구조
- [[DMA]] — 드라이버에서 DMA 엔진 활용
- [[Zynq MPSoC]] — 커스텀 IP 드라이버 개발 대상 플랫폼
