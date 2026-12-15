# 05 – Trụ sở: server, PC, WLC và Wi-Fi
> Bộ hướng dẫn gồm 8 file, làm **đúng thứ tự 00 → 07**. Thông tin chung (IP, VLAN, mật khẩu, khối cấu hình chung) nằm ở file `00`.

- **Thiết bị:** SRV-CORE, SRV-LMS, SRV-QL, WEB-DMZ, PC-RESEARCH, các PC người dùng, WLC-HQ, LAP-A2, LAP-B1, LAPTOP-STAFF, LAPTOP-STU, PHONE-GUEST.
- **Cần có trước:** file `03` và `04` (có đường ra ASA/EDGE và DHCP relay).
- ⚠️ **LẮP CARD WI-FI TRƯỚC KHI LÀM BƯỚC 5:** LAPTOP-STAFF và LAPTOP-STU chưa có card Wi-Fi (xem khung cảnh báo ở Bước 5).
- **Cách làm:** hoàn toàn trên giao diện đồ họa (Desktop, Services, Config), không dùng CLI.
- **Thứ tự:** 8.1 server → 8.3 PC → 8.4 WLC → 8.5 client Wi-Fi.


## Danh sách việc trong file này (đánh dấu khi xong)

| ☐ | Bước | Thiết bị | Vị trí trên sơ đồ | Cách mở |
|---|---|---|---|---|
| ☐ | 1 | **SRV-CORE** | Vùng **tím** (DATA CENTER), server **dưới cùng bên phải** | Click SRV-CORE → các tab **Desktop** (IP) và **Services** (DHCP, DNS, AAA, SYSLOG, NTP) |
| ☐ | 2 | **SRV-LMS, SRV-QL, WEB-DMZ, PC-RESEARCH** | SRV-LMS, SRV-QL, PC-RESEARCH: vùng **tím**, hàng dưới DC-SW · WEB-DMZ: vùng **vàng** (DMZ), góc trên-trái | Click thiết bị → **Desktop → IP Configuration**; **Services → HTTP** để sửa trang |
| ☐ | 3 | **PC người dùng và máy in trụ sở** | Vùng **xanh lá**: PC-STAFF-A1, PC-ADMIN, PRINTER-A2 **dưới ASW-A2**; PC-GV-B1 dưới ASW-B1; PC-LAB-1/2 dưới ASW-B7; PC-LIB dưới ASW-B10 | Click thiết bị → **Desktop → IP Configuration** |
| ☐ | 4 | **WLC-HQ và hai AP** | WLC-HQ: vùng **xanh dương**, **bên trái CORE-HQ-01** · LAP-A2 (dưới ASW-A2) và LAP-B1 (dưới ASW-B1): vùng **xanh lá** | Click WLC-HQ → tab **Config** (đặt IP) → rồi vào giao diện web từ PC-ADMIN: trình duyệt `http://10.10.11.10` |
| ☐ | 5 | **Client Wi-Fi** | LAPTOP-STAFF, LAPTOP-STU, PHONE-GUEST: vùng **xanh lá**, **hàng dưới cùng** | Laptop: click → **Desktop → PC Wireless**. Điện thoại: click → **Config → Wireless0** |

---

### 8.1 Máy chủ trụ sở

#### Bước 1 – SRV-CORE

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **tím** (DATA CENTER), server **dưới cùng bên phải** |
| **Loại thiết bị** | Server-PT |
| **Cách mở** | Click SRV-CORE → các tab **Desktop** (IP) và **Services** (DHCP, DNS, AAA, SYSLOG, NTP) |
| **Dây đang nối** | Fa0 → DC-SW Fa0/1 |
| **Việc cần làm** | Đặt IP tĩnh; bật DHCP và tạo **8 pool** theo bảng; DNS 4 bản ghi; AAA (client WLC + 2 user); SYSLOG và NTP bật On. |
| **Kiểm tra sau khi làm** | Từ PC-STAFF-A1: `ipconfig /renew` → nhận IP 10.10.20.x (cần file 03, 04 xong). |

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

#### Bước 2 – SRV-LMS, SRV-QL, WEB-DMZ, PC-RESEARCH

| | |
|---|---|
| **Vị trí trên sơ đồ** | SRV-LMS, SRV-QL, PC-RESEARCH: vùng **tím**, hàng dưới DC-SW · WEB-DMZ: vùng **vàng** (DMZ), góc trên-trái |
| **Cách mở** | Click thiết bị → **Desktop → IP Configuration**; **Services → HTTP** để sửa trang |
| **Việc cần làm** | Điền IP/Gateway/DNS và nội dung HTTP theo bảng dưới. |
| **Kiểm tra sau khi làm** | Mỗi máy `ping` được gateway của nó (10.10.110.1, 10.10.200.1, 10.10.120.1) khi ASA đã cấu hình. |

| Máy | IP / Mask | Gateway | DNS | HTTP (Services → HTTP → sửa index.html) |
|---|---|---|---|---|
| SRV-LMS | 10.10.110.11 /24 | 10.10.110.1 | 10.10.100.11 | `<h1>LMS - He thong hoc tap</h1>` |
| SRV-QL | 10.10.110.31 /24 | 10.10.110.1 | 10.10.100.11 | `<h1>HE THONG QUAN LY - Noi bo</h1>` |
| WEB-DMZ | 10.10.200.11 /24 | 10.10.200.1 | 10.10.100.11 | `<h1>Website Truong Dai hoc Y</h1>` |
| PC-RESEARCH | 10.10.120.10 /23 | 10.10.120.1 | 10.10.100.11 | — |

Trên SRV-LMS, SRV-QL, WEB-DMZ: tắt DHCP, DNS và các dịch vụ không dùng; chỉ để HTTP/HTTPS.

### Bước 3 – PC người dùng và máy in trụ sở

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xanh lá**: PC-STAFF-A1, PC-ADMIN, PRINTER-A2 **dưới ASW-A2**; PC-GV-B1 dưới ASW-B1; PC-LAB-1/2 dưới ASW-B7; PC-LIB dưới ASW-B10 |
| **Cách mở** | Click thiết bị → **Desktop → IP Configuration** |
| **Việc cần làm** | Máy dùng **DHCP**: chọn *DHCP*. Máy tĩnh (PC-ADMIN, PRINTER-A2): nhập theo danh sách. |
| **Kiểm tra sau khi làm** | `ipconfig` đúng subnet, gateway là VIP `.1`. |

- PC-STAFF-A1, PC-GV-B1, PC-LAB-1/2, PC-LIB: **IP Configuration → DHCP**.
- PC-ADMIN: tĩnh 10.10.10.50/24, GW 10.10.10.1, DNS 10.10.100.11.
- PRINTER-A2: tĩnh 10.10.20.5/24, GW 10.10.20.1.

### Bước 4 – WLC-HQ và hai AP

| | |
|---|---|
| **Vị trí trên sơ đồ** | WLC-HQ: vùng **xanh dương**, **bên trái CORE-HQ-01** · LAP-A2 (dưới ASW-A2) và LAP-B1 (dưới ASW-B1): vùng **xanh lá** |
| **Loại thiết bị** | WLC-3504 và 2 AP 3702i |
| **Cách mở** | Click WLC-HQ → tab **Config** (đặt IP) → rồi vào giao diện web từ PC-ADMIN: trình duyệt `http://10.10.11.10` |
| **Việc cần làm** | Đặt IP quản lý, tạo 3 dynamic interface, khai báo RADIUS, tạo 3 WLAN. |
| **Kiểm tra sau khi làm** | WLC → **Wireless → All APs** thấy 2 AP (chờ 1–2 phút, bấm Fast Forward). |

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

### Bước 5 – Client Wi-Fi

> ⚠️ **PHẢI LẮP CARD WI-FI CHO LAPTOP-STAFF VÀ LAPTOP-STU TRƯỚC (hiện chưa có):**
> 1. Click laptop → tab **Physical**.
> 2. Bấm nút nguồn trên hình laptop để **tắt máy**.
> 3. Kéo card mạng có dây đang gắn (PT-LAPTOP-NM-1CFE) ra khỏi khe, thả vào danh sách module bên trái.
> 4. Kéo module **PT-LAPTOP-NM-1W** (card **WPC300N**, Wi-Fi) từ danh sách vào đúng khe đó.
> 5. Bấm nút nguồn để **bật lại máy**. Sau đó mới có tab **PC Wireless** trong Desktop.
>
> PHONE-GUEST là smartphone, đã có Wi-Fi sẵn, không cần lắp.

| | |
|---|---|
| **Vị trí trên sơ đồ** | LAPTOP-STAFF, LAPTOP-STU, PHONE-GUEST: vùng **xanh lá**, **hàng dưới cùng** |
| **Cách mở** | Laptop: click → **Desktop → PC Wireless**. Điện thoại: click → **Config → Wireless0** |
| **Việc cần làm** | Chọn SSID và nhập tài khoản/PSK theo bảng. Laptop cần đã thay card **WPC300N** (file 00). |
| **Kiểm tra sau khi làm** | LAPTOP-STAFF nhận IP 10.10.56.x; LAPTOP-STU 10.10.64.x; PHONE-GUEST 172.16.0.x. |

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
