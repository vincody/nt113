# HƯỚNG DẪN TRIỂN KHAI THIẾT KẾ TRÊN CISCO PACKET TRACER

> Phiên bản: **Cisco Packet Tracer 8.2.x**. Mô hình được **thu gọn quy mô** (mỗi khối lặp lại chỉ giữ 1 đại diện) nhưng giữ đầy đủ các chức năng chính của thiết kế ở mục 3: phân lớp, VLAN, HSRP, EtherChannel, OSPF, tường lửa phân vùng, DMZ, NAT, 2 ISP có failover, VPN site-to-site, VPN từ xa, Wi-Fi 802.1X qua WLC, Wi-Fi khách tách biệt, cô lập phòng thi và chi nhánh hoạt động khi mất WAN.

---

## 0. Mục lục

1. Phạm vi thu gọn và các điểm khác so với thiết kế thật
2. Topology tổng thể
3. Danh sách thiết bị Packet Tracer
4. Bảng nối dây
5. Bảng địa chỉ IP / VLAN dùng trong mô phỏng
6. Trình tự dựng mô hình
7. Cấu hình chi tiết từng thiết bị
8. Cấu hình máy chủ, PC, Wi-Fi (giao diện đồ họa)
9. Kịch bản kiểm thử và kết quả mong đợi
10. Lỗi thường gặp và cách xử lý

---

## 1. Phạm vi thu gọn và các điểm khác so với thiết kế thật

### 1.1 Ánh xạ thiết kế thật → mô phỏng

| Thành phần thiết kế thật | Trong Packet Tracer | Ghi chú |
|---|---|---|
| FortiGate 600F × 2 (HA) + SD-WAN | **EDGE-HQ** (ISR 2911): 2 ISP, NAT, IP SLA failover, IPsec + **ASA-HQ** (ASA 5506-X): phân vùng an ninh | PT không có FortiGate; chức năng được tách ra 2 thiết bị. PT không hỗ trợ ASA failover nên chỉ dùng 1 ASA |
| CORE-HQ-01/02 (C9500-48Y4C) | 2 × Catalyst 3650-24PS | HSRP, OSPF, EtherChannel |
| DIST-B-01/02 (C9500-24Y4C) | 2 × Catalyst 3650-24PS | HSRP, OSPF, EtherChannel |
| 41 switch truy cập trụ sở | 4 × 2960-24TT: ASW-A2 (tầng văn phòng), ASW-B1 (tầng phòng học), ASW-B7 (tầng thực hành), ASW-B10 (thư viện) | Mỗi loại tầng một đại diện |
| DC-SW-01/02 (Nexus) | 1 × 2960-24TT (DC-SW) + 1 × 2960 (DMZ-SW) | |
| Cụm máy chủ, ~30 VM | Server-PT: SRV-CORE (DNS, DHCP, RADIUS, Syslog, NTP), SRV-LMS, SRV-QL, WEB-DMZ, PC-RESEARCH | Mỗi vai trò một máy |
| WLC 9800-40 HA + 135 AP | 1 × WLC-3504 + 2 × LAP 3702i (trụ sở); 1 × AccessPoint-PT (chi nhánh) | |
| FW khách + FTTH | GW-GUEST-HQ (ISR 1941) nối thẳng ra "Internet" | |
| FW-HN-01/02 | EDGE-HN (ISR 2911); chính sách phòng thi bằng ACL trên CORE-HN | |
| Internet, 2 ISP | ISP1, ISP2 (ISR 2911), INET-SW, WEB-PUBLIC, PC-REMOTE | |

### 1.2 Giới hạn của Packet Tracer (cần nêu trong báo cáo)

| Tính năng thiết kế | Hạn chế PT | Cách xử lý trong mô phỏng |
|---|---|---|
| Tường lửa HA, WLC HA SSO | Không hỗ trợ | Dùng 1 thiết bị, chứng minh dự phòng ở lớp switch (HSRP) và ISP (IP SLA) |
| FlexConnect cho AP chi nhánh | Không hỗ trợ | Chi nhánh dùng AccessPoint-PT độc lập, WPA2-PSK, gắn VLAN 60 cục bộ |
| Captive portal khách | Không hỗ trợ | SSID khách dùng WPA2-PSK; vẫn chứng minh được tách mạng |
| Gán VLAN động theo nhóm RADIUS | Không hỗ trợ | Dùng 2 SSID riêng (Staff, Student) |
| Chính sách thi theo lịch (time-range) | Không hỗ trợ | ACL cố định; bật/tắt bằng `ip access-group` |
| 2 tunnel IPsec chạy OSPF | VTI/OSPF qua tunnel không ổn định trên PT | 1 tunnel crypto map qua ISP1 |
| EDGE-HN nối cả 2 core | ISR 2911 chỉ có 3 cổng GE | EDGE-HN chỉ nối CORE-HN-01; CORE-HN-02 nhận default route qua OSPF |
| Cổng 25G/100G, stack | Không có | Dùng cổng GE; EtherChannel thay cho stack |

### 1.3 Điều chỉnh địa chỉ so với mục 3.2

Giữa core và DIST-B là liên kết **định tuyến (L3)**, nên VLAN quản trị và VLAN AP của tòa B không thể kéo dài từ core. Mô phỏng (và cả thiết kế thật) bổ sung:
- **VLAN 12 AP-MGMT-B** 10.10.12.0/24, gateway trên DIST-B.
- **VLAN 13 MGMT-B** 10.10.13.0/24, gateway trên DIST-B.

AP tòa B tìm WLC qua DHCP option 43 (trường *WLC Address* của DHCP server PT).

---

## 2. Topology tổng thể

### 2.1 Sơ đồ khối

Các sơ đồ dưới đây xuất từ `SoDo_Topology.drawio` (mở bằng app.diagrams.net để chỉnh sửa).

![Tổng thể](images/01_tong_the.png)

*Hình 2.1 – Tổng thể.*

![Biên và DC](images/02_bien_dc.png)

*Hình 2.2 – Biên Internet và Data Center (cổng, IP).*

![Campus trụ sở](images/03_campus_tru_so.png)

*Hình 2.3 – Campus trụ sở: lõi, phân phối, truy cập.*

![Chi nhánh Hà Nội](images/04_chi_nhanh_hn.png)

*Hình 2.4 – Chi nhánh Hà Nội.*

Bản ASCII bên dưới giữ lại để tra nhanh trong trình soạn thảo văn bản.


Topology được tách thành 4 sơ đồ con để dễ đọc. Nhãn ở cuối sơ đồ này (ví dụ `G0/2 -> ASA-HQ G1/1`) chỉ ra chỗ nối sang sơ đồ khác.

#### Sơ đồ A – Kết nối Internet và WAN (2 ISP, 2 địa điểm)

```text
┌────────────┐                                                ┌────────────┐
│            │ G0/0 .2     G0/0 ┌──────────┐ G0/1     G0/0 .2 │            │
│            ├──────────────────┤   ISP1   ├──────────────────┤            │
│            │ 203.0.113.0/29   └─────┬────┘ 192.0.2.0/30     │            │
│            │                        │ G0/2 = .1             │            │
│            │                        │                       │            │
│  EDGE-HQ   │      ┌─────────────────┴────────────────┐      │  EDGE-HN   │
│  ISR 2911  │      │     INTERNET  100.64.0.0/24      │      │  ISR 2911  │
│            │      │            (INET-SW)             │      │            │
│    NAT     │      │  WEB-PUBLIC .100  PC-REMOTE .50  │      │    NAT     │
│   IP SLA   │      │          GW-GUEST-HQ .3          │      │   IP SLA   │
│   IPsec    │      └─────────────────┬────────────────┘      │   IPsec    │
│  Easy VPN  │                        │ G0/2 = .2             │            │
│            │ G0/1 .2     G0/0 ┌─────┴────┐ G0/1     G0/1 .6 │            │
│            ├──────────────────┤   ISP2   ├──────────────────┤            │
│            │ 198.51.100.0/29  └──────────┘ 192.0.2.4/30     │            │
└─────┬──────┘                                                └─────┬──────┘
      │             <==== IPsec site-to-site qua ISP1 ====>         │
      │                                                             │
G0/2 -> ASA-HQ G1/1                                     G0/2 -> CORE-HN-01 G1/0/24
10.255.0.24/30                                          10.255.2.0/30
```

#### Sơ đồ B – Trụ sở: tường lửa ASA-HQ và các vùng máy chủ

```text
                         EDGE-HQ G0/2  10.255.0.25
                                   │
                                   │ G1/1 outside 10.255.0.26 (sec 0)
                         ┌─────────┴─────────┐
                         │                   │
 DMZ-SW ──── G1/6 dmz ───┤                   ├─── G1/4 srv-core ─── DC-SW G0/1  VLAN 100
  (sec 50)               │                   │    (sec 90)          └ SRV-CORE   10.10.100.11
  └ WEB-DMZ              │                   │
    10.10.200.11         │      ASA-HQ       │
                         │    ASA 5506-X     ├─── G1/5 srv-app  ─── DC-SW G0/2  VLAN 110
                         │                   │    (sec 80)          ├ SRV-LMS    10.10.110.11
                         │                   │                      └ SRV-QL     10.10.110.31
                         │                   ├─── G1/7 research ─── DC-SW Fa0/24 VLAN 120
                         │                   │    (sec 70)          └ PC-RESEARCH 10.10.120.10
                         └───┬───────────┬───┘
                             │           │
                G1/2 inside1 │           │ G1/3 inside2
                  10.255.0.17│           │ 10.255.0.21
                             │           │
                  CORE-HQ-01 G1/0/24  CORE-HQ-02 G1/0/24
                     10.255.0.18         10.255.0.22
                    (đường chính)        (dự phòng)
```

#### Sơ đồ C – Trụ sở: lõi, phân phối, truy cập (campus)

```text
                              ASA inside1 .17               ASA inside2 .21
                                     │                             │
                                     │ G1/0/24 .18                 │ G1/0/24 .22
                              ┌──────┴──────┐               ┌──────┴──────┐
  WLC-HQ ────────────── G1/0/4┤ CORE-HQ-01  ╞═══ Po1 trunk ═╡ CORE-HQ-02  │
  (trunk 11,50,60,90)         │   HSRP .2   │               │   HSRP .3   │
  GW-GUEST-HQ ───────── G1/0/5┤  3650-24PS  │               │  3650-24PS  │
  (access VLAN 90)            └─┬────────┬──┘               └──┬────────┬─┘
                                │        │G1/0/3        G1/0/3 │        │
                                │        └────────┐    ┌───────┘        │
                                │            ┌────┴────┴────┐           │
                                │            │    ASW-A2    │           │
                                │            │ 2960 - tòa A │           │
                                │            └──────────────┘           │
                                │  PC-STAFF-A1, PRINTER-A2 (VLAN 20)    │
                                │  PC-ADMIN (VLAN 10), LAP-A2 (VLAN 11) │
                                │                                       │
                                │ L3 /30 full mesh:                     │
                                │ C1-D1  C1-D2  C2-D1  C2-D2            │
                                │                                       │
                         ┌──────┴──────┐                         ┌──────┴──────┐
                         │  DIST-B-01  ╞══════ Po1 trunk ════════╡  DIST-B-02  │
                         │   HSRP .2   │                         │   HSRP .3   │
                         │  3650-24PS  │                         │  3650-24PS  │
                         └──────┬──────┘                         └──────┬──────┘
                                │ G1/0/3-5                     G1/0/3-5 │
                        ════════╪═══════════════════╤═══════════════════╪════════
                                │                   │                   │
                                │                   │                   │
                           ┌────┴────┐         ┌────┴────┐         ┌────┴────┐
                           │ ASW-B1  │         │ ASW-B7  │         │ ASW-B10 │
                           └────┬────┘         └────┬────┘         └────┬────┘
                                │                   │                   │
                          PC-GV-B1             PC-LAB-1,2            PC-LIB
                          LAP-B1               VLAN 31               VLAN 40
                        VLAN 21,12            (LAB-F7)              (LIBRARY)
```

Ghi chú sơ đồ C:
- Đường đôi `═══` dưới DIST-B là đường gom: mỗi switch truy cập có 2 uplink, `G0/1` tới DIST-B-01 và `G0/2` tới DIST-B-02.
- Giữa core và dist là 4 liên kết L3 /30 nối chéo (full mesh), chi tiết ở bảng nối dây 4.3.
- ASW-A2 nối cả hai core qua `G1/0/3`.

#### Sơ đồ D – Chi nhánh Hà Nội

```text
          EDGE-HN G0/2  10.255.2.1
                    │
                    │ G1/0/24 .2
             ┌──────┴──────┐                 ┌─────────────┐
             │ CORE-HN-01  ╞══ Po1 trunk ════╡ CORE-HN-02  │
             │ HSRP active │                 │HSRP standby │
             │  3650-24PS  │                 │  3650-24PS  │
             └──────┬──────┘                 └──────┬──────┘
                    │ G1/0/1-4                      │ G1/0/1-4
    ═════╤══════════╧═══════╤══════════════════╤════╧═════════════╤══════
         │                  │                  │                  │
         │                  │                  │                  │
    ┌────┴────┐        ┌────┴────┐        ┌────┴────┐      ┌──────┴──────┐
    │ ASW-HN1 │        │ ASW-HN2 │        │ ASW-HN4 │      │  SRV-SW-HN  │
    └────┬────┘        └────┬────┘        └────┬────┘      └──┬───────┬──┘
         │                  │                  │              │       │
   PC-HN-STAFF         PC-EXAM-1,2          AP-HN         SRV-HN   EXAM-SRV
     VLAN 20            VLAN 30            VLAN 60        VLAN100  VLAN 110
                      (ACL EXAM-IN)       (Wi-Fi)        DNS,DHCP  web thi
                                                         RADIUS


```

Ghi chú sơ đồ D:
- Mỗi switch truy cập có 2 uplink: `G0/1` tới CORE-HN-01, `G0/2` tới CORE-HN-02.
- EDGE-HN chỉ nối CORE-HN-01 (hạn chế cổng của ISR 2911); CORE-HN-02 nhận default route qua OSPF.

### 2.2 Sơ đồ Mermaid (dùng để vẽ lại trong báo cáo)

```mermaid
flowchart TB
  subgraph INTERNET
    INETSW[INET-SW 100.64.0.0/24]
    WEBP[WEB-PUBLIC .100]
    REM[PC-REMOTE .50]
    ISP1[ISP1]
    ISP2[ISP2]
  end
  INETSW --- WEBP & REM
  ISP1 ---|G0/2 .1| INETSW
  ISP2 ---|G0/2 .2| INETSW

  subgraph HQ[TRỤ SỞ]
    EDGE[EDGE-HQ 2911]
    ASA[ASA-HQ 5506-X]
    C1[CORE-HQ-01 3650]
    C2[CORE-HQ-02 3650]
    D1[DIST-B-01 3650]
    D2[DIST-B-02 3650]
    A2[ASW-A2]
    B1[ASW-B1]
    B7[ASW-B7]
    B10[ASW-B10]
    DC[DC-SW]
    DMZ[DMZ-SW]
    WLC[WLC-HQ 3504]
    GG[GW-GUEST-HQ 1941]
  end
  ISP1 ---|G0/0 - G0/0| EDGE
  ISP2 ---|G0/0 - G0/1| EDGE
  EDGE ---|G0/2 - G1/1| ASA
  ASA ---|G1/2 - G1/0/24| C1
  ASA ---|G1/3 - G1/0/24| C2
  ASA ---|G1/4,G1/5,G1/7| DC
  ASA ---|G1/6| DMZ
  C1 ===|Po1| C2
  C1 --- D1 & D2
  C2 --- D1 & D2
  D1 ===|Po1| D2
  C1 & C2 --- A2
  D1 & D2 --- B1 & B7 & B10
  C1 --- WLC
  C1 ---|VLAN 90| GG
  GG ---|G0/1 .3| INETSW

  subgraph HN[CHI NHÁNH HÀ NỘI]
    EHN[EDGE-HN 2911]
    K1[CORE-HN-01]
    K2[CORE-HN-02]
    H1[ASW-HN1]
    H2[ASW-HN2]
    H4[ASW-HN4]
    HS[SRV-SW-HN]
  end
  ISP1 ---|G0/1 - G0/0| EHN
  ISP2 ---|G0/1 - G0/1| EHN
  EHN ---|G0/2 - G1/0/24| K1
  K1 ===|Po1| K2
  K1 & K2 --- H1 & H2 & H4 & HS
  EDGE -. IPsec site-to-site .- EHN
```

### 2.3 Gợi ý bố trí trên màn hình Packet Tracer

- Dùng **Logical workspace**, chia 3 vùng bằng công cụ *Rectangle* hoặc *Note*:
  - **INTERNET** ở giữa, phía trên.
  - **TRỤ SỞ TP.HCM** bên trái, chia nhỏ: Biên/DC (tòa A tầng 1), Tòa A, Tòa B, DMZ.
  - **CHI NHÁNH HÀ NỘI** bên phải.
- Đặt nhãn (Note) cho mỗi VLAN và subnet cạnh switch truy cập.
- Tùy chọn: dùng **Physical workspace** tạo 2 thành phố HCM và Hà Nội, trong HCM tạo 2 tòa nhà A, B và đặt rack đúng tầng để minh họa sơ đồ vật lý.

---

## 3. Danh sách thiết bị Packet Tracer

| # | Tên (hostname) | Model PT | Vai trò | Module cần thêm |
|---|---|---|---|---|
| 1 | ISP1 | ISR 2911 | Nhà mạng 1 | — |
| 2 | ISP2 | ISR 2911 | Nhà mạng 2 | — |
| 3 | INET-SW | 2960-24TT | Mạng Internet giả lập | — |
| 4 | WEB-PUBLIC | Server-PT | Web và DNS ngoài Internet | — |
| 5 | PC-REMOTE | PC-PT | Nhân viên làm việc từ xa (VPN) | — |
| 6 | EDGE-HQ | ISR 2911 | Router biên trụ sở | License securityk9 |
| 7 | ASA-HQ | ASA 5506-X | Tường lửa phân vùng | — |
| 8 | CORE-HQ-01 | 3650-24PS | Lõi | **AC-POWER-SUPPLY** |
| 9 | CORE-HQ-02 | 3650-24PS | Lõi | **AC-POWER-SUPPLY** |
| 10 | DIST-B-01 | 3650-24PS | Phân phối tòa B | **AC-POWER-SUPPLY** |
| 11 | DIST-B-02 | 3650-24PS | Phân phối tòa B | **AC-POWER-SUPPLY** |
| 12 | ASW-A2 | 2960-24TT | Truy cập tòa A tầng 2 | — |
| 13 | ASW-B1 | 2960-24TT | Truy cập tòa B tầng 1 (phòng học) | — |
| 14 | ASW-B7 | 2960-24TT | Truy cập tòa B tầng 7 (thực hành) | — |
| 15 | ASW-B10 | 2960-24TT | Truy cập tòa B tầng 10 (thư viện) | — |
| 16 | DC-SW | 2960-24TT | Switch máy chủ | — |
| 17 | DMZ-SW | 2960-24TT | Switch DMZ | — |
| 18 | WLC-HQ | WLC-3504 | Wireless LAN Controller | — |
| 19 | LAP-A2, LAP-B1 | 3702i (LAP) | AP do WLC quản lý | **Power Adapter** (2960 không có PoE) |
| 20 | GW-GUEST-HQ | ISR 1941 | Gateway mạng khách | — |
| 21 | SRV-CORE | Server-PT | DNS, DHCP, AAA (RADIUS), Syslog, NTP | — |
| 22 | SRV-LMS | Server-PT | LMS (HTTP) | — |
| 23 | SRV-QL | Server-PT | Hệ thống quản lý (HTTP) | — |
| 24 | WEB-DMZ | Server-PT | Website công khai | — |
| 25 | PC-RESEARCH | PC-PT | Đại diện VM nghiên cứu | — |
| 26 | PC-STAFF-A1, PC-ADMIN, PC-GV-B1, PC-LAB-1, PC-LAB-2, PC-LIB | PC-PT | Người dùng | — |
| 27 | PRINTER-A2 | Printer-PT | Máy in | — |
| 28 | LAPTOP-STAFF, LAPTOP-STU | Laptop-PT | Client Wi-Fi nội bộ | Thay card bằng **WPC300N** |
| 29 | PHONE-GUEST | Smartphone-PT | Client Wi-Fi khách | — |
| 30 | EDGE-HN | ISR 2911 | Router biên chi nhánh | License securityk9 |
| 31 | CORE-HN-01, CORE-HN-02 | 3650-24PS | Lõi chi nhánh | **AC-POWER-SUPPLY** |
| 32 | ASW-HN1, ASW-HN2, ASW-HN4 | 2960-24TT | Tầng 1 (VP), tầng 2 (thi), tầng 4 (học) | — |
| 33 | SRV-SW-HN | 2960-24TT | Switch máy chủ chi nhánh | — |
| 34 | SRV-HN | Server-PT | RODC giả lập: DNS, DHCP, AAA | — |
| 35 | EXAM-SRV | Server-PT | Máy chủ thi (HTTP) | — |
| 36 | PC-HN-STAFF, PC-EXAM-1, PC-EXAM-2 | PC-PT | Người dùng chi nhánh | — |
| 37 | AP-HN | AccessPoint-PT | Wi-Fi chi nhánh | — |
| 38 | LAPTOP-HN | Laptop-PT | Client Wi-Fi chi nhánh | WPC300N |

**Tổng:** 9 router/tường lửa/WLC, 19 switch, 8 server, khoảng 15 thiết bị đầu cuối.

---

## 4. Bảng nối dây

Quy ước loại cáp: **ST** = Copper Straight-Through, **CO** = Copper Cross-Over. Dùng cáp như sau:
- Cùng loại thiết bị (switch–switch, router–router, router–ASA, router–PC) → CO.
- Khác loại → ST.

### 4.1 Internet

| # | Thiết bị A | Cổng A | Thiết bị B | Cổng B | Cáp |
|---|---|---|---|---|---|
| 1 | ISP1 | G0/0 | EDGE-HQ | G0/0 | CO |
| 2 | ISP2 | G0/0 | EDGE-HQ | G0/1 | CO |
| 3 | ISP1 | G0/1 | EDGE-HN | G0/0 | CO |
| 4 | ISP2 | G0/1 | EDGE-HN | G0/1 | CO |
| 5 | ISP1 | G0/2 | INET-SW | G0/1 | ST |
| 6 | ISP2 | G0/2 | INET-SW | G0/2 | ST |
| 7 | WEB-PUBLIC | Fa0 | INET-SW | Fa0/1 | ST |
| 8 | PC-REMOTE | Fa0 | INET-SW | Fa0/2 | ST |
| 9 | GW-GUEST-HQ | G0/1 | INET-SW | Fa0/3 | ST |

### 4.2 Trụ sở – biên và DC

| # | Thiết bị A | Cổng A | Thiết bị B | Cổng B | Cáp |
|---|---|---|---|---|---|
| 10 | EDGE-HQ | G0/2 | ASA-HQ | G1/1 | CO |
| 11 | ASA-HQ | G1/2 | CORE-HQ-01 | G1/0/24 | ST |
| 12 | ASA-HQ | G1/3 | CORE-HQ-02 | G1/0/24 | ST |
| 13 | ASA-HQ | G1/4 | DC-SW | G0/1 | ST |
| 14 | ASA-HQ | G1/5 | DC-SW | G0/2 | ST |
| 15 | ASA-HQ | G1/7 | DC-SW | Fa0/24 | ST |
| 16 | ASA-HQ | G1/6 | DMZ-SW | Fa0/24 | ST |
| 17 | SRV-CORE | Fa0 | DC-SW | Fa0/1 | ST |
| 18 | SRV-LMS | Fa0 | DC-SW | Fa0/11 | ST |
| 19 | SRV-QL | Fa0 | DC-SW | Fa0/12 | ST |
| 20 | PC-RESEARCH | Fa0 | DC-SW | Fa0/21 | ST |
| 21 | WEB-DMZ | Fa0 | DMZ-SW | Fa0/1 | ST |

### 4.3 Trụ sở – lõi, phân phối, truy cập

| # | Thiết bị A | Cổng A | Thiết bị B | Cổng B | Cáp | Ghi chú |
|---|---|---|---|---|---|---|
| 22 | CORE-HQ-01 | G1/0/21 | CORE-HQ-02 | G1/0/21 | CO | Po1 |
| 23 | CORE-HQ-01 | G1/0/22 | CORE-HQ-02 | G1/0/22 | CO | Po1 |
| 24 | CORE-HQ-01 | G1/0/1 | DIST-B-01 | G1/0/1 | CO | L3 10.255.0.0/30 |
| 25 | CORE-HQ-01 | G1/0/2 | DIST-B-02 | G1/0/2 | CO | L3 10.255.0.4/30 |
| 26 | CORE-HQ-02 | G1/0/2 | DIST-B-01 | G1/0/2 | CO | L3 10.255.0.8/30 |
| 27 | CORE-HQ-02 | G1/0/1 | DIST-B-02 | G1/0/1 | CO | L3 10.255.0.12/30 |
| 28 | DIST-B-01 | G1/0/21 | DIST-B-02 | G1/0/21 | CO | Po1 |
| 29 | DIST-B-01 | G1/0/22 | DIST-B-02 | G1/0/22 | CO | Po1 |
| 30 | CORE-HQ-01 | G1/0/3 | ASW-A2 | G0/1 | CO | Trunk |
| 31 | CORE-HQ-02 | G1/0/3 | ASW-A2 | G0/2 | CO | Trunk |
| 32 | CORE-HQ-01 | G1/0/4 | WLC-HQ | G1/0/1 (GigabitEthernet1) | ST | Trunk, native VLAN 11 |
| 33 | CORE-HQ-01 | G1/0/5 | GW-GUEST-HQ | G0/0 | ST | Access VLAN 90 |
| 34 | DIST-B-01 | G1/0/3 | ASW-B1 | G0/1 | CO | Trunk |
| 35 | DIST-B-02 | G1/0/3 | ASW-B1 | G0/2 | CO | Trunk |
| 36 | DIST-B-01 | G1/0/4 | ASW-B7 | G0/1 | CO | Trunk |
| 37 | DIST-B-02 | G1/0/4 | ASW-B7 | G0/2 | CO | Trunk |
| 38 | DIST-B-01 | G1/0/5 | ASW-B10 | G0/1 | CO | Trunk |
| 39 | DIST-B-02 | G1/0/5 | ASW-B10 | G0/2 | CO | Trunk |
| 40 | PC-STAFF-A1 | Fa0 | ASW-A2 | Fa0/1 | ST | VLAN 20 |
| 41 | PRINTER-A2 | Fa0 | ASW-A2 | Fa0/2 | ST | VLAN 20 |
| 42 | PC-ADMIN | Fa0 | ASW-A2 | Fa0/5 | ST | VLAN 10 |
| 43 | LAP-A2 | G0 | ASW-A2 | Fa0/10 | ST | VLAN 11 |
| 44 | PC-GV-B1 | Fa0 | ASW-B1 | Fa0/1 | ST | VLAN 21 |
| 45 | LAP-B1 | G0 | ASW-B1 | Fa0/10 | ST | VLAN 12 |
| 46 | PC-LAB-1 | Fa0 | ASW-B7 | Fa0/1 | ST | VLAN 31 |
| 47 | PC-LAB-2 | Fa0 | ASW-B7 | Fa0/2 | ST | VLAN 31 |
| 48 | PC-LIB | Fa0 | ASW-B10 | Fa0/1 | ST | VLAN 40 |

### 4.4 Chi nhánh Hà Nội

| # | Thiết bị A | Cổng A | Thiết bị B | Cổng B | Cáp | Ghi chú |
|---|---|---|---|---|---|---|
| 49 | EDGE-HN | G0/2 | CORE-HN-01 | G1/0/24 | ST | L3 10.255.2.0/30 |
| 50 | CORE-HN-01 | G1/0/21 | CORE-HN-02 | G1/0/21 | CO | Po1 |
| 51 | CORE-HN-01 | G1/0/22 | CORE-HN-02 | G1/0/22 | CO | Po1 |
| 52 | CORE-HN-01 / 02 | G1/0/1 | ASW-HN1 | G0/1 / G0/2 | CO | Trunk |
| 53 | CORE-HN-01 / 02 | G1/0/2 | ASW-HN2 | G0/1 / G0/2 | CO | Trunk |
| 54 | CORE-HN-01 / 02 | G1/0/3 | ASW-HN4 | G0/1 / G0/2 | CO | Trunk |
| 55 | CORE-HN-01 / 02 | G1/0/4 | SRV-SW-HN | G0/1 / G0/2 | CO | Trunk |
| 56 | PC-HN-STAFF | Fa0 | ASW-HN1 | Fa0/1 | ST | VLAN 20 |
| 57 | PC-EXAM-1 | Fa0 | ASW-HN2 | Fa0/1 | ST | VLAN 30 |
| 58 | PC-EXAM-2 | Fa0 | ASW-HN2 | Fa0/2 | ST | VLAN 30 |
| 59 | AP-HN | Port 0 | ASW-HN4 | Fa0/1 | ST | VLAN 60 |
| 60 | SRV-HN | Fa0 | SRV-SW-HN | Fa0/1 | ST | VLAN 100 |
| 61 | EXAM-SRV | Fa0 | SRV-SW-HN | Fa0/2 | ST | VLAN 110 |

Dòng 52–55: CORE-HN-01 G1/0/x nối G0/1 của switch truy cập, CORE-HN-02 G1/0/x nối G0/2.

---

## 5. Bảng địa chỉ IP và VLAN dùng trong mô phỏng

### 5.1 Trụ sở – VLAN người dùng (gateway HSRP)

| VLAN | Tên | Subnet | VIP HSRP | Switch 1 (.2) | Switch 2 (.3) | Active | DHCP |
|---|---|---|---|---|---|---|---|
| 10 | MGMT-NET | 10.10.10.0/24 | .1 | CORE-HQ-01 | CORE-HQ-02 | CORE-01 | Tĩnh |
| 11 | AP-MGMT-A | 10.10.11.0/24 | .1 | CORE-HQ-01 | CORE-HQ-02 | CORE-02 | SRV-CORE |
| 20 | STAFF-A | 10.10.20.0/24 | .1 | CORE-HQ-01 | CORE-HQ-02 | CORE-01 | SRV-CORE |
| 50 | WIFI-STAFF | 10.10.56.0/22 | 10.10.56.1 | CORE-HQ-01 | CORE-HQ-02 | CORE-01 | SRV-CORE |
| 60 | WIFI-STUDENT | 10.10.64.0/20 | 10.10.64.1 | CORE-HQ-01 | CORE-HQ-02 | CORE-02 | SRV-CORE |
| 90 | GUEST | 172.16.0.0/22 | — (GW 172.16.0.1) | Không SVI | Không SVI | — | GW-GUEST-HQ |
| 12 | AP-MGMT-B | 10.10.12.0/24 | .1 | DIST-B-01 | DIST-B-02 | DIST-02 | SRV-CORE |
| 13 | MGMT-B | 10.10.13.0/24 | .1 | DIST-B-01 | DIST-B-02 | DIST-01 | Tĩnh |
| 21 | STAFF-B | 10.10.21.0/24 | .1 | DIST-B-01 | DIST-B-02 | DIST-01 | SRV-CORE |
| 31 | LAB-F7 | 10.10.32.0/23 | 10.10.32.1 | DIST-B-01 | DIST-B-02 | DIST-01 | SRV-CORE |
| 40 | LIBRARY | 10.10.40.0/24 | .1 | DIST-B-01 | DIST-B-02 | DIST-02 | SRV-CORE |
| 998 | NATIVE | — | — | — | — | — | — |
| 999 | BLACKHOLE | — | — | — | — | — | — |

### 5.2 Trụ sở – vùng máy chủ (gateway trên ASA)

| Vùng ASA | Cổng | Security level | Subnet | Gateway | Máy |
|---|---|---|---|---|---|
| outside | G1/1 | 0 | 10.255.0.24/30 | — | ASA .26, EDGE-HQ .25 |
| inside1 | G1/2 | 100 | 10.255.0.16/30 | — | ASA .17, CORE-HQ-01 .18 |
| inside2 | G1/3 | 100 | 10.255.0.20/30 | — | ASA .21, CORE-HQ-02 .22 |
| srv-core | G1/4 | 90 | 10.10.100.0/24 | 10.10.100.1 | SRV-CORE 10.10.100.11 |
| srv-app | G1/5 | 80 | 10.10.110.0/24 | 10.10.110.1 | SRV-LMS .11, SRV-QL .31 |
| dmz | G1/6 | 50 | 10.10.200.0/24 | 10.10.200.1 | WEB-DMZ .11 |
| research | G1/7 | 70 | 10.10.120.0/23 | 10.10.120.1 | PC-RESEARCH 10.10.120.10 |

### 5.3 Trụ sở – địa chỉ tĩnh khác

| Thiết bị | Địa chỉ |
|---|---|
| Liên kết L3 core–dist | 10.255.0.0/30 (C1 .1 – D1 .2), 10.255.0.4/30 (C1 .5 – D2 .6), 10.255.0.8/30 (C2 .9 – D1 .10), 10.255.0.12/30 (C2 .13 – D2 .14) |
| Loopback (router-id) | CORE-HQ-01 10.255.255.1, CORE-HQ-02 .2, DIST-B-01 .3, DIST-B-02 .4 |
| ASW-A2 (SVI VLAN 10) | 10.10.10.21 |
| ASW-B1 / ASW-B7 / ASW-B10 (SVI VLAN 13) | 10.10.13.21 / .22 / .23 |
| DC-SW (SVI VLAN 100) | 10.10.100.5 |
| WLC-HQ management | 10.10.11.10/24, GW 10.10.11.1 |
| WLC dynamic interfaces | VLAN 50: 10.10.56.10 · VLAN 60: 10.10.64.10 · VLAN 90: 172.16.0.10 |
| PC-ADMIN | 10.10.10.50/24, GW 10.10.10.1, DNS 10.10.100.11 |
| PRINTER-A2 | 10.10.20.5/24, GW 10.10.20.1 |

### 5.4 Chi nhánh Hà Nội

| VLAN | Tên | Subnet | VIP | CORE-HN-01 | CORE-HN-02 | DHCP |
|---|---|---|---|---|---|---|
| 10 | MGMT-NET | 10.20.10.0/24 | .1 | .2 (active) | .3 | Tĩnh |
| 20 | STAFF | 10.20.20.0/24 | .1 | .2 (active) | .3 | SRV-HN |
| 30 | EXAM-F2 | 10.20.30.0/24 | .1 | .2 (active) | .3 | SRV-HN |
| 60 | WIFI-STUDENT | 10.20.52.0/22 | 10.20.52.1 | .2 (active) | .3 | SRV-HN |
| 100 | SRV-LOCAL | 10.20.100.0/24 | .1 | .2 (active) | .3 | Tĩnh: SRV-HN .11 |
| 110 | EXAM-SRV | 10.20.110.0/24 | .1 | .2 (active) | .3 | Tĩnh: EXAM-SRV .11 |

- Liên kết EDGE-HN ↔ CORE-HN-01: 10.255.2.0/30 (EDGE .1, CORE .2).
- Loopback: CORE-HN-01 10.255.255.11, CORE-HN-02 .12, EDGE-HN .13.
- Switch truy cập (SVI VLAN 10): ASW-HN1 .21, ASW-HN2 .22, ASW-HN4 .23, SRV-SW-HN .24.

### 5.5 Internet, ISP, VPN

| Liên kết / Đối tượng | Subnet | Địa chỉ |
|---|---|---|
| ISP1 ↔ EDGE-HQ | 203.0.113.0/29 | ISP1 .1, EDGE-HQ .2, **WEB-DMZ public .3** (static NAT) |
| ISP2 ↔ EDGE-HQ | 198.51.100.0/29 | ISP2 .1, EDGE-HQ .2 |
| ISP1 ↔ EDGE-HN | 192.0.2.0/30 | ISP1 .1, EDGE-HN .2 |
| ISP2 ↔ EDGE-HN | 192.0.2.4/30 | ISP2 .5, EDGE-HN .6 |
| Internet backbone | 100.64.0.0/24 | ISP1 .1, ISP2 .2, GW-GUEST-HQ .3, PC-REMOTE .50, WEB-PUBLIC .100 |
| Pool VPN từ xa | 10.30.0.0/24 | 10.30.0.10 – 10.30.0.200 |

### 5.6 Tài khoản và mật khẩu dùng trong mô phỏng

| Mục đích | Giá trị |
|---|---|
| enable secret | `Yd@2026` |
| Tài khoản quản trị SSH/console | `admin` / `Admin@2026` |
| Khóa IPsec site-to-site | `YdS2S@2026` |
| Easy VPN group / key | `YD-VPN` / `YdVpn@2026` |
| Tài khoản VPN | `vpnuser01` / `Vpn@2026` |
| RADIUS shared secret | `Radius@2026` |
| Tài khoản Wi-Fi 802.1X | `staff01` / `Staff@2026`, `sv01` / `Sv@2026` |
| PSK SSID khách (HQ) | `Guest@2026` |
| PSK Wi-Fi chi nhánh | `HnStudent@2026` |

---

## 6. Trình tự dựng mô hình

1. Đặt toàn bộ thiết bị theo mục 3; đổi *Display Name* đúng hostname.
2. **Thêm module trước khi nối dây:**
   - 3650-24PS: tắt nguồn, kéo **AC-POWER-SUPPLY** vào khe nguồn, bật lại.
   - LAP 3702i: kéo **Power Adapter** vào.
   - Laptop: tắt nguồn, thay card mạng bằng **WPC300N**.
3. Nối dây theo mục 4 (đúng cổng, đúng loại cáp).
4. Kích hoạt license securityk9 trên EDGE-HQ và EDGE-HN (mục 7.4), lưu cấu hình, reload.
5. Cấu hình theo thứ tự:
   1. ISP1, ISP2
   2. Switch truy cập
   3. Core và Dist (VLAN, trunk, EtherChannel, HSRP, OSPF)
   4. ASA-HQ
   5. EDGE-HQ
   6. Server (DHCP, DNS, AAA)
   7. WLC và AP
   8. GW-GUEST-HQ
   9. Chi nhánh
   10. IPsec
6. Ở chế độ Realtime, bấm **Fast Forward Time** vài lần cho STP, HSRP, OSPF và DHCP hội tụ.
7. Chạy kịch bản kiểm thử (mục 9), chụp ảnh màn hình đưa vào báo cáo.
8. `copy running-config startup-config` (hoặc `write memory`) trên mọi thiết bị, rồi lưu file `.pkt`.

---

## 7. Cấu hình chi tiết từng thiết bị

> Dán từng khối vào CLI (chế độ `enable` → `configure terminal`). Các dòng bắt đầu bằng `!` là chú thích, PT bỏ qua.

### 7.0 Khối cấu hình chung (dán vào MỌI switch/router, trừ ASA và ISP)

```
no ip domain-lookup
enable secret Yd@2026
username admin privilege 15 secret Admin@2026
ip domain-name yd.edu.vn
service password-encryption
banner motd # Thiet bi Truong Dai hoc Y - Chi nguoi duoc phep truy cap #
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
ip access-list standard MGMT-ONLY
 permit 10.10.10.0 0.0.0.255
 permit 10.10.13.0 0.0.0.255
 permit 10.20.10.0 0.0.0.255
line console 0
 login local
 logging synchronous
 exec-timeout 15 0
line vty 0 15
 login local
 transport input ssh
 access-class MGMT-ONLY in
 exec-timeout 15 0
logging host 10.10.100.11
ntp server 10.10.100.11
```

> Ở chi nhánh, thay `logging host` và `ntp server` bằng `10.20.100.11`. Câu lệnh `crypto key generate rsa ...` trong PT có thể hỏi số bit; nếu hỏi thì nhập `1024`.

### 7.1 ISP1

```
enable
configure terminal
hostname ISP1
no ip domain-lookup
interface g0/0
 description Kenh leased line toi EDGE-HQ
 ip address 203.0.113.1 255.255.255.248
 no shutdown
interface g0/1
 description Kenh leased line toi EDGE-HN
 ip address 192.0.2.1 255.255.255.252
 no shutdown
interface g0/2
 description Internet backbone
 ip address 100.64.0.1 255.255.255.0
 no shutdown
ip route 198.51.100.0 255.255.255.248 100.64.0.2
ip route 192.0.2.4 255.255.255.252 100.64.0.2
end
write memory
```

### 7.2 ISP2

```
enable
configure terminal
hostname ISP2
no ip domain-lookup
interface g0/0
 description Kenh leased line toi EDGE-HQ
 ip address 198.51.100.1 255.255.255.248
 no shutdown
interface g0/1
 description Kenh leased line toi EDGE-HN
 ip address 192.0.2.5 255.255.255.252
 no shutdown
interface g0/2
 description Internet backbone
 ip address 100.64.0.2 255.255.255.0
 no shutdown
ip route 203.0.113.0 255.255.255.248 100.64.0.1
ip route 192.0.2.0 255.255.255.252 100.64.0.1
end
write memory
```

INET-SW: để mặc định (tất cả cổng VLAN 1), không cần cấu hình.

### 7.3 Switch truy cập trụ sở

#### ASW-A2 (tòa A tầng 2)

```
enable
configure terminal
hostname ASW-A2
! + Khoi cau hinh chung 7.0
vlan 10
 name MGMT-NET
vlan 11
 name AP-MGMT-A
vlan 20
 name STAFF-A
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
ip dhcp snooping
ip dhcp snooping vlan 11,20
no ip dhcp snooping information option
!
interface range g0/1-2
 description Uplink toi CORE-HQ-01/02
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20
 ip dhcp snooping trust
 no shutdown
!
interface range fa0/1-2
 description PC/May in VLAN 20
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
 ip dhcp snooping limit rate 15
!
interface fa0/5
 description PC-ADMIN VLAN 10
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface fa0/10
 description LAP-A2 VLAN 11
 switchport mode access
 switchport access vlan 11
 spanning-tree portfast
!
interface range fa0/3-4, fa0/6-9, fa0/11-24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface vlan 10
 ip address 10.10.10.21 255.255.255.0
 no shutdown
ip default-gateway 10.10.10.1
end
write memory
```

#### ASW-B1 (tòa B tầng 1 – phòng học)

```
enable
configure terminal
hostname ASW-B1
! + Khoi cau hinh chung 7.0
vlan 12
 name AP-MGMT-B
vlan 13
 name MGMT-B
vlan 21
 name STAFF-B
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
ip dhcp snooping
ip dhcp snooping vlan 12,21
no ip dhcp snooping information option
!
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21
 ip dhcp snooping trust
 no shutdown
!
interface fa0/1
 description PC giang vien VLAN 21
 switchport mode access
 switchport access vlan 21
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface fa0/10
 description LAP-B1 VLAN 12
 switchport mode access
 switchport access vlan 12
 spanning-tree portfast
!
interface range fa0/2-9, fa0/11-24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface vlan 13
 ip address 10.10.13.21 255.255.255.0
 no shutdown
ip default-gateway 10.10.13.1
end
write memory
```

#### ASW-B7 (tòa B tầng 7 – phòng thực hành)

```
enable
configure terminal
hostname ASW-B7
! + Khoi cau hinh chung 7.0
vlan 13
 name MGMT-B
vlan 31
 name LAB-F7
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
ip dhcp snooping
ip dhcp snooping vlan 31
no ip dhcp snooping information option
!
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 13,31
 ip dhcp snooping trust
 no shutdown
!
interface range fa0/1-2
 description PC phong thuc hanh VLAN 31
 switchport mode access
 switchport access vlan 31
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range fa0/3-24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface vlan 13
 ip address 10.10.13.22 255.255.255.0
 no shutdown
ip default-gateway 10.10.13.1
end
write memory
```

#### ASW-B10 (tòa B tầng 10 – thư viện)

```
enable
configure terminal
hostname ASW-B10
! + Khoi cau hinh chung 7.0
vlan 13
 name MGMT-B
vlan 40
 name LIBRARY
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
ip dhcp snooping
ip dhcp snooping vlan 40
no ip dhcp snooping information option
!
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 13,40
 ip dhcp snooping trust
 no shutdown
!
interface fa0/1
 description PC tra cuu thu vien VLAN 40
 switchport mode access
 switchport access vlan 40
 switchport port-security
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range fa0/2-24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface vlan 13
 ip address 10.10.13.23 255.255.255.0
 no shutdown
ip default-gateway 10.10.13.1
end
write memory
```

#### DC-SW

```
enable
configure terminal
hostname DC-SW
! + Khoi cau hinh chung 7.0
vlan 100
 name SRV-CORE
vlan 110
 name SRV-APP
vlan 120
 name RESEARCH
vlan 999
 name BLACKHOLE
interface g0/1
 description Toi ASA G1/4 (srv-core)
 switchport mode access
 switchport access vlan 100
interface g0/2
 description Toi ASA G1/5 (srv-app)
 switchport mode access
 switchport access vlan 110
interface fa0/24
 description Toi ASA G1/7 (research)
 switchport mode access
 switchport access vlan 120
interface fa0/1
 description SRV-CORE
 switchport mode access
 switchport access vlan 100
 spanning-tree portfast
interface range fa0/11-12
 description SRV-LMS, SRV-QL
 switchport mode access
 switchport access vlan 110
 spanning-tree portfast
interface fa0/21
 description PC-RESEARCH
 switchport mode access
 switchport access vlan 120
 spanning-tree portfast
interface range fa0/2-10, fa0/13-20, fa0/22-23
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 100
 ip address 10.10.100.5 255.255.255.0
 no shutdown
ip default-gateway 10.10.100.1
end
write memory
```

> Lưu ý: SSH tới DC-SW từ PC-ADMIN phải đi qua ASA (inside → srv-core, được phép theo security level).

**DMZ-SW:** chỉ cần `hostname DMZ-SW` và khối chung 7.0; mọi cổng để VLAN 1.

### 7.4 Kích hoạt license security trên ISR 2911 (EDGE-HQ, EDGE-HN)

```
enable
configure terminal
license boot module c2900 technology-package securityk9
! Go "yes" de chap nhan
end
write memory
reload
```

Kiểm tra lại bằng `show version` (dòng *Technology Package License*: `securityk9 ... Permanent/EvalRightToUse`).

### 7.5 CORE-HQ-01

```
enable
configure terminal
hostname CORE-HQ-01
! + Khoi cau hinh chung 7.0
ip routing
spanning-tree mode rapid-pvst
!
vlan 10
 name MGMT-NET
vlan 11
 name AP-MGMT-A
vlan 20
 name STAFF-A
vlan 50
 name WIFI-STAFF
vlan 60
 name WIFI-STUDENT
vlan 90
 name GUEST
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
!
! Root STP trung voi HSRP active
spanning-tree vlan 10,20,50 root primary
spanning-tree vlan 11,60 root secondary
!
! ---- EtherChannel toi CORE-HQ-02 ----
interface range g1/0/21-22
 description Po1 toi CORE-HQ-02
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20,50,60
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20,50,60
!
! ---- Lien ket L3 toi DIST-B ----
interface g1/0/1
 description L3 toi DIST-B-01 G1/0/1
 no switchport
 ip address 10.255.0.1 255.255.255.252
 no shutdown
interface g1/0/2
 description L3 toi DIST-B-02 G1/0/2
 no switchport
 ip address 10.255.0.5 255.255.255.252
 no shutdown
!
! ---- Truy cap toa A, WLC, guest ----
interface g1/0/3
 description Trunk toi ASW-A2 G0/1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20
 no shutdown
interface g1/0/4
 description Trunk toi WLC-HQ
 switchport mode trunk
 switchport trunk native vlan 11
 switchport trunk allowed vlan 11,50,60,90
 no shutdown
interface g1/0/5
 description Toi GW-GUEST-HQ (chi L2 VLAN 90)
 switchport mode access
 switchport access vlan 90
 spanning-tree portfast
 no shutdown
!
! ---- Lien ket toi ASA inside1 ----
interface g1/0/24
 description L3 toi ASA-HQ G1/2 inside1
 no switchport
 ip address 10.255.0.18 255.255.255.252
 no shutdown
!
interface range g1/0/6-20, g1/0/23
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface loopback 0
 ip address 10.255.255.1 255.255.255.255
!
track 1 interface g1/0/24 line-protocol
!
! ---- SVI + HSRP ----
interface vlan 10
 description MGMT-NET
 ip address 10.10.10.2 255.255.255.0
 standby version 2
 standby 10 ip 10.10.10.1
 standby 10 priority 110
 standby 10 preempt
 standby 10 track 1 decrement 20
 no shutdown
interface vlan 11
 description AP-MGMT-A
 ip address 10.10.11.2 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 11 ip 10.10.11.1
 standby 11 priority 100
 standby 11 preempt
 no shutdown
interface vlan 20
 description STAFF-A
 ip address 10.10.20.2 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 20 ip 10.10.20.1
 standby 20 priority 110
 standby 20 preempt
 standby 20 track 1 decrement 20
 no shutdown
interface vlan 50
 description WIFI-STAFF
 ip address 10.10.56.2 255.255.252.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 50 ip 10.10.56.1
 standby 50 priority 110
 standby 50 preempt
 standby 50 track 1 decrement 20
 no shutdown
interface vlan 60
 description WIFI-STUDENT
 ip address 10.10.64.2 255.255.240.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 60 ip 10.10.64.1
 standby 60 priority 100
 standby 60 preempt
 no shutdown
!
! ---- Dinh tuyen ----
ip route 0.0.0.0 0.0.0.0 10.255.0.17
router ospf 1
 router-id 10.255.255.1
 passive-interface default
 no passive-interface g1/0/1
 no passive-interface g1/0/2
 no passive-interface vlan 10
 network 10.10.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.255 area 0
 network 10.255.255.1 0.0.0.0 area 0
 default-information originate metric 10 metric-type 1
end
write memory
```

### 7.6 CORE-HQ-02

Giống CORE-HQ-01, chỉ khác các điểm sau (dán toàn bộ khối):

```
enable
configure terminal
hostname CORE-HQ-02
! + Khoi cau hinh chung 7.0
ip routing
spanning-tree mode rapid-pvst
vlan 10
 name MGMT-NET
vlan 11
 name AP-MGMT-A
vlan 20
 name STAFF-A
vlan 50
 name WIFI-STAFF
vlan 60
 name WIFI-STUDENT
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree vlan 11,60 root primary
spanning-tree vlan 10,20,50 root secondary
!
interface range g1/0/21-22
 description Po1 toi CORE-HQ-01
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20,50,60
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20,50,60
!
interface g1/0/1
 description L3 toi DIST-B-02 G1/0/1
 no switchport
 ip address 10.255.0.13 255.255.255.252
 no shutdown
interface g1/0/2
 description L3 toi DIST-B-01 G1/0/2
 no switchport
 ip address 10.255.0.9 255.255.255.252
 no shutdown
interface g1/0/3
 description Trunk toi ASW-A2 G0/2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20
 no shutdown
interface g1/0/24
 description L3 toi ASA-HQ G1/3 inside2
 no switchport
 ip address 10.255.0.22 255.255.255.252
 no shutdown
interface range g1/0/4-20, g1/0/23
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface loopback 0
 ip address 10.255.255.2 255.255.255.255
track 1 interface g1/0/24 line-protocol
!
interface vlan 10
 ip address 10.10.10.3 255.255.255.0
 standby version 2
 standby 10 ip 10.10.10.1
 standby 10 priority 100
 standby 10 preempt
 no shutdown
interface vlan 11
 ip address 10.10.11.3 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 11 ip 10.10.11.1
 standby 11 priority 110
 standby 11 preempt
 standby 11 track 1 decrement 20
 no shutdown
interface vlan 20
 ip address 10.10.20.3 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 20 ip 10.10.20.1
 standby 20 priority 100
 standby 20 preempt
 no shutdown
interface vlan 50
 ip address 10.10.56.3 255.255.252.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 50 ip 10.10.56.1
 standby 50 priority 100
 standby 50 preempt
 no shutdown
interface vlan 60
 ip address 10.10.64.3 255.255.240.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 60 ip 10.10.64.1
 standby 60 priority 110
 standby 60 preempt
 standby 60 track 1 decrement 20
 no shutdown
!
! Default route du phong (AD 250): chi dung khi mat default OSPF tu CORE-HQ-01
ip route 0.0.0.0 0.0.0.0 10.255.0.21 250
router ospf 1
 router-id 10.255.255.2
 passive-interface default
 no passive-interface g1/0/1
 no passive-interface g1/0/2
 no passive-interface vlan 10
 network 10.10.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.255 area 0
 network 10.255.255.2 0.0.0.0 area 0
 default-information originate metric 50 metric-type 1
end
write memory
```

> **Vì sao dùng AD 250 và metric khác nhau?** ASA là tường lửa có trạng thái (stateful): nếu gói đi vào qua inside2 mà gói trả về đi ra inside1 thì ASA sẽ chặn. Vì vậy chỉ CORE-HQ-01 là đường chính ra ASA; CORE-HQ-02 chỉ quảng bá default route khi CORE-HQ-01 hoặc liên kết inside1 bị lỗi (lúc đó route OSPF từ CORE-01 biến mất, static AD 250 được dùng và được quảng bá).

### 7.7 DIST-B-01

```
enable
configure terminal
hostname DIST-B-01
! + Khoi cau hinh chung 7.0
ip routing
spanning-tree mode rapid-pvst
vlan 12
 name AP-MGMT-B
vlan 13
 name MGMT-B
vlan 21
 name STAFF-B
vlan 31
 name LAB-F7
vlan 40
 name LIBRARY
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree vlan 13,21,31 root primary
spanning-tree vlan 12,40 root secondary
!
interface range g1/0/21-22
 description Po1 toi DIST-B-02
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21,31,40
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21,31,40
!
interface g1/0/1
 description L3 toi CORE-HQ-01 G1/0/1
 no switchport
 ip address 10.255.0.2 255.255.255.252
 no shutdown
interface g1/0/2
 description L3 toi CORE-HQ-02 G1/0/2
 no switchport
 ip address 10.255.0.10 255.255.255.252
 no shutdown
!
interface g1/0/3
 description Trunk toi ASW-B1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21
 no shutdown
interface g1/0/4
 description Trunk toi ASW-B7
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 13,31
 no shutdown
interface g1/0/5
 description Trunk toi ASW-B10
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 13,40
 no shutdown
interface range g1/0/6-20, g1/0/23-24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface loopback 0
 ip address 10.255.255.3 255.255.255.255
track 1 interface g1/0/1 line-protocol
!
interface vlan 12
 ip address 10.10.12.2 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 12 ip 10.10.12.1
 standby 12 priority 100
 standby 12 preempt
 no shutdown
interface vlan 13
 ip address 10.10.13.2 255.255.255.0
 standby version 2
 standby 13 ip 10.10.13.1
 standby 13 priority 110
 standby 13 preempt
 standby 13 track 1 decrement 20
 no shutdown
interface vlan 21
 ip address 10.10.21.2 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 21 ip 10.10.21.1
 standby 21 priority 110
 standby 21 preempt
 standby 21 track 1 decrement 20
 no shutdown
interface vlan 31
 ip address 10.10.32.2 255.255.254.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 31 ip 10.10.32.1
 standby 31 priority 110
 standby 31 preempt
 standby 31 track 1 decrement 20
 no shutdown
interface vlan 40
 ip address 10.10.40.2 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 40 ip 10.10.40.1
 standby 40 priority 100
 standby 40 preempt
 no shutdown
!
router ospf 1
 router-id 10.255.255.3
 passive-interface default
 no passive-interface g1/0/1
 no passive-interface g1/0/2
 no passive-interface vlan 13
 network 10.10.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.255 area 0
 network 10.255.255.3 0.0.0.0 area 0
end
write memory
```

### 7.8 DIST-B-02

```
enable
configure terminal
hostname DIST-B-02
! + Khoi cau hinh chung 7.0
ip routing
spanning-tree mode rapid-pvst
vlan 12
 name AP-MGMT-B
vlan 13
 name MGMT-B
vlan 21
 name STAFF-B
vlan 31
 name LAB-F7
vlan 40
 name LIBRARY
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree vlan 12,40 root primary
spanning-tree vlan 13,21,31 root secondary
!
interface range g1/0/21-22
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21,31,40
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21,31,40
!
interface g1/0/1
 description L3 toi CORE-HQ-02 G1/0/1
 no switchport
 ip address 10.255.0.14 255.255.255.252
 no shutdown
interface g1/0/2
 description L3 toi CORE-HQ-01 G1/0/2
 no switchport
 ip address 10.255.0.6 255.255.255.252
 no shutdown
interface g1/0/3
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21
 no shutdown
interface g1/0/4
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 13,31
 no shutdown
interface g1/0/5
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 13,40
 no shutdown
interface range g1/0/6-20, g1/0/23-24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface loopback 0
 ip address 10.255.255.4 255.255.255.255
track 1 interface g1/0/1 line-protocol
!
interface vlan 12
 ip address 10.10.12.3 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 12 ip 10.10.12.1
 standby 12 priority 110
 standby 12 preempt
 standby 12 track 1 decrement 20
 no shutdown
interface vlan 13
 ip address 10.10.13.3 255.255.255.0
 standby version 2
 standby 13 ip 10.10.13.1
 standby 13 preempt
 no shutdown
interface vlan 21
 ip address 10.10.21.3 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 21 ip 10.10.21.1
 standby 21 preempt
 no shutdown
interface vlan 31
 ip address 10.10.32.3 255.255.254.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 31 ip 10.10.32.1
 standby 31 preempt
 no shutdown
interface vlan 40
 ip address 10.10.40.3 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 40 ip 10.10.40.1
 standby 40 priority 110
 standby 40 preempt
 standby 40 track 1 decrement 20
 no shutdown
!
router ospf 1
 router-id 10.255.255.4
 passive-interface default
 no passive-interface g1/0/1
 no passive-interface g1/0/2
 no passive-interface vlan 13
 network 10.10.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.255 area 0
 network 10.255.255.4 0.0.0.0 area 0
end
write memory
```

### 7.9 ASA-HQ (ASA 5506-X)

**Bước 1 – Xóa cấu hình mặc định của PT.** ASA trong PT có sẵn DHCP và địa chỉ 192.168.1.1 trên G1/2. Xem bằng `show running-config`, rồi gỡ:

```
enable
! (Password: Enter de trong)
configure terminal
no dhcpd enable inside
no dhcpd address 192.168.1.5-192.168.1.36 inside
! Neu show run co "object network ..." va "nat (inside,outside) ..." mac dinh thi go them:
! no object network <ten-object>
```

**Bước 2 – Cấu hình chính:**

```
hostname ASA-HQ
enable password Yd@2026
!
interface GigabitEthernet1/1
 nameif outside
 security-level 0
 ip address 10.255.0.26 255.255.255.252
 no shutdown
interface GigabitEthernet1/2
 nameif inside1
 security-level 100
 ip address 10.255.0.17 255.255.255.252
 no shutdown
interface GigabitEthernet1/3
 nameif inside2
 security-level 100
 ip address 10.255.0.21 255.255.255.252
 no shutdown
interface GigabitEthernet1/4
 nameif srv-core
 security-level 90
 ip address 10.10.100.1 255.255.255.0
 no shutdown
interface GigabitEthernet1/5
 nameif srv-app
 security-level 80
 ip address 10.10.110.1 255.255.255.0
 no shutdown
interface GigabitEthernet1/6
 nameif dmz
 security-level 50
 ip address 10.10.200.1 255.255.255.0
 no shutdown
interface GigabitEthernet1/7
 nameif research
 security-level 70
 ip address 10.10.120.1 255.255.254.0
 no shutdown
!
same-security-traffic permit inter-interface
!
! ---- Dinh tuyen ----
route outside 0.0.0.0 0.0.0.0 10.255.0.25 1
route inside1 10.10.0.0 255.255.0.0 10.255.0.18 1
route inside2 10.10.0.0 255.255.0.0 10.255.0.22 2
!
! ---- Kiem tra trang thai ICMP (cho phep ping tra ve) ----
class-map inspection_default
 match default-inspection-traffic
policy-map global_policy
 class inspection_default
  inspect icmp
  inspect http
  inspect dns
service-policy global_policy global
!
! ---- ACL tu Internet / chi nhanh / VPN vao ----
access-list OUTSIDE-IN extended permit tcp any host 10.10.200.11 eq www
access-list OUTSIDE-IN extended permit tcp any host 10.10.200.11 eq 443
access-list OUTSIDE-IN extended permit ip 10.20.0.0 255.255.0.0 10.10.100.0 255.255.255.0
access-list OUTSIDE-IN extended permit ip 10.20.20.0 255.255.255.0 10.10.110.0 255.255.255.0
access-list OUTSIDE-IN extended permit ip 10.30.0.0 255.255.255.0 10.10.100.0 255.255.255.0
access-list OUTSIDE-IN extended permit ip 10.30.0.0 255.255.255.0 10.10.110.0 255.255.255.0
access-list OUTSIDE-IN extended deny ip any any
access-group OUTSIDE-IN in interface outside
!
! ---- ACL nguoi dung noi bo: sinh vien KHONG vao he thong quan ly ----
access-list INSIDE-IN extended deny ip 10.10.32.0 255.255.254.0 host 10.10.110.31
access-list INSIDE-IN extended deny ip 10.10.40.0 255.255.255.0 host 10.10.110.31
access-list INSIDE-IN extended deny ip 10.10.64.0 255.255.240.0 host 10.10.110.31
access-list INSIDE-IN extended permit ip any any
access-group INSIDE-IN in interface inside1
access-group INSIDE-IN in interface inside2
!
! ---- Vung research: duoc dung DNS/AD, khong vao he thong ung dung, duoc ra Internet ----
access-list RESEARCH-IN extended permit ip 10.10.120.0 255.255.254.0 10.10.100.0 255.255.255.0
access-list RESEARCH-IN extended deny ip 10.10.120.0 255.255.254.0 10.10.0.0 255.255.0.0
access-list RESEARCH-IN extended permit ip 10.10.120.0 255.255.254.0 any
access-group RESEARCH-IN in interface research
!
! ---- Vung srv-app: duoc dung DNS/AD, khong khoi tao vao vung nguoi dung ----
access-list APP-IN extended permit ip 10.10.110.0 255.255.255.0 10.10.100.0 255.255.255.0
access-list APP-IN extended deny ip 10.10.110.0 255.255.255.0 10.0.0.0 255.0.0.0
access-list APP-IN extended permit ip 10.10.110.0 255.255.255.0 any
access-group APP-IN in interface srv-app
!
! DMZ khong can ACL: security 50 mac dinh duoc ra outside (0),
! bi chan vao moi vung co security cao hon (inside, srv-*, research).
end
write memory
```

**Tóm tắt luồng ASA:**

| Từ \ Tới | outside | dmz (50) | research (70) | srv-app (80) | srv-core (90) | inside (100) |
|---|---|---|---|---|---|---|
| inside (100) | ✔ | ✔ | ✔ | ✔ (sinh viên ✖ SRV-QL) | ✔ | ✔ |
| srv-core (90) | ✔ | ✔ | ✔ | ✔ | — | Chỉ trả lời |
| srv-app (80) | ✔ | ✔ | ✖ | — | ✔ | Chỉ trả lời |
| research (70) | ✔ | ✔ | — | ✖ | ✔ | Chỉ trả lời |
| dmz (50) | ✔ | — | ✖ | ✖ | ✖ | ✖ |
| outside (0) | — | Chỉ HTTP/HTTPS tới WEB | ✖ | Chỉ HN-Staff, VPN | Chỉ HN, VPN | ✖ |

### 7.10 EDGE-HQ (ISR 2911)

```
enable
configure terminal
hostname EDGE-HQ
! + Khoi cau hinh chung 7.0
!
interface g0/0
 description ISP1 - Leased line 2 Gbps
 ip address 203.0.113.2 255.255.255.248
 ip nat outside
 no shutdown
interface g0/1
 description ISP2 - Leased line 2 Gbps
 ip address 198.51.100.2 255.255.255.248
 ip nat outside
 no shutdown
interface g0/2
 description Toi ASA-HQ outside
 ip address 10.255.0.25 255.255.255.252
 ip nat inside
 no shutdown
!
! ---- Dinh tuyen: ISP1 chinh, ISP2 du phong bang IP SLA ----
ip sla 1
 icmp-echo 203.0.113.1 source-interface g0/0
 frequency 5
ip sla schedule 1 life forever start-time now
track 1 ip sla 1 reachability
ip route 0.0.0.0 0.0.0.0 203.0.113.1 track 1
ip route 0.0.0.0 0.0.0.0 198.51.100.1 10
ip route 10.10.0.0 255.255.0.0 10.255.0.26
!
! ---- NAT: khong NAT luu luong VPN; PAT theo ISP dang dung ----
ip access-list extended NAT-HQ
 deny ip 10.10.0.0 0.0.255.255 10.20.0.0 0.0.255.255
 deny ip 10.10.0.0 0.0.255.255 10.30.0.0 0.0.0.255
 permit ip 10.10.0.0 0.0.255.255 any
route-map RM-NAT-ISP1 permit 10
 match ip address NAT-HQ
 match interface GigabitEthernet0/0
route-map RM-NAT-ISP2 permit 10
 match ip address NAT-HQ
 match interface GigabitEthernet0/1
ip nat inside source route-map RM-NAT-ISP1 interface g0/0 overload
ip nat inside source route-map RM-NAT-ISP2 interface g0/1 overload
! Static NAT cho web DMZ
ip nat inside source static tcp 10.10.200.11 80 203.0.113.3 80
ip nat inside source static tcp 10.10.200.11 443 203.0.113.3 443
!
! ---- IPsec site-to-site toi chi nhanh Ha Noi ----
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400
crypto isakmp key YdS2S@2026 address 192.0.2.2
crypto ipsec transform-set TS-AES256 esp-aes 256 esp-sha-hmac
ip access-list extended VPN-HQ-HN
 permit ip 10.10.0.0 0.0.255.255 10.20.0.0 0.0.255.255
crypto map CMAP 10 ipsec-isakmp
 description Site-to-site toi EDGE-HN
 set peer 192.0.2.2
 set transform-set TS-AES256
 match address VPN-HQ-HN
interface g0/0
 crypto map CMAP
end
write memory
```

> Nếu PT báo lỗi `match interface` trong route-map, thay 2 dòng `ip nat inside source route-map ...` bằng `ip nat inside source list NAT-HQ interface g0/0 overload`. Khi đó failover ISP vẫn hoạt động ở mức định tuyến; NAT qua ISP2 chỉ minh họa bằng lý thuyết.
>
> Static NAT dùng dạng port (`static tcp ... 80`) để địa chỉ 203.0.113.3 chỉ mở HTTP/HTTPS của web DMZ. Nếu PT không nhận dạng có port, dùng `ip nat inside source static 10.10.200.11 203.0.113.3`; ASA vẫn chỉ cho phép port 80/443.

**(Nâng cao, tùy chọn) Easy VPN cho người dùng từ xa – thêm vào EDGE-HQ:**

```
configure terminal
aaa new-model
aaa authentication login default local
aaa authentication login VPN-AUTH local
aaa authorization network VPN-GROUP local
username vpnuser01 secret Vpn@2026
ip local pool VPN-POOL 10.30.0.10 10.30.0.200
crypto isakmp policy 20
 encryption aes 256
 hash sha
 authentication pre-share
 group 2
crypto isakmp client configuration group YD-VPN
 key YdVpn@2026
 pool VPN-POOL
crypto dynamic-map DMAP 10
 set transform-set TS-AES256
 reverse-route
crypto map CMAP client authentication list VPN-AUTH
crypto map CMAP isakmp authorization list VPN-GROUP
crypto map CMAP client configuration address respond
crypto map CMAP 65535 ipsec-isakmp dynamic DMAP
end
write memory
```

> `aaa new-model` khiến console và VTY dùng `aaa authentication login default local`, nên tài khoản `admin` vẫn đăng nhập được.

### 7.11 GW-GUEST-HQ (ISR 1941)

```
enable
configure terminal
hostname GW-GUEST-HQ
! + Khoi cau hinh chung 7.0
interface g0/0
 description VLAN 90 Wi-Fi khach (tu CORE-HQ-01)
 ip address 172.16.0.1 255.255.252.0
 ip nat inside
 ip access-group GUEST-IN in
 no shutdown
interface g0/1
 description Duong FTTH rieng cho khach
 ip address 100.64.0.3 255.255.255.0
 ip nat outside
 no shutdown
ip route 0.0.0.0 0.0.0.0 100.64.0.1
!
ip dhcp excluded-address 172.16.0.1 172.16.0.20
ip dhcp pool GUEST
 network 172.16.0.0 255.255.252.0
 default-router 172.16.0.1
 dns-server 100.64.0.100
!
! Chan khach truy cap moi dai noi bo (phong thu, du khong co route)
ip access-list extended GUEST-IN
 permit udp any any eq bootps
 deny ip 172.16.0.0 0.0.3.255 10.0.0.0 0.255.255.255
 deny ip 172.16.0.0 0.0.3.255 192.168.0.0 0.0.255.255
 permit ip 172.16.0.0 0.0.3.255 any
!
ip access-list standard NAT-GUEST
 permit 172.16.0.0 0.0.3.255
ip nat inside source list NAT-GUEST interface g0/1 overload
end
write memory
```

> Trong khối chung 7.0, MGMT-ONLY giới hạn SSH; GW-GUEST không có đường về VLAN 10, nên chỉ quản trị bằng console. Đây là chủ ý.

### 7.12 EDGE-HN (ISR 2911)

```
enable
configure terminal
hostname EDGE-HN
! + Khoi cau hinh chung 7.0 (logging/ntp tro 10.20.100.11)
interface g0/0
 description ISP1 - 500 Mbps
 ip address 192.0.2.2 255.255.255.252
 ip nat outside
 no shutdown
interface g0/1
 description ISP2 - 500 Mbps
 ip address 192.0.2.6 255.255.255.252
 ip nat outside
 no shutdown
interface g0/2
 description Toi CORE-HN-01
 ip address 10.255.2.1 255.255.255.252
 ip nat inside
 no shutdown
interface loopback 0
 ip address 10.255.255.13 255.255.255.255
!
ip sla 1
 icmp-echo 192.0.2.1 source-interface g0/0
 frequency 5
ip sla schedule 1 life forever start-time now
track 1 ip sla 1 reachability
ip route 0.0.0.0 0.0.0.0 192.0.2.1 track 1
ip route 0.0.0.0 0.0.0.0 192.0.2.5 10
!
router ospf 1
 router-id 10.255.255.13
 passive-interface default
 no passive-interface g0/2
 network 10.255.2.0 0.0.0.3 area 0
 network 10.255.255.13 0.0.0.0 area 0
 default-information originate
!
ip access-list extended NAT-HN
 deny ip 10.20.0.0 0.0.255.255 10.10.0.0 0.0.255.255
 permit ip 10.20.0.0 0.0.255.255 any
route-map RM-NAT-ISP1 permit 10
 match ip address NAT-HN
 match interface GigabitEthernet0/0
route-map RM-NAT-ISP2 permit 10
 match ip address NAT-HN
 match interface GigabitEthernet0/1
ip nat inside source route-map RM-NAT-ISP1 interface g0/0 overload
ip nat inside source route-map RM-NAT-ISP2 interface g0/1 overload
!
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400
crypto isakmp key YdS2S@2026 address 203.0.113.2
crypto ipsec transform-set TS-AES256 esp-aes 256 esp-sha-hmac
ip access-list extended VPN-HN-HQ
 permit ip 10.20.0.0 0.0.255.255 10.10.0.0 0.0.255.255
crypto map CMAP 10 ipsec-isakmp
 description Site-to-site toi EDGE-HQ
 set peer 203.0.113.2
 set transform-set TS-AES256
 match address VPN-HN-HQ
interface g0/0
 crypto map CMAP
end
write memory
```

### 7.13 CORE-HN-01

```
enable
configure terminal
hostname CORE-HN-01
! + Khoi cau hinh chung 7.0 (logging/ntp tro 10.20.100.11)
ip routing
spanning-tree mode rapid-pvst
vlan 10
 name MGMT-NET
vlan 20
 name STAFF
vlan 30
 name EXAM-F2
vlan 60
 name WIFI-STUDENT
vlan 100
 name SRV-LOCAL
vlan 110
 name EXAM-SRV
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree vlan 10,20,30,60,100,110 root primary
!
interface range g1/0/21-22
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20,30,60,100,110
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20,30,60,100,110
interface g1/0/1
 description Trunk toi ASW-HN1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20
 no shutdown
interface g1/0/2
 description Trunk toi ASW-HN2 (phong thi)
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,30
 no shutdown
interface g1/0/3
 description Trunk toi ASW-HN4
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,60
 no shutdown
interface g1/0/4
 description Trunk toi SRV-SW-HN
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,100,110
 no shutdown
interface g1/0/24
 description L3 toi EDGE-HN
 no switchport
 ip address 10.255.2.2 255.255.255.252
 no shutdown
interface range g1/0/5-20, g1/0/23
 switchport mode access
 switchport access vlan 999
 shutdown
interface loopback 0
 ip address 10.255.255.11 255.255.255.255
track 1 interface g1/0/24 line-protocol
!
! ---- ACL phong thi: CHI duoc toi may chu thi + DHCP/DNS cuc bo ----
ip access-list extended EXAM-IN
 remark Cho phep DHCP
 permit udp any any eq bootps
 remark Cho phep DNS toi SRV-HN
 permit udp 10.20.30.0 0.0.0.255 host 10.20.100.11 eq domain
 remark Cho phep web thi
 permit tcp 10.20.30.0 0.0.0.255 host 10.20.110.11 eq www
 permit tcp 10.20.30.0 0.0.0.255 host 10.20.110.11 eq 443
 remark Cho phep ping may chu thi de kiem tra
 permit icmp 10.20.30.0 0.0.0.255 host 10.20.110.11
 deny ip any any
!
interface vlan 10
 ip address 10.20.10.2 255.255.255.0
 standby version 2
 standby 10 ip 10.20.10.1
 standby 10 priority 110
 standby 10 preempt
 standby 10 track 1 decrement 20
 no shutdown
interface vlan 20
 ip address 10.20.20.2 255.255.255.0
 ip helper-address 10.20.100.11
 standby version 2
 standby 20 ip 10.20.20.1
 standby 20 priority 110
 standby 20 preempt
 standby 20 track 1 decrement 20
 no shutdown
interface vlan 30
 ip address 10.20.30.2 255.255.255.0
 ip helper-address 10.20.100.11
 ip access-group EXAM-IN in
 standby version 2
 standby 30 ip 10.20.30.1
 standby 30 priority 110
 standby 30 preempt
 standby 30 track 1 decrement 20
 no shutdown
interface vlan 60
 ip address 10.20.52.2 255.255.252.0
 ip helper-address 10.20.100.11
 standby version 2
 standby 60 ip 10.20.52.1
 standby 60 priority 110
 standby 60 preempt
 standby 60 track 1 decrement 20
 no shutdown
interface vlan 100
 ip address 10.20.100.2 255.255.255.0
 standby version 2
 standby 100 ip 10.20.100.1
 standby 100 priority 110
 standby 100 preempt
 standby 100 track 1 decrement 20
 no shutdown
interface vlan 110
 ip address 10.20.110.2 255.255.255.0
 standby version 2
 standby 110 ip 10.20.110.1
 standby 110 priority 110
 standby 110 preempt
 standby 110 track 1 decrement 20
 no shutdown
!
router ospf 1
 router-id 10.255.255.11
 passive-interface default
 no passive-interface g1/0/24
 no passive-interface vlan 10
 network 10.20.0.0 0.0.255.255 area 0
 network 10.255.2.0 0.0.0.3 area 0
 network 10.255.255.11 0.0.0.0 area 0
end
write memory
```

### 7.14 CORE-HN-02

```
enable
configure terminal
hostname CORE-HN-02
! + Khoi cau hinh chung 7.0 (logging/ntp tro 10.20.100.11)
ip routing
spanning-tree mode rapid-pvst
vlan 10
 name MGMT-NET
vlan 20
 name STAFF
vlan 30
 name EXAM-F2
vlan 60
 name WIFI-STUDENT
vlan 100
 name SRV-LOCAL
vlan 110
 name EXAM-SRV
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree vlan 10,20,30,60,100,110 root secondary
!
interface range g1/0/21-22
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20,30,60,100,110
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20,30,60,100,110
interface g1/0/1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20
 no shutdown
interface g1/0/2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,30
 no shutdown
interface g1/0/3
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,60
 no shutdown
interface g1/0/4
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,100,110
 no shutdown
interface range g1/0/5-20, g1/0/23-24
 switchport mode access
 switchport access vlan 999
 shutdown
interface loopback 0
 ip address 10.255.255.12 255.255.255.255
!
ip access-list extended EXAM-IN
 permit udp any any eq bootps
 permit udp 10.20.30.0 0.0.0.255 host 10.20.100.11 eq domain
 permit tcp 10.20.30.0 0.0.0.255 host 10.20.110.11 eq www
 permit tcp 10.20.30.0 0.0.0.255 host 10.20.110.11 eq 443
 permit icmp 10.20.30.0 0.0.0.255 host 10.20.110.11
 deny ip any any
!
interface vlan 10
 ip address 10.20.10.3 255.255.255.0
 standby version 2
 standby 10 ip 10.20.10.1
 standby 10 preempt
 no shutdown
interface vlan 20
 ip address 10.20.20.3 255.255.255.0
 ip helper-address 10.20.100.11
 standby version 2
 standby 20 ip 10.20.20.1
 standby 20 preempt
 no shutdown
interface vlan 30
 ip address 10.20.30.3 255.255.255.0
 ip helper-address 10.20.100.11
 ip access-group EXAM-IN in
 standby version 2
 standby 30 ip 10.20.30.1
 standby 30 preempt
 no shutdown
interface vlan 60
 ip address 10.20.52.3 255.255.252.0
 ip helper-address 10.20.100.11
 standby version 2
 standby 60 ip 10.20.52.1
 standby 60 preempt
 no shutdown
interface vlan 100
 ip address 10.20.100.3 255.255.255.0
 standby version 2
 standby 100 ip 10.20.100.1
 standby 100 preempt
 no shutdown
interface vlan 110
 ip address 10.20.110.3 255.255.255.0
 standby version 2
 standby 110 ip 10.20.110.1
 standby 110 preempt
 no shutdown
!
router ospf 1
 router-id 10.255.255.12
 passive-interface default
 no passive-interface vlan 10
 network 10.20.0.0 0.0.255.255 area 0
 network 10.255.255.12 0.0.0.0 area 0
end
write memory
```

### 7.15 Switch truy cập chi nhánh

Mẫu chung (thay các giá trị theo bảng bên dưới):

```
enable
configure terminal
hostname <TEN>
! + Khoi cau hinh chung 7.0 (logging/ntp tro 10.20.100.11)
vlan 10
 name MGMT-NET
vlan <VLAN-DATA>
 name <TEN-VLAN>
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,<VLAN-DATA>
 no shutdown
interface range <CONG-NGUOI-DUNG>
 switchport mode access
 switchport access vlan <VLAN-DATA>
 switchport port-security
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range <CONG-CON-LAI>
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 10
 ip address <IP-SVI> 255.255.255.0
 no shutdown
ip default-gateway 10.20.10.1
end
write memory
```

| Switch | VLAN data | Cổng người dùng | Cổng còn lại | IP SVI |
|---|---|---|---|---|
| ASW-HN1 | 20 STAFF | fa0/1 | fa0/2-24 | 10.20.10.21 |
| ASW-HN2 | 30 EXAM-F2 | fa0/1-2 | fa0/3-24 | 10.20.10.22 |
| ASW-HN4 | 60 WIFI-STUDENT | fa0/1 (AP-HN: **bỏ** port-security, bpduguard) | fa0/2-24 | 10.20.10.23 |

**SRV-SW-HN:**

```
enable
configure terminal
hostname SRV-SW-HN
! + Khoi cau hinh chung 7.0
vlan 10
vlan 100
 name SRV-LOCAL
vlan 110
 name EXAM-SRV
vlan 998
vlan 999
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,100,110
interface fa0/1
 switchport mode access
 switchport access vlan 100
 spanning-tree portfast
interface fa0/2
 switchport mode access
 switchport access vlan 110
 spanning-tree portfast
interface range fa0/3-24
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 10
 ip address 10.20.10.24 255.255.255.0
 no shutdown
ip default-gateway 10.20.10.1
end
write memory
```

---

## 8. Cấu hình máy chủ, PC và Wi-Fi (giao diện đồ họa)

### 8.1 Máy chủ trụ sở

#### SRV-CORE (10.10.100.11)

**Desktop → IP Configuration:** IP 10.10.100.11, Mask 255.255.255.0, Gateway 10.10.100.1, DNS 10.10.100.11.

**Services → DHCP:** bật On. Sửa `serverPool` thành pool của VLAN 100 (gateway 10.10.100.1, start 10.10.100.100, 50 users), rồi tạo các pool sau (*Add*):

| Pool Name | Default Gateway | DNS Server | Start IP | Subnet Mask | Max Users | WLC Address |
|---|---|---|---|---|---|---|
| VLAN11-AP-A | 10.10.11.1 | 10.10.100.11 | 10.10.11.100 | 255.255.255.0 | 100 | 10.10.11.10 |
| VLAN12-AP-B | 10.10.12.1 | 10.10.100.11 | 10.10.12.100 | 255.255.255.0 | 100 | 10.10.11.10 |
| VLAN20-STAFF-A | 10.10.20.1 | 10.10.100.11 | 10.10.20.21 | 255.255.255.0 | 200 | — |
| VLAN21-STAFF-B | 10.10.21.1 | 10.10.100.11 | 10.10.21.21 | 255.255.255.0 | 200 | — |
| VLAN31-LAB-F7 | 10.10.32.1 | 10.10.100.11 | 10.10.32.21 | 255.255.254.0 | 450 | — |
| VLAN40-LIB | 10.10.40.1 | 10.10.100.11 | 10.10.40.21 | 255.255.255.0 | 200 | — |
| VLAN50-WIFI-STAFF | 10.10.56.1 | 10.10.100.11 | 10.10.56.21 | 255.255.252.0 | 1000 | — |
| VLAN60-WIFI-STU | 10.10.64.1 | 10.10.100.11 | 10.10.64.21 | 255.255.240.0 | 4000 | — |

**Services → DNS:** bật On, thêm bản ghi A:

| Name | Address |
|---|---|
| lms.yd.edu.vn | 10.10.110.11 |
| ql.yd.edu.vn | 10.10.110.31 |
| www.yd.edu.vn | 10.10.200.11 |
| internet.test | 100.64.0.100 |

**Services → AAA:** bật On.
- Network Configuration: Client Name `WLC-HQ`, Client IP `10.10.11.10`, Secret `Radius@2026`, Server Type `Radius Port` → *Add*.
- User Setup: `staff01` / `Staff@2026`, `sv01` / `Sv@2026` → *Add*.

**Services → SYSLOG:** On. **Services → NTP:** On.

#### SRV-LMS, SRV-QL, WEB-DMZ

| Máy | IP / Mask | Gateway | DNS | HTTP (Services → HTTP → sửa index.html) |
|---|---|---|---|---|
| SRV-LMS | 10.10.110.11 /24 | 10.10.110.1 | 10.10.100.11 | `<h1>LMS - He thong hoc tap</h1>` |
| SRV-QL | 10.10.110.31 /24 | 10.10.110.1 | 10.10.100.11 | `<h1>HE THONG QUAN LY - Noi bo</h1>` |
| WEB-DMZ | 10.10.200.11 /24 | 10.10.200.1 | 10.10.100.11 | `<h1>Website Truong Dai hoc Y</h1>` |
| PC-RESEARCH | 10.10.120.10 /23 | 10.10.120.1 | 10.10.100.11 | — |

Trên SRV-LMS, SRV-QL, WEB-DMZ: tắt DHCP, DNS và các dịch vụ không dùng; chỉ để HTTP/HTTPS.

### 8.2 Internet giả lập

| Máy | IP / Mask | Gateway | DNS | Ghi chú |
|---|---|---|---|---|
| WEB-PUBLIC | 100.64.0.100 /24 | 100.64.0.1 | 100.64.0.100 | HTTP: `<h1>Internet</h1>`; DNS: `internet.test` → 100.64.0.100, `www.yd.edu.vn` → 203.0.113.3 |
| PC-REMOTE | 100.64.0.50 /24 | 100.64.0.2 | 100.64.0.100 | Người dùng VPN |

### 8.3 Máy người dùng trụ sở

- PC-STAFF-A1, PC-GV-B1, PC-LAB-1/2, PC-LIB: **IP Configuration → DHCP**.
- PC-ADMIN: tĩnh 10.10.10.50/24, GW 10.10.10.1, DNS 10.10.100.11.
- PRINTER-A2: tĩnh 10.10.20.5/24, GW 10.10.20.1.

### 8.4 WLC-HQ (WLC-3504)

**Tab Config (trên thiết bị WLC):**
1. *Management*: IP 10.10.11.10, Mask 255.255.255.0, Gateway 10.10.11.1. VLAN để **0** (untagged, khớp native VLAN 11 trên trunk).
2. Mở trình duyệt trên **PC-ADMIN** → `http://10.10.11.10` (hoặc https). Lần đầu tạo tài khoản admin (`admin` / `Admin@2026`).

**Controller → Interfaces → New** (tạo 3 dynamic interface):

| Interface Name | VLAN ID | IP Address | Netmask | Gateway | Primary DHCP Server | Physical port |
|---|---|---|---|---|---|---|
| staff | 50 | 10.10.56.10 | 255.255.252.0 | 10.10.56.1 | 10.10.100.11 | 1 |
| student | 60 | 10.10.64.10 | 255.255.240.0 | 10.10.64.1 | 10.10.100.11 | 1 |
| guest | 90 | 172.16.0.10 | 255.255.252.0 | 172.16.0.1 | 172.16.0.1 | 1 |

**Security → AAA → RADIUS → Authentication → New:** Server IP 10.10.100.11, Shared Secret `Radius@2026`, Port 1812, Status Enabled.

**WLANs → Create New:**

| WLAN (Profile / SSID) | ID | Interface | Layer 2 Security | AAA Server |
|---|---|---|---|---|
| YD-Staff | 1 | staff | WPA2 + 802.1X | 10.10.100.11 |
| YD-Student | 2 | student | WPA2 + 802.1X | 10.10.100.11 |
| YD-Guest | 3 | guest | WPA2 + PSK `Guest@2026` | — |

Ở từng WLAN, chọn *Enabled*, tab *Security → AAA Servers* chọn RADIUS server, rồi *Apply*.

**AP:** LAP-A2 (VLAN 11) tìm WLC bằng broadcast cùng subnet; LAP-B1 (VLAN 12) tìm WLC qua option 43 trong pool `VLAN12-AP-B`. Chờ khoảng 1–2 phút (bấm Fast Forward), kiểm tra **Wireless → All APs** thấy 2 AP.

### 8.5 Client Wi-Fi

| Client | SSID | Cách cấu hình (Desktop → PC Wireless → Connect / Profiles) |
|---|---|---|
| LAPTOP-STAFF | YD-Staff | WPA2-Enterprise, user `staff01`, pass `Staff@2026` → nhận IP 10.10.56.x |
| LAPTOP-STU | YD-Student | WPA2-Enterprise, user `sv01`, pass `Sv@2026` → nhận IP 10.10.64.x |
| PHONE-GUEST | YD-Guest | Config → Wireless0: SSID `YD-Guest`, WPA2-PSK `Guest@2026`, DHCP → nhận IP 172.16.0.x |

### 8.6 Chi nhánh

**SRV-HN** (10.20.100.11/24, GW 10.20.100.1, DNS 10.20.100.11):
- **DHCP pools:**

| Pool | Gateway | DNS | Start | Mask | Max |
|---|---|---|---|---|---|
| serverPool (sửa) | 10.20.100.1 | 10.20.100.11 | 10.20.100.100 | 255.255.255.0 | 50 |
| VLAN20-STAFF | 10.20.20.1 | 10.20.100.11 | 10.20.20.21 | 255.255.255.0 | 200 |
| VLAN30-EXAM | 10.20.30.1 | 10.20.100.11 | 10.20.30.21 | 255.255.255.0 | 200 |
| VLAN60-WIFI | 10.20.52.1 | 10.20.100.11 | 10.20.52.21 | 255.255.252.0 | 1000 |

- **DNS:** `exam.yd.edu.vn` → 10.20.110.11; `ql.yd.edu.vn` → 10.10.110.31; `lms.yd.edu.vn` → 10.10.110.11.
- **AAA:** bật; user `staff01`, `sv01` (đại diện RODC lưu cache tài khoản).
- **SYSLOG, NTP:** On.

**EXAM-SRV** (10.20.110.11/24, GW 10.20.110.1): HTTP `<h1>HE THONG THI - Chi nhanh Ha Noi</h1>`.

**AP-HN** (AccessPoint-PT) → Config → Port 1: SSID `YD-Student-HN`, WPA2-PSK `HnStudent@2026`.

**LAPTOP-HN:** kết nối `YD-Student-HN` → nhận IP 10.20.52.x.

**PC-HN-STAFF, PC-EXAM-1/2:** DHCP.

### 8.7 VPN client trên PC-REMOTE (nếu làm phần 7.10 nâng cao)

Desktop → **VPN**:
- GroupName `YD-VPN`, Group Key `YdVpn@2026`
- Host IP (Server IP) `203.0.113.2`
- Username `vpnuser01`, Password `Vpn@2026`

Bấm Connect; sau khi kết nối, PC nhận IP 10.30.0.x.

---

## 9. Kịch bản kiểm thử và kết quả mong đợi

> Mỗi kịch bản nên chụp màn hình (CLI + Command Prompt/Web Browser) để đưa vào báo cáo và video. Trước khi kiểm thử, bấm **Fast Forward Time** 3–5 lần.

### 9.1 Lớp 2: VLAN, trunk, EtherChannel, STP

| # | Thao tác | Kết quả mong đợi |
|---|---|---|
| T1 | `show vlan brief` trên ASW-A2, ASW-B7 | Cổng đúng VLAN (Fa0/1 → 20, …), cổng thừa ở VLAN 999 |
| T2 | `show interfaces trunk` trên CORE-HQ-01 | Po1, G1/0/3, G1/0/4 trunking; native 998 (WLC: 11); allowed đúng danh sách |
| T3 | `show etherchannel summary` trên CORE-HQ-01, DIST-B-01, CORE-HN-01 | `Po1(SU)`, 2 cổng cờ `(P)` |
| T4 | `show spanning-tree vlan 20` trên CORE-HQ-01; `show spanning-tree vlan 31` trên DIST-B-01 | "This bridge is the root" |
| T5 | Trên ASW-A2: cắm thêm 1 PC lạ vào Fa0/1 thay PC cũ | Port-security ghi nhận vi phạm (`show port-security interface fa0/1`) |

### 9.2 Lớp 3: HSRP, OSPF, DHCP

| # | Thao tác | Kết quả mong đợi |
|---|---|---|
| T6 | `show standby brief` trên CORE-HQ-01/02, DIST-B-01/02 | CORE-01 Active cho VLAN 10, 20, 50; CORE-02 Active cho 11, 60; DIST-01 Active cho 13, 21, 31; DIST-02 Active cho 12, 40 |
| T7 | `show ip ospf neighbor` trên CORE-HQ-01 | 3 neighbor FULL (DIST-B-01, DIST-B-02, CORE-HQ-02) |
| T8 | `show ip route` trên DIST-B-01 | Có `O*E1 0.0.0.0/0` qua CORE-HQ-01 (metric thấp hơn) |
| T9 | PC-LAB-1, PC-STAFF-A1, PC-LIB: `ipconfig` | IP động đúng subnet (10.10.32.x, 10.10.20.x, 10.10.40.x), GW là VIP .1 |
| T10 | PC-LAB-1 `ping 10.10.20.21` (PC-STAFF-A1) | Thành công (định tuyến liên VLAN) |

### 9.3 Dự phòng (chứng minh mục tiêu sẵn sàng cao)

| # | Thao tác | Kết quả mong đợi |
|---|---|---|
| T11 | PC-GV-B1 `ping -t 10.10.100.11`; trên DIST-B-01 `shutdown` interface vlan 21 (hoặc tắt nguồn DIST-B-01) | Mất 1–3 gói, ping tiếp tục; `show standby brief` trên DIST-B-02 → Active VLAN 21 |
| T12 | Bật lại DIST-B-01 | DIST-B-01 giành lại Active (preempt) |
| T13 | PC-STAFF-A1 `ping -t 100.64.0.100`; shutdown CORE-HQ-01 G1/0/24 (link tới ASA) | HSRP track giảm priority → CORE-02 Active; CORE-02 dùng default AD 250 qua inside2; ping tiếp tục sau vài gói |
| T14 | Shutdown 1 cổng trong Po1 (G1/0/21) trên CORE-HQ-01 | Po1 vẫn up, không mất kết nối |
| T15 | PC-STAFF-A1 `ping -t 100.64.0.100`; trên ISP1 shutdown G0/0 | IP SLA trên EDGE-HQ down → default chuyển sang ISP2 (`show ip route static`, `show track`); ping hồi phục; `show ip nat translations` cho thấy địa chỉ 198.51.100.2 |

### 9.4 An ninh và phân vùng (chứng minh mục tiêu tách mạng, DMZ)

| # | Thao tác | Kết quả mong đợi |
|---|---|---|
| T16 | PC-STAFF-A1 → Web Browser `http://ql.yd.edu.vn` | Hiện trang "HE THONG QUAN LY" |
| T17 | PC-LAB-1 (sinh viên) → `http://ql.yd.edu.vn` | **Không truy cập được** (ASA INSIDE-IN chặn) |
| T18 | PC-LAB-1 → `http://lms.yd.edu.vn` | Truy cập được LMS |
| T19 | PC-REMOTE → `http://203.0.113.3` (hoặc `www.yd.edu.vn`) | Hiện "Website Truong Dai hoc Y" (static NAT + ASA cho phép) |
| T20 | PC-REMOTE `ping 203.0.113.3`; `http://10.10.110.31` | Không thành công: dịch vụ quản lý không lộ ra Internet |
| T21 | WEB-DMZ `ping 10.10.100.11` và `ping 10.10.20.21` | Không thành công: DMZ không vào được vùng trong |
| T22 | PC-RESEARCH → `http://10.10.110.31` | Không thành công; `ping 10.10.100.11` thành công |
| T23 | PC-ADMIN → Command Prompt `ssh -l admin 10.10.10.2` | Đăng nhập được CORE-HQ-01 |
| T24 | PC-LAB-1 `ssh -l admin 10.10.32.2` | Bị từ chối (ACL MGMT-ONLY) |
| T25 | `show access-list` trên ASA-HQ | Bộ đếm hit tăng ở dòng deny tương ứng T17, T22 |

### 9.5 Wi-Fi

| # | Thao tác | Kết quả mong đợi |
|---|---|---|
| T26 | WLC GUI → Monitor → Clients | Thấy LAPTOP-STAFF (WLAN YD-Staff), LAPTOP-STU, PHONE-GUEST |
| T27 | LAPTOP-STAFF `ipconfig` → `http://ql.yd.edu.vn` | IP 10.10.56.x, vào được |
| T28 | LAPTOP-STU → `http://ql.yd.edu.vn` | IP 10.10.64.x, **bị chặn** |
| T29 | Nhập sai mật khẩu RADIUS trên LAPTOP-STU | Không kết nối được SSID (802.1X từ chối) |
| T30 | PHONE-GUEST `ping 100.64.0.100`, `http://internet.test` | IP 172.16.0.x; ra Internet được |
| T31 | PHONE-GUEST `ping 10.10.100.11`, `ping 10.10.56.1` | **Không thành công**: mạng khách tách hoàn toàn |
| T32 | `show ip interface brief` trên CORE-HQ-01 | Không có `Vlan90` (không SVI cho mạng khách) |

### 9.6 Chi nhánh và VPN

| # | Thao tác | Kết quả mong đợi |
|---|---|---|
| T33 | PC-HN-STAFF `ping 10.10.110.31` (lần đầu có thể mất 1–2 gói khi IKE thiết lập) | Thành công |
| T34 | `show crypto isakmp sa` và `show crypto ipsec sa` trên EDGE-HQ | ISAKMP `QM_IDLE`; `#pkts encaps/decaps` tăng |
| T35 | PC-HN-STAFF → `http://ql.yd.edu.vn` | Vào được hệ thống quản lý qua VPN site-to-site |
| T36 | PC-EXAM-1 → `http://exam.yd.edu.vn` | Vào được hệ thống thi |
| T37 | PC-EXAM-1 → `http://internet.test`, `ping 10.20.20.21`, `ping 10.10.110.31` | **Tất cả bị chặn** (ACL EXAM-IN) |
| T38 | **Mất WAN:** trên EDGE-HN shutdown G0/0 và G0/1. PC-EXAM-2 `ipconfig /release` → `/renew`, rồi mở `http://exam.yd.edu.vn` | Vẫn nhận DHCP và vẫn thi bình thường (DHCP, DNS, máy chủ thi đều ở chi nhánh) |
| T39 | Trong lúc mất WAN, LAPTOP-HN kết nối Wi-Fi | Vẫn nhận IP 10.20.52.x |
| T40 | (Tùy chọn) PC-REMOTE kết nối VPN → `http://ql.yd.edu.vn` (bằng IP 10.10.110.31) | IP 10.30.0.x; vào được hệ thống quản lý |

### 9.7 Đối chiếu kiểm thử với mục tiêu đề bài

| Mục tiêu đề bài | Kịch bản chứng minh |
|---|---|
| Wi-Fi xác thực, ổn định | T26–T29 |
| Sẵn sàng cao | T11–T15 |
| Mạng khách tách hoàn toàn, Internet riêng | T30–T32 |
| Quản lý không mở ra Internet, dịch vụ công khai qua DMZ | T16–T21, T23–T25 |
| Hạ tầng nghiên cứu tách vùng | T22 |
| VPN site-to-site, VPN từ xa | T33–T35, T40 |
| Phòng thi chỉ truy cập tài nguyên thi, hoạt động khi mất WAN | T36–T39 |
| VLAN, HSRP, phân lớp, dự phòng Internet (yêu cầu của thầy) | T1–T15 |

---

## 10. Lỗi thường gặp và cách xử lý

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|
| 3650 không bật, cổng đỏ | Chưa gắn nguồn | Physical → kéo AC-POWER-SUPPLY vào khe |
| `channel-group` báo lỗi hoặc Po1 `(SD)` | Cấu hình 2 đầu không giống nhau | Kiểm tra allowed VLAN, native VLAN và mode trunk giống hệt 2 đầu; `shutdown`/`no shutdown` Po1 |
| PC nhận IP 169.254.x.x | DHCP relay hoặc pool sai | Kiểm tra `ip helper-address`, pool có Default Gateway trùng VIP HSRP; ASA cho phép inside → srv-core; DHCP snooping đã `trust` uplink và có `no ip dhcp snooping information option` |
| HSRP cả 2 đều Active | Trunk/Po1 giữa 2 switch không mang VLAN đó | Thêm VLAN vào allowed list của Po1 |
| Ping qua ASA không trả lời | Chưa `inspect icmp` hoặc thiếu route trên ASA | Kiểm tra `show run policy-map`, `show route` |
| ASA chặn lưu lượng hợp lệ đi vòng | Định tuyến bất đối xứng (vào inside2, ra inside1) | Đảm bảo CORE-HQ-02 dùng default AD 250 (mục 7.6) |
| IPsec không lên | Chưa có license securityk9; ACL crypto 2 đầu không đối xứng; NAT dịch mất lưu lượng VPN | `show version`; kiểm tra ACL VPN-HQ-HN và VPN-HN-HQ là gương của nhau; dòng `deny` đầu trong ACL NAT |
| Ping VPN lần đầu bị timeout | IKE đang đàm phán | Ping lại lần 2 |
| LAP không join WLC | AP chưa có nguồn, sai VLAN, thiếu option 43 | Gắn Power Adapter; LAP-B1 cần pool có *WLC Address* 10.10.11.10 |
| Laptop không thấy SSID | Card mạng chưa thay WPC300N, AP chưa join | Thay card; kiểm tra WLC → All APs |
| 802.1X thất bại | Sai secret hoặc chưa khai báo client trên AAA | Client IP trên AAA phải là IP management WLC (10.10.11.10) |
| Lệnh `match interface` trong route-map bị từ chối | Hạn chế IOS của PT | Dùng `ip nat inside source list ... interface g0/0 overload` (mục 7.10) |
| SSH bị từ chối | Chưa sinh RSA key, sai ACL MGMT-ONLY | `crypto key generate rsa`; thực hiện từ PC-ADMIN |

---

## Phụ lục – Lệnh kiểm tra nhanh theo thiết bị

| Thiết bị | Lệnh |
|---|---|
| Switch truy cập | `show vlan brief`, `show interfaces trunk`, `show port-security`, `show ip dhcp snooping binding` |
| Core/Dist | `show standby brief`, `show etherchannel summary`, `show ip ospf neighbor`, `show ip route`, `show spanning-tree root` |
| ASA | `show nameif`, `show route`, `show access-list`, `show conn`, `show xlate` |
| EDGE | `show ip nat translations`, `show track`, `show ip sla statistics`, `show crypto isakmp sa`, `show crypto ipsec sa`, `show crypto session` |
| CORE-HN | `show access-lists EXAM-IN`, `show standby brief`, `show ip ospf neighbor` |
| WLC | GUI: Monitor → Summary, Wireless → All APs, Monitor → Clients |
