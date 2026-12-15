# 07 – Kiểm thử, lỗi thường gặp và lệnh kiểm tra
> Bộ hướng dẫn gồm 8 file, làm **đúng thứ tự 00 → 07**. Thông tin chung (IP, VLAN, mật khẩu, khối cấu hình chung) nằm ở file `00`.

- **Cần có trước:** file `01` đến `06` hoàn thành. Trước khi kiểm thử, bấm **Fast Forward Time** 3–5 lần.
- Mỗi kịch bản nên chụp màn hình (CLI + Command Prompt/Web Browser) để đưa vào báo cáo và video.
- Cuối cùng: gõ lại `write memory` (hoặc `wr`) trên **mọi** switch/router/ASA đã bị sửa trong lúc kiểm thử (ví dụ sau khi `shutdown`/`no shutdown` thử dự phòng), rồi **File → Save** (Ctrl+S) file `.pkt`.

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

## Phụ lục – Lệnh kiểm tra nhanh theo thiết bị

| Thiết bị | Lệnh |
|---|---|
| Switch truy cập | `show vlan brief`, `show interfaces trunk`, `show port-security`, `show ip dhcp snooping binding` |
| Core/Dist | `show standby brief`, `show etherchannel summary`, `show ip ospf neighbor`, `show ip route`, `show spanning-tree root` |
| ASA | `show nameif`, `show route`, `show access-list`, `show conn`, `show xlate` |
| EDGE | `show ip nat translations`, `show track`, `show ip sla statistics`, `show crypto isakmp sa`, `show crypto ipsec sa`, `show crypto session` |
| CORE-HN | `show access-lists EXAM-IN`, `show standby brief`, `show ip ospf neighbor` |
| WLC | GUI: Monitor → Summary, Wireless → All APs, Monitor → Clients |

---

## Kiểm tra nhanh trước khi sang bước tiếp

- Bảng 9.7 cho biết kịch bản nào chứng minh mục tiêu đề bài nào; cần chụp đủ T1–T40 (T40 tùy chọn).

**Hoàn thành.** Lưu file `project.pkt` và chụp ảnh đưa vào báo cáo.
