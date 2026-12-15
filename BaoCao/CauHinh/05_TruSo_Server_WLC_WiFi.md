# 05 – Trụ sở: server, PC, WLC và Wi-Fi
> Bộ hướng dẫn gồm 8 file, làm **đúng thứ tự 00 → 07**. Thông tin chung (IP, VLAN, mật khẩu, khối cấu hình chung) nằm ở file `00`.

- **Thiết bị:** SRV-CORE, SRV-LMS, SRV-QL, WEB-DMZ, PC-RESEARCH, các PC người dùng, WLC-HQ, LAP-A2, LAP-B1, LAPTOP-STAFF, LAPTOP-STU, PHONE-GUEST.
- **Cần có trước:** file `03` và `04` (có đường ra ASA/EDGE và DHCP relay).
- **Cách làm:** hoàn toàn trên giao diện đồ họa (Desktop, Services, Config), không dùng CLI.
- **Thứ tự:** 8.1 server → 8.3 PC → 8.4 WLC → 8.5 client Wi-Fi.

---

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

---

## Kiểm tra nhanh trước khi sang bước tiếp

- PC-STAFF-A1, PC-GV-B1, PC-LAB-1, PC-LIB: `ipconfig` nhận IP động đúng subnet (10.10.20.x, 10.10.21.x, 10.10.32.x, 10.10.40.x), gateway là VIP .1.
- PC-STAFF-A1 `ping 10.10.100.11` (SRV-CORE) thành công.
- WLC: **Wireless → All APs** thấy 2 AP.
- LAPTOP-STAFF nhận IP 10.10.56.x; LAPTOP-STU nhận 10.10.64.x; PHONE-GUEST nhận 172.16.0.x.

**Bước tiếp theo:** `06_ChiNhanh_HaNoi.md`.
