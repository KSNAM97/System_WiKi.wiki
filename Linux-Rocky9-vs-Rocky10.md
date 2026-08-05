# Rocky Linux 9 vs Rocky Linux 10 비교

## 버전 개요

| 항목 | Rocky Linux 9 | Rocky Linux 10 |
|------|-------------|--------------|
| 코드명 | Blue Onyx | Red Quartz |
| 출시일 | 2022년 7월 14일 | 2025년 6월 11일 |
| 커널 버전 | 5.14.0 계열 | 6.12.0 계열 |
| 최신 버전 | 9.7 | 10.1 |
| 활성 지원 종료 | 2027년 5월 31일 | 2030년 5월 31일 |
| EOL(수명 종료) | 2032년 5월 31일 | 2035년 5월 31일 |

---

## 주요 변경 사항

### 아키텍처 변경

| 항목 | Rocky Linux 9 | Rocky Linux 10 |
|------|-------------|--------------|
| x86 아키텍처 | x86-64-v2 이상 지원 | **x86-64-v3 이상 필요** (v2 지원 중단) |
| 32비트 패키지 | 일부 지원 | **완전 제거** |
| RISC-V | 미지원 | **신규 지원** |

> **주의**: Rocky Linux 10은 구형 CPU(x86-64-v2 전용)에서 동작하지 않는다.

### 소프트웨어 버전 업데이트

| 소프트웨어 | Rocky Linux 9 | Rocky Linux 10 |
|---------|-------------|--------------|
| Python | 3.9 | **3.12** |
| PHP | 8.1 | **8.3** |
| Rust | - | **1.84.1** |
| Go | - | **1.23** |
| PostgreSQL | 13 | **16.8** |
| MySQL | 8.0 | **8.4** |
| MariaDB | 10.5 | **10.11** |
| nginx | 1.20 | **1.26** |
| GDB | - | **14.2** |
| Grafana | - | **10.2.6** |

### 데스크톱/디스플레이

| 항목 | Rocky Linux 9 | Rocky Linux 10 |
|------|-------------|--------------|
| 디스플레이 서버 | X.Org / Wayland | **Wayland 기본** (X.Org 제거) |
| 원격 데스크톱 기본 | VNC | **RDP** (Remote Desktop Protocol) |

### 네트워크

| 항목 | Rocky Linux 9 | Rocky Linux 10 |
|------|-------------|--------------|
| DHCP 클라이언트 | dhclient | **NetworkManager에 통합** |
| DHCP 서버 | ISC DHCP Server | **Kea DHCP Server**로 대체 |

### 보안

| 항목 | Rocky Linux 9 | Rocky Linux 10 |
|------|-------------|--------------|
| 빌드 시스템 | Peridot | **Koji** |
| IMA 서명 | - | **지원** (커널 수준 파일 무결성 검증) |

---

## 주요 차이점 요약

### Rocky Linux 10의 신규 기능
- **커널 6.12**: 최신 하드웨어 지원, 성능 향상
- **RISC-V 아키텍처 지원**: 임베디드/서버 시장 확장
- **Wayland 전환 완료**: X.Org 완전 제거
- **RDP 기본 원격 데스크톱**: VNC 대체
- **Kea DHCP**: ISC DHCP 서버 대체, 현대적 API 지원
- **IMA (Integrity Measurement Architecture)**: 커널 레벨 파일 서명 검증
- **최신 개발 스택**: Python 3.12, PHP 8.3, Rust 1.84.1 등

### Rocky Linux 10에서 제거된 기능
- x86-64-v2 CPU 지원 (v3 이상만 지원)
- 모든 32비트(i686) 패키지
- X.Org 디스플레이 서버
- ISC DHCP Server

---

## 지원 수명 주기

```
Rocky Linux 8   (2021 ~ 2029)  ══════════════════════════╗
Rocky Linux 9   (2022 ~ 2032)    ══════════════════════════════════════╗
Rocky Linux 10  (2025 ~ 2035)          ════════════════════════════════════════════
```

| 기간 | 지원 내용 |
|------|---------|
| 출시 ~ 활성 지원 종료 | 새 기능 업데이트 + 보안 패치 |
| 활성 지원 종료 ~ EOL | 보안 패치만 |
| EOL 이후 | 지원 없음 |

---

## 마이그레이션 고려사항

Rocky Linux 9 → Rocky Linux 10 업그레이드 시 확인 사항:

1. **CPU 확인**: `grep -m1 flags /proc/cpuinfo | grep -o 'avx2'` 결과 있어야 함 (x86-64-v3 요건)
2. **32비트 패키지**: 의존성 제거 필요
3. **DHCP 서버**: ISC dhcpd 설정을 Kea로 마이그레이션
4. **X.Org 앱**: Wayland 호환 버전으로 교체
5. **원격 데스크톱**: VNC 설정을 RDP(xrdp)로 전환

---

## 참고 링크

- Rocky Linux 공식 사이트: https://rockylinux.org
- Rocky Linux 10 출시 발표: https://rockylinux.org/news/rocky-linux-10-0-ga-release/
- 버전 정보: https://wiki.rockylinux.org/rocky/version/
- 문서: https://docs.rockylinux.org
