# 00 – Chuẩn bị, bảng địa chỉ và thứ tự cấu hình
> Bộ hướng dẫn gồm 8 file, làm **đúng thứ tự 00 → 07**. Thông tin chung (IP, VLAN, mật khẩu, khối cấu hình chung) nằm ở file `00`.

> Mô hình: **Cisco Packet Tracer 8.2.x**, file dự án `project.pkt` (50 thiết bị đã đặt, đã đổi tên và nối dây). Quy mô thu gọn nhưng đủ chức năng: VLAN, HSRP, EtherChannel, OSPF, ASA phân vùng, DMZ, NAT, 2 ISP failover, VPN site-to-site, VPN từ xa, Wi-Fi 802.1X qua WLC, Wi-Fi khách tách biệt, phòng thi cô lập, chi nhánh sống khi mất WAN.

## Thứ tự và phân công gợi ý

| File | Nội dung | Thiết bị | Làm sau |
|---|---|---|---|
| `00` | Chuẩn bị, bảng IP/VLAN, tài khoản, khối cấu hình chung | — | — |
| `01_ISP_Internet` | ISP1, ISP2, WEB-PUBLIC, PC-REMOTE | ISP1, ISP2 | 00 |
| `02_TruSo_SwitchTruyCap` | VLAN, port-security, DHCP snooping | ASW-A2, ASW-B1, ASW-B7, ASW-B10, DC-SW, DMZ-SW | 00 |
| `03_TruSo_Core_Dist` | EtherChannel, HSRP, OSPF, DHCP relay | CORE-HQ-01/02, DIST-B-01/02 | 02 |
| `04_TruSo_Bien_ASA_EDGE` | License, ASA, EDGE-HQ (NAT, IP SLA, IPsec), GW-GUEST | ASA-HQ, EDGE-HQ, GW-GUEST-HQ | 03 |
| `05_TruSo_Server_WLC_WiFi` | Server (DHCP, DNS, AAA), PC, WLC, Wi-Fi client | SRV-*, WEB-DMZ, WLC-HQ, PC, laptop | 03, 04 |
| `06_ChiNhanh_HaNoi` | EDGE-HN, CORE-HN-01/02, switch, server chi nhánh | toàn bộ Hà Nội | 01, 04 |
| `07_KiemThu` | 40 kịch bản kiểm thử, lỗi thường gặp, lệnh kiểm tra | — | tất cả |

**Chia việc cho nhóm:** một người làm `01` + `06` (Internet và chi nhánh), một người làm `02` + `03` (lớp 2 và lõi), một người làm `04` + `05` (biên, server, Wi-Fi). Bước `06` cần `04` xong (EDGE-HQ, IPsec) mới kiểm thử VPN được.

## Quy ước dùng

- Mỗi thiết bị: mở thiết bị → tab **CLI** → bấm Enter → gõ `enable` → `configure terminal` → **dán nguyên khối lệnh**. Các dòng bắt đầu bằng `!` là chú thích, Packet Tracer bỏ qua.
- Khối cấu hình chung (mục 7.0 ở cuối file này) **đã được chép sẵn vào từng khối lệnh** của mọi switch/router (trừ ASA và ISP), nên chỉ cần dán một lần.
- Cuối mỗi thiết bị: `end` rồi `write memory` (hoặc `wr`). Các khối lệnh đã có sẵn dòng này, nhưng **nếu dán thêm/sửa lệnh sau đó thì phải tự gõ lại `write memory`**. Server, PC, WLC, AP (làm bằng giao diện) không có lệnh này, chỉ cần lưu file `.pkt` ở bước cuối.
- Sau mỗi file, bấm **Fast Forward Time** (⏩) vài lần để STP, HSRP, OSPF, DHCP hội tụ, rồi chạy phần **Kiểm tra nhanh**.
- Packet Tracer đang tắt nhãn cổng trên sơ đồ: muốn bật lại, vào Options → Preferences → tick *Always Show Port Labels in Logical Workspace*.

## Bản đồ vị trí thiết bị trên sơ đồ Packet Tracer

Sơ đồ chia thành **7 vùng màu**. Muốn tìm thiết bị, nhìn vùng màu rồi vị trí trong vùng:

| Vùng màu | Tên ghi chú trên sơ đồ | Thiết bị (vị trí trong vùng) |
|---|---|---|
| Xám, phía trên | INTERNET / ISP | ISP1 (trên-trái), INET-SW (trên-giữa), ISP2 (trên-phải), PC-REMOTE (dưới-giữa), WEB-PUBLIC (dưới-phải) |
| Cam | EDGE / FIREWALL HQ | EDGE-HQ (trên), ASA-HQ (dưới) |
| Vàng, trái | DMZ | WEB-DMZ (trên), DMZ-SW (dưới) |
| Tím | DATA CENTER | DC-SW (trên); SRV-LMS, SRV-QL, PC-RESEARCH (hàng dưới); SRV-CORE (dưới-phải) |
| Xanh dương | CORE / DISTRIBUTION HQ | CORE-HQ-01 (trên-trái), WLC-HQ (bên trái CORE-01), CORE-HQ-02 (trên-phải), DIST-B-01 và DIST-B-02 (giữa), GW-GUEST-HQ (dưới-trái) |
| Xanh lá, dưới | ACCESS A/B + WI-FI | ASW-A2, ASW-B1, ASW-B7, ASW-B10 (từ trái sang phải); PC, máy in, LAP bên dưới từng switch; LAPTOP-STAFF, LAPTOP-STU, PHONE-GUEST ở hàng dưới cùng |
| Hồng, phải | HANOI BRANCH | EDGE-HN (trên cùng); CORE-HN-01 (trái) và CORE-HN-02 (phải); hàng dưới: ASW-HN1, ASW-HN2, ASW-HN4, SRV-SW-HN; PC, server, AP, LAPTOP-HN bên dưới |

## Cách mở CLI và cách dán lệnh

1. **Double-click** vào thiết bị trên sơ đồ. Cửa sổ thiết bị hiện ra.
2. Chọn tab **CLI**. Nhấn **Enter** để vào dòng lệnh. Nếu hỏi `Would you like to enter the initial configuration dialog?` gõ `no`.
3. Gõ `enable`, rồi `configure terminal`.
4. **Copy nguyên một khối lệnh** (từ dòng ```` ``` ```` mở đến dòng đóng) và **dán** vào cửa sổ CLI (Ctrl+V hoặc chuột phải → Paste).
5. Khối dài (hơn khoảng 60 dòng) nên dán **từng đoạn** rồi kiểm tra không có dòng báo `% Invalid input`. Nếu có lỗi, sửa rồi dán lại đúng dòng đó.
6. Câu `crypto key generate rsa ...` có thể hỏi số bit: nhập `1024`.
7. Mỗi khối kết thúc bằng `end` và `write memory`.
8. **Mỗi thiết bị đã có "phiếu" ngay dưới tiêu đề** ghi rõ: vị trí trên sơ đồ, cách mở, dây đang nối, việc cần làm và cách kiểm tra. Khối lệnh đã gồm cả khối cấu hình chung ở giữa (không cần dán thêm).

Thiết bị dùng giao diện đồ họa (server, PC, WLC, AP): click thiết bị rồi chọn tab được ghi trong phiếu.

## Việc cần làm bằng tay trước khi cấu hình

1. Mở `project.pkt`, kiểm tra thiết bị đã đặt đủ (mục 3 của tài liệu gốc) và đã đổi tên (Display Name) đúng hostname.
2. 6 switch 3650-24PS đã gắn **AC-POWER-SUPPLY**; 2 LAP 3702i đã gắn **Power Adapter**.
3. **3 laptop** (LAPTOP-STAFF, LAPTOP-STU, LAPTOP-HN): tắt nguồn → kéo card mạng cũ ra → kéo **WPC300N** vào → bật lại. (PHONE-GUEST không cần.)
4. Nối dây đúng bảng ở mục 4 bên dưới.

---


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

---

## 7.0 Khối cấu hình chung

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

---

## Kiểm tra nhanh trước khi sang bước tiếp

- Đủ 50 thiết bị, đúng tên; dây nối đúng mục 4 (đèn xanh ở các cổng đã cấu hình; đèn đỏ ở cổng ASA và router là bình thường vì chưa `no shutdown`).
- Cả nhóm đã thống nhất bảng IP/VLAN ở mục 5.

**Bước tiếp theo:** `01_ISP_Internet.md`.
