# 01 – ISP và Internet giả lập
> Bộ hướng dẫn gồm 8 file, làm **đúng thứ tự 00 → 07**. Thông tin chung (IP, VLAN, mật khẩu, khối cấu hình chung) nằm ở file `00`.

- **Thiết bị:** ISP1, ISP2 (CLI); INET-SW (không cấu hình); WEB-PUBLIC, PC-REMOTE (giao diện đồ họa).
- **Cần có trước:** file `00`.
- 💾 **Lưu cấu hình:** mỗi khối lệnh đã có `write memory` ở cuối. Nếu phải sửa hoặc dán thêm lệnh sau đó, **tự gõ lại `end` rồi `write memory` (hoặc `wr`)** trên thiết bị đó, nếu không cấu hình sẽ mất khi reload hoặc mở lại file.
- **Mục tiêu:** dựng mạng "Internet" giả lập, hai ISP thấy nhau qua dải 100.64.0.0/24.


## Danh sách việc trong file này (đánh dấu khi xong)

| ☐ | Bước | Thiết bị | Vị trí trên sơ đồ | Cách mở |
|---|---|---|---|---|
| ☐ | 1 | **ISP1** | Vùng **xám** (INTERNET / ISP), router **góc trên bên trái** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 2 | **ISP2** | Vùng **xám**, router **góc trên bên phải** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 3 | **WEB-PUBLIC và PC-REMOTE** | Vùng **xám**: WEB-PUBLIC ở **dưới bên phải**, PC-REMOTE ở **dưới giữa** | Click thiết bị → tab **Desktop** → **IP Configuration** (chọn *Static*); WEB-PUBLIC thêm tab **Services** → HTTP và DNS |

---

### Bước 1 – ISP1

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xám** (INTERNET / ISP), router **góc trên bên trái** |
| **Loại thiết bị** | Router 2911 |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/0 → EDGE-HQ G0/0 · G0/1 → EDGE-HN G0/0 · G0/2 → INET-SW G0/1 |
| **Việc cần làm** | Đặt tên, IP 3 cổng, bật cổng, route tĩnh sang dải của ISP2. Dán khối lệnh bên dưới (kết thúc bằng `write memory`). |
| **Kiểm tra sau khi dán** | `show ip interface brief` → G0/2 `up/up` ngay (nối switch). G0/0 và G0/1 có thể còn `down` đến khi làm xong EDGE-HQ (file 04) và EDGE-HN (file 06) — đây là bình thường. |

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

### Bước 2 – ISP2

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xám**, router **góc trên bên phải** |
| **Loại thiết bị** | Router 2911 |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/0 → EDGE-HQ G0/1 · G0/1 → EDGE-HN G0/1 · G0/2 → INET-SW G0/2 |
| **Việc cần làm** | Đặt tên, IP 3 cổng, bật cổng, route tĩnh sang dải của ISP1. |
| **Kiểm tra sau khi dán** | `show ip interface brief` → G0/2 `up/up`. Từ ISP1 gõ `ping 100.64.0.2` → thành công (cả hai ISP đã cấu hình). |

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

### Bước 3 – WEB-PUBLIC và PC-REMOTE

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xám**: WEB-PUBLIC ở **dưới bên phải**, PC-REMOTE ở **dưới giữa** |
| **Loại thiết bị** | WEB-PUBLIC: Server-PT · PC-REMOTE: PC-PT |
| **Cách mở** | Click thiết bị → tab **Desktop** → **IP Configuration** (chọn *Static*); WEB-PUBLIC thêm tab **Services** → HTTP và DNS |
| **Dây đang nối** | WEB-PUBLIC Fa0 → INET-SW Fa0/1 · PC-REMOTE Fa0 → INET-SW Fa0/2 |
| **Việc cần làm** | Điền IP, Mask, Gateway, DNS theo bảng ngay bên dưới; bật HTTP (sửa index.html) và DNS trên WEB-PUBLIC. |
| **Kiểm tra sau khi làm** | WEB-PUBLIC: Desktop → Command Prompt → `ping 100.64.0.1` và `ping 100.64.0.2` thành công. |

| Máy | IP / Mask | Gateway | DNS | Ghi chú |
|---|---|---|---|---|
| WEB-PUBLIC | 100.64.0.100 /24 | 100.64.0.1 | 100.64.0.100 | HTTP: `<h1>Internet</h1>`; DNS: `internet.test` → 100.64.0.100, `www.yd.edu.vn` → 203.0.113.3 |
| PC-REMOTE | 100.64.0.50 /24 | 100.64.0.2 | 100.64.0.100 | Người dùng VPN |

---

## Kiểm tra nhanh trước khi sang bước tiếp

- `show ip interface brief` trên ISP1, ISP2: 3 cổng `up/up`.
- Trên ISP1: `ping 100.64.0.2` thành công (tới ISP2).
- WEB-PUBLIC `ping 100.64.0.1` và `ping 100.64.0.2` thành công.

**Bước tiếp theo:** `02_TruSo_SwitchTruyCap.md`.
