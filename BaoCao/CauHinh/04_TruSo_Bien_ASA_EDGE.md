# 04 – Trụ sở: biên (ASA, EDGE-HQ, GW-GUEST)
> Bộ hướng dẫn gồm 8 file, làm **đúng thứ tự 00 → 07**. Thông tin chung (IP, VLAN, mật khẩu, khối cấu hình chung) nằm ở file `00`.

- **Thiết bị:** EDGE-HQ (ISR 2911), ASA-HQ (ASA 5506-X), GW-GUEST-HQ (ISR 1941).
- **Cần có trước:** file `01` (ISP) và `03` (core/dist).
- 💾 **Lưu cấu hình:** mỗi khối lệnh đã có `write memory` ở cuối. Nếu phải sửa hoặc dán thêm lệnh sau đó, **tự gõ lại `end` rồi `write memory` (hoặc `wr`)** trên thiết bị đó, nếu không cấu hình sẽ mất khi reload hoặc mở lại file.
- **Thứ tự trong file:** 7.4 license → 7.9 ASA-HQ → 7.10 EDGE-HQ → 7.11 GW-GUEST-HQ.
- **Lưu ý ASA:** cổng ASA mặc định `shutdown`; khối lệnh bên dưới đã có `no shutdown`.
- EDGE-HQ chứa luôn NAT, IP SLA (failover ISP1/ISP2), IPsec site-to-site và Easy VPN. Phần phía Hà Nội của IPsec nằm ở file `06`.


## Danh sách việc trong file này (đánh dấu khi xong)

| ☐ | Bước | Thiết bị | Vị trí trên sơ đồ | Cách mở |
|---|---|---|---|---|
| ☐ | 1 | **Kích hoạt license securityk9 (EDGE-HQ và EDGE-HN)** | EDGE-HQ: vùng **cam**, router **phía trên** · EDGE-HN: vùng **hồng**, router **trên cùng** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` |
| ☐ | 2 | **ASA-HQ** | Vùng **cam** (EDGE / FIREWALL HQ), thiết bị **bên dưới** EDGE-HQ | Double-click ASA → tab **CLI** → nhấn Enter → `enable` (mật khẩu để trống, nhấn Enter) → `configure terminal` |
| ☐ | 3 | **EDGE-HQ** | Vùng **cam**, router **phía trên** (trên ASA) | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 4 | **GW-GUEST-HQ** | Vùng **xanh dương**, router **góc dưới bên trái** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 5 | **VPN client trên PC-REMOTE (tùy chọn)** | Vùng **xám**, PC-REMOTE ở **dưới giữa** | Click PC-REMOTE → tab **Desktop** → **VPN** |

---

### Bước 1 – Kích hoạt license securityk9 (EDGE-HQ và EDGE-HN)

| | |
|---|---|
| **Vị trí trên sơ đồ** | EDGE-HQ: vùng **cam**, router **phía trên** · EDGE-HN: vùng **hồng**, router **trên cùng** |
| **Loại thiết bị** | Router 2911 (cả hai) |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` |
| **Việc cần làm** | Làm cho **cả 2 router** (EDGE-HN làm lại bước này khi tới file 06). Sau khi bật license phải `write memory` rồi `reload`. |
| **Kiểm tra sau khi dán** | Sau reload: `show version` → thấy `securityk9` ở trạng thái `Permanent`/`Evaluation` đã kích hoạt. |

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
### Bước 2 – ASA-HQ

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **cam** (EDGE / FIREWALL HQ), thiết bị **bên dưới** EDGE-HQ |
| **Loại thiết bị** | Firewall ASA 5506-X |
| **Cách mở** | Double-click ASA → tab **CLI** → nhấn Enter → `enable` (mật khẩu để trống, nhấn Enter) → `configure terminal` |
| **Dây đang nối** | G1/1 ← EDGE-HQ G0/2 · G1/2 → CORE-HQ-01 G1/0/24 · G1/3 → CORE-HQ-02 G1/0/24 · G1/4 → DC-SW G0/1 · G1/5 → DC-SW G0/2 · G1/6 → DMZ-SW Fa0/24 · G1/7 → DC-SW Fa0/24 |
| **Việc cần làm** | Làm **đúng 2 phần** trong mục này: Phần A (xóa cấu hình mặc định), rồi Phần B (dán cấu hình chính). Cổng ASA mặc định `shutdown` — khối lệnh đã có `no shutdown`. |
| **Kiểm tra sau khi dán** | `show nameif` → 7 vùng: outside, inside1, inside2, srv-core, srv-app, dmz, research với đúng security level. `show route` có default route. |

**Phần A – Xóa cấu hình mặc định của PT.** ASA trong PT có sẵn DHCP và địa chỉ 192.168.1.1 trên G1/2. Xem bằng `show running-config`, rồi gỡ:

```
enable
! (Password: Enter de trong)
configure terminal
no dhcpd enable inside
no dhcpd address 192.168.1.5-192.168.1.36 inside
! Neu show run co "object network ..." va "nat (inside,outside) ..." mac dinh thi go them:
! no object network <ten-object>
```

**Phần B – Cấu hình chính:**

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

### Bước 3 – EDGE-HQ

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **cam**, router **phía trên** (trên ASA) |
| **Loại thiết bị** | Router 2911 |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/0 ← ISP1 G0/0 · G0/1 ← ISP2 G0/0 · G0/2 → ASA G1/1 |
| **Việc cần làm** | IP 3 cổng, định tuyến, NAT, IP SLA (failover ISP1 ↔ ISP2), IPsec site-to-site, Easy VPN. Cần đã bật license (bước trên). |
| **Kiểm tra sau khi dán** | `show ip interface brief` → G0/0, G0/1, G0/2 `up/up`. `ping 100.64.0.100` thành công. `show track` → SLA đang `Up`. |

```
enable
configure terminal
hostname EDGE-HQ
! --- Khoi cau hinh chung 7.0 ---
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
! --- het khoi chung ---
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

### Bước 4 – GW-GUEST-HQ

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xanh dương**, router **góc dưới bên trái** |
| **Loại thiết bị** | Router 1941 |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/0 ← CORE-HQ-01 G1/0/5 (VLAN 90) · G0/1 → INET-SW Fa0/3 |
| **Việc cần làm** | Gateway + DHCP cho mạng khách 172.16.0.0/22, NAT ra Internet riêng, không có đường về mạng nội bộ. |
| **Kiểm tra sau khi dán** | `show ip interface brief` → G0/0 `up/up`, G0/1 `up/up`. `ping 100.64.0.100` thành công. |

```
enable
configure terminal
hostname GW-GUEST-HQ
! --- Khoi cau hinh chung 7.0 ---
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
! --- het khoi chung ---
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

### Bước 5 – VPN client trên PC-REMOTE (tùy chọn)

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xám**, PC-REMOTE ở **dưới giữa** |
| **Cách mở** | Click PC-REMOTE → tab **Desktop** → **VPN** |
| **Việc cần làm** | Chỉ làm khi đã cấu hình xong Easy VPN trên EDGE-HQ. |
| **Kiểm tra sau khi làm** | Bấm Connect → PC nhận IP 10.30.0.x. |

Desktop → **VPN**:
- GroupName `YD-VPN`, Group Key `YdVpn@2026`
- Host IP (Server IP) `203.0.113.2`
- Username `vpnuser01`, Password `Vpn@2026`

Bấm Connect; sau khi kết nối, PC nhận IP 10.30.0.x.

---

## Kiểm tra nhanh trước khi sang bước tiếp

- `show nameif` trên ASA: 7 vùng đúng tên và security level.
- `show ip interface brief` trên EDGE-HQ: G0/0, G0/1, G0/2 `up/up`.
- EDGE-HQ `ping 100.64.0.100` (WEB-PUBLIC) thành công.
- `show track` / `show ip sla statistics` trên EDGE-HQ: SLA đang chạy.
- Hai đầu ASA: `show route` có default route về EDGE-HQ.

**Bước tiếp theo:** `05_TruSo_Server_WLC_WiFi.md`.
