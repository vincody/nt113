# 01 – ISP và Internet giả lập
> Bộ hướng dẫn gồm 8 file, làm **đúng thứ tự 00 → 07**. Thông tin chung (IP, VLAN, mật khẩu, khối cấu hình chung) nằm ở file `00`.

- **Thiết bị:** ISP1, ISP2 (CLI); INET-SW (không cấu hình); WEB-PUBLIC, PC-REMOTE (giao diện đồ họa).
- **Cần có trước:** file `00`.
- **Mục tiêu:** dựng mạng "Internet" giả lập, hai ISP thấy nhau qua dải 100.64.0.0/24.

---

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

### 8.2 Internet giả lập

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
