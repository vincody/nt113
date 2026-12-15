# 3. THIẾT KẾ HỆ THỐNG MẠNG

## 3.1 Thiết kế mô hình mạng logic

### 3.1.1 Định hướng thiết kế

| Nguyên tắc | Cách áp dụng |
|---|---|
| Phân lớp (hierarchical) | Tòa B (10 tầng, ~1.270 điểm mạng): mô hình **3 lớp** truy cập – phân phối – lõi. Tòa A (4 tầng, có DC): **collapsed core**, switch lõi kiêm vai trò phân phối cho tòa A. Chi nhánh: collapsed core 2 lớp [7] |
| Dự phòng | Mọi thành phần từ lớp phân phối trở lên đều có cặp; gateway dùng **HSRP**; uplink kép; 2 ISP; tường lửa HA; máy chủ N+1 (xem 2.3.7) |
| Phân vùng an ninh | Tường lửa NGFW chia vùng: Outside, DMZ, Inside (người dùng), Server, Research, Management. Wi-Fi khách đi đường Internet riêng, không có gateway trong mạng nội bộ [6] |
| Định tuyến | OSPF trong từng địa điểm; OSPF qua 2 tunnel IPsec giữa hai địa điểm; default route về tường lửa |
| Wi-Fi tập trung | Cặp WLC HA SSO tại DC trụ sở quản lý toàn bộ 135 AP; AP chi nhánh chạy chế độ FlexConnect để vẫn hoạt động khi mất WAN |

### 3.1.2 Sơ đồ logic tổng thể

![Hình 3.1 – Sơ đồ tổng thể hệ thống mạng](images/01_tong_the.png)

*Hình 3.1 – Sơ đồ tổng thể (bản gốc: `SoDo_Topology.drawio`, trang 1).*


> Bản Markdown dùng Mermaid để mô tả; khi đưa vào file .docx sẽ vẽ lại bằng draw.io/Visio theo đúng cấu trúc này.

```mermaid
flowchart TB
  subgraph INET[Internet]
    ISP1[ISP1 - Leased line 2 Gbps]
    ISP2[ISP2 - Leased line 2 Gbps]
    ISPG[ISP3 - FTTH 1 Gbps<br/>Wi-Fi khách]
    RU[Người dùng từ xa<br/>VPN 150 phiên]
  end

  subgraph HQ[Trụ sở TP.HCM]
    FW[FW-HQ-01/02<br/>NGFW HA active-standby]
    GFW[GFW-HQ<br/>FW khách + captive portal]
    subgraph DMZ[Vùng DMZ - VLAN 200]
      WEB[Web, cổng tuyển sinh]
      LMSF[LMS front-end]
    end
    CORE[CORE-HQ-01/02<br/>L3, HSRP cho VLAN tòa A + Wi-Fi]
    subgraph DC[Data Center - tòa A tầng 1]
      DCSW[DC-SW-01/02<br/>ToR]
      SRV[Server zone<br/>AD, DNS, DHCP, RADIUS,<br/>LMS DB, Hệ thống quản lý]
      RES[Research zone<br/>Cụm 4 host, 100 VM]
      STO[Storage + Backup]
      MGT[Management zone<br/>Giám sát, Syslog, iDRAC]
      WLC[WLC-01/02 HA SSO]
    end
    subgraph TA[Tòa A tầng 2-4]
      ASWA[Access switch<br/>VLAN 20 Nhân viên]
    end
    subgraph TB[Tòa B tầng 1-10]
      DIST[DIST-B-01/02<br/>L3, HSRP cho VLAN tòa B]
      ASWB[Access switch theo tầng<br/>VLAN 21, 31-33, 40]
    end
  end

  subgraph HN[Chi nhánh Hà Nội]
    FWHN[FW-HN-01/02 HA]
    GFWHN[GFW-HN<br/>FW khách]
    COREHN[CORE-HN-01/02<br/>L3, HSRP]
    EXS[Máy chủ thi cục bộ<br/>RODC, RADIUS, NAS sao lưu]
    EXAM[Phòng thi VLAN 30-31<br/>chỉ tới máy chủ thi]
    ASWHN[Access: văn phòng, phòng học,<br/>Wi-Fi FlexConnect]
  end

  ISP1 --- FW
  ISP2 --- FW
  RU -. IPsec VPN .-> FW
  ISPG --- GFW
  FW --- DMZ
  FW --- CORE
  FW --- DCSW
  GFW -. VLAN 90 qua WLC .- WLC
  CORE --- DCSW
  CORE --- ASWA
  CORE --- DIST
  DIST --- ASWB
  DCSW --- SRV
  DCSW --- RES
  DCSW --- STO
  DCSW --- MGT
  CORE --- WLC
  FW == "2 tunnel IPsec<br/>site-to-site" ==> FWHN
  FWHN --- COREHN
  GFWHN --- COREHN
  COREHN --- EXS
  COREHN --- EXAM
  COREHN --- ASWHN
```

### 3.1.3 Mô tả các khối chức năng

**a) Biên Internet trụ sở**
- Cặp tường lửa **FW-HQ-01/02** chạy HA active/standby, mỗi máy nối tới cả 2 ISP. Chức năng SD-WAN của tường lửa thực hiện cân bằng tải và chuyển đổi dự phòng giữa ISP1 và ISP2 theo chính sách:
  - Dịch vụ DMZ, VPN, site-to-site: ưu tiên ISP1, dự phòng ISP2.
  - Wi-Fi sinh viên, phòng thực hành: ưu tiên ISP2, dự phòng ISP1.
  - Nhân viên: cân bằng tải hai ISP.
- NAT: PAT ra Internet cho các vùng nội bộ; Static NAT (Virtual IP) cho dịch vụ DMZ trên dải IP công cộng của cả hai ISP (DNS công khai trỏ 2 bản ghi, hoặc dùng DNS failover).
- VPN truy cập từ xa: IPsec/IKEv2 dial-up bằng FortiClient, xác thực qua RADIUS → AD + MFA, cấp IP từ pool 10.30.0.0/24.

**b) Vùng DMZ**
- Chứa web trường, cổng tuyển sinh và **LMS front-end** (reverse proxy/web tier). CSDL của LMS nằm ở vùng Server; DMZ chỉ được mở đúng cổng CSDL tới máy CSDL đó.
- Hệ thống quản lý **không** có thành phần nào trong DMZ, nên không thể truy cập từ Internet. Nhân viên làm việc từ xa vào hệ thống quản lý bắt buộc qua VPN.

**c) Lõi trụ sở**
- **CORE-HQ-01/02**: 2 switch L3 độc lập, nối với nhau bằng EtherChannel 2 × 100 Gbps.
- Làm gateway (HSRP) cho VLAN tòa A, VLAN Wi-Fi nội bộ và VLAN quản trị thiết bị.
- Định tuyến OSPF area 0 với DIST-B và với tường lửa.
- Lưu lượng người dùng → vùng Server/Research/Management **bắt buộc đi qua tường lửa**: gateway của các VLAN máy chủ đặt trên tường lửa, không đặt trên switch lõi, để mọi truy cập vào DC đều được kiểm soát chính sách.

**d) Phân phối tòa B**
- **DIST-B-01/02**: cặp switch L3, gateway HSRP cho các VLAN tòa B. Chia tải HSRP: VLAN lẻ active trên DIST-B-01, VLAN chẵn active trên DIST-B-02. Root bridge STP của mỗi VLAN được đặt trùng với router HSRP active để đường đi tối ưu.
- Mỗi stack switch tầng có 2 uplink 10 Gbps, mỗi uplink tới một switch phân phối.

**e) Data Center**
- **DC-SW-01/02**: cặp switch ToR, mỗi máy chủ nối 2 cổng 25 Gbps tới 2 switch (LACP hoặc active/backup).
- Các vùng trong DC:

| Vùng | Nội dung | Gateway |
|---|---|---|
| Server | AD/DNS ×2, DHCP ×2, RADIUS ×2, LMS (app, DB), Hệ thống quản lý (app, DB) | Tường lửa |
| Research | 100 VM nghiên cứu | Tường lửa |
| Storage | iSCSI giữa host và hệ thống lưu trữ | **Không định tuyến** (L2 nội bộ DC) |
| Cluster | Di trú VM, heartbeat cụm | Không định tuyến |
| Backup | Máy chủ sao lưu | Tường lửa |
| Management | Giám sát, syslog, NMS, iDRAC/OOB, jump host quản trị | Tường lửa |

- Mạng lưu trữ và cụm tách riêng, không đi qua tường lửa, để lưu lượng lớn giữa host và storage không làm nghẽn tường lửa.

**f) Wi-Fi**
- Cặp **WLC-01/02** chạy HA SSO: khi WLC chính lỗi, AP và client chuyển sang WLC phụ trong khoảng dưới 1 giây, không mất kết nối.
- Các SSID:

| SSID | Xác thực | VLAN trụ sở / chi nhánh | Ghi chú |
|---|---|---|---|
| YD-Staff | WPA3-Enterprise 802.1X (PEAP, tài khoản AD) | 50 / 50 | RADIUS trả về VLAN theo nhóm AD |
| YD-Student | WPA3-Enterprise 802.1X | 60 / 60 | Tắt tại tầng thi chi nhánh trong giờ thi |
| YD-Guest | Mở + captive portal (mã truy cập/SMS) | 90 / 90 | Client isolation, giới hạn 2 Mbps/thiết bị, phiên 4 giờ |

- Có thể gộp YD-Staff và YD-Student thành một SSID, gán VLAN động theo nhóm người dùng (dynamic VLAN assignment). Thiết kế giữ 2 SSID để dễ bật/tắt riêng khi thi.
- Tối ưu mật độ cao [3]:
  - Kênh 20/40 MHz ở 5 GHz cho phòng học liền kề.
  - Tắt tốc độ thấp (< 12 Mbps).
  - Band steering về 5/6 GHz.
  - Giới hạn client/radio.
  - Multicast-to-unicast, proxy ARP để giảm broadcast trong VLAN Wi-Fi lớn.
- **Tách mạng khách:** lưu lượng khách được AP đóng gói trong tunnel CAPWAP về WLC, WLC thả vào VLAN 90. VLAN 90 **không có SVI** trên bất kỳ switch nội bộ nào; gateway duy nhất là tường lửa khách GFW-HQ nối với ISP3. Khách vì vậy không có đường định tuyến nào vào mạng nội bộ.
- **Chi nhánh:** AP chạy **FlexConnect local switching + local authentication**. Lưu lượng người dùng đi thẳng ra switch chi nhánh, xác thực qua RADIUS tại chi nhánh; khi mất WAN, AP vẫn phát sóng và client vẫn đăng nhập được.

**g) Chi nhánh Hà Nội** (theo quyết định ở mục 2.4)
- **FW-HN-01/02** (HA) nối 2 ISP, dựng 2 tunnel IPsec route-based về trụ sở: tunnel 1 qua ISP1 (OSPF cost 10), tunnel 2 qua ISP2 (cost 20). Khi tunnel 1 lỗi, OSPF tự chuyển sang tunnel 2.
- **CORE-HN-01/02**: cặp switch L3, HSRP cho các VLAN người dùng. Các VLAN máy chủ và phòng thi có gateway trên tường lửa chi nhánh, để kiểm soát chặt.
- Phòng thi (VLAN 30, 31):
  - Chỉ được truy cập máy chủ thi (VLAN 110) qua HTTPS, cùng DHCP/DNS cục bộ.
  - Chặn Internet, chặn tới mọi VLAN khác và tới trụ sở.
  - Chính sách theo lịch (schedule) mở đúng trong khung giờ đợt thi.
  - Ngoài giờ thi, phòng máy có thể dùng làm phòng thực hành bằng cách áp chính sách khác (do quản trị bật).
- Máy chủ cục bộ: RODC/DNS/DHCP, RADIUS (NPS), máy chủ thi và NAS sao lưu offsite cho trụ sở.

### 3.1.4 Các giao thức và cấu hình cần có

| Nhóm | Giao thức / Tính năng | Áp dụng | Mục đích |
|---|---|---|---|
| Lớp 2 | IEEE 802.1Q trunk [8] | Mọi uplink giữa switch, switch–AP (AP trụ sở chỉ cần VLAN 11; AP chi nhánh trunk VLAN 11, 50, 60, 90) | Mang nhiều VLAN |
| | VTP mode transparent | Toàn bộ switch | Tránh xóa nhầm VLAN |
| | Rapid PVST+ | Access–phân phối | Hội tụ nhanh; root trùng HSRP active |
| | LACP EtherChannel | Core–core, dist–dist, core–dist, DC-SW–server | Tăng băng thông, dự phòng liên kết |
| | Stacking | Switch truy cập cùng tầng | Quản lý như 1 thiết bị, uplink phân tán trên các thành viên |
| Lớp 3 | Inter-VLAN routing (SVI) | Core, Dist | Định tuyến giữa VLAN |
| | **HSRPv2** [5] | Cặp Core, Dist, Core-HN | Gateway dự phòng; priority 110/100, preempt, track uplink |
| | OSPFv2 area 0 [9] | Core, Dist, FW (HQ); Core-HN, FW-HN; tunnel IPsec | Định tuyến động, hội tụ nhanh |
| | Default route | FW → ISP; OSPF quảng bá default (default-information originate) | Ra Internet |
| | DHCP relay (ip helper-address) | SVI các VLAN người dùng → 10.10.100.21/22 (HN → 10.20.100.21) | DHCP tập trung, 2 máy chủ failover |
| Biên | NAT/PAT, Static NAT (VIP) | FW | Internet ra / dịch vụ DMZ vào |
| | SD-WAN / Policy-based routing | FW | Phân hoạch lưu lượng giữa 2 ISP, kiểm tra link (health check) |
| | IPsec IKEv2 [10] | FW-HQ ↔ FW-HN (site-to-site), FW-HQ ↔ người dùng từ xa | VPN |
| | Firewall policy theo vùng, IPS, lọc web, chống mã độc | FW | Thực thi ma trận truy cập 2.2.2 |
| Wi-Fi | CAPWAP, 802.1X/EAP-PEAP [4], WPA3-Enterprise | AP, WLC, RADIUS | Xác thực từng người |
| | FlexConnect | AP chi nhánh | Hoạt động độc lập khi mất WAN |
| | Captive portal, client isolation, rate-limit | SSID khách | Mạng khách |
| An ninh truy cập | Port security, DHCP snooping, Dynamic ARP Inspection, BPDU Guard, PortFast, Storm control | Cổng truy cập | Chống giả mạo DHCP/ARP, vòng lặp |
| | Tắt cổng không dùng, đưa vào VLAN 999 (black-hole); native VLAN 998 không dùng | Toàn bộ switch | Chống VLAN hopping |
| Quản trị | SSH v2, AAA qua TACACS+/RADIUS, ACL VTY chỉ cho VLAN 10 + vùng Management | Mọi thiết bị | Quản trị an toàn, không lộ ra Internet |
| | SNMPv3, Syslog, NTP | Mọi thiết bị → máy chủ Management | Giám sát, đồng bộ thời gian log |
| QoS | Đánh dấu DSCP, ưu tiên LMS/thi (AF41), VPN, hệ thống quản lý; giới hạn khách | WLC, FW, switch | Đảm bảo thi trực tuyến giờ cao điểm |
| Sẵn sàng DC | Cụm Proxmox VE HA, Windows AD 2 DC, DHCP failover, 2 RADIUS, LMS 2 web + DB replication | Máy chủ | Đạt 99,9% |

**Cấu hình mẫu HSRP + OSPF trên DIST-B-01** (minh họa):

```
interface Vlan31
 description LAB-F7
 ip address 10.10.32.2 255.255.254.0
 ip helper-address 10.10.100.21
 ip helper-address 10.10.100.22
 standby version 2
 standby 31 ip 10.10.32.1
 standby 31 priority 110
 standby 31 preempt
 standby 31 track 1 decrement 20
!
track 1 interface HundredGigE1/0/25 line-protocol
!
spanning-tree mode rapid-pvst
spanning-tree vlan 21,31,33 root primary
spanning-tree vlan 32,40 root secondary
!
router ospf 1
 router-id 10.255.255.3
 passive-interface default
 no passive-interface HundredGigE1/0/25
 no passive-interface HundredGigE1/0/26
 network 10.10.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.255 area 0
```

**Chính sách tường lửa chính** (rút gọn, theo thứ tự ưu tiên):

| # | Nguồn | Đích | Dịch vụ | Hành động |
|---|---|---|---|---|
| 1 | Management | Any | Any | Cho phép |
| 2 | Any | Management | Any | **Chặn** |
| 3 | Internet | DMZ (VIP) | HTTPS 443 | Cho phép + IPS |
| 4 | DMZ (LMS front-end) | Server (LMS DB) | Cổng CSDL | Cho phép |
| 5 | DMZ | Inside, Server, Research | Any | **Chặn** |
| 6 | Staff (VLAN 20, 21, 50, VPN pool, HN-Staff) | Server (Hệ thống quản lý, LMS) | HTTPS, dịch vụ AD | Cho phép |
| 7 | Student (VLAN 31–33, 40, 60, HN-60) | Server – hệ thống quản lý | Any | **Chặn** |
| 8 | Student | LMS (qua front-end), Research (nhóm được cấp) | HTTPS, RDP/SSH | Cho phép |
| 9 | Mọi VLAN người dùng | Server (AD/DNS/DHCP/RADIUS) | DNS, DHCP, Kerberos, LDAP | Cho phép |
| 10 | HN-EXAM (VLAN 30, 31) | HN-EXAM-SRV | HTTPS (theo lịch) | Cho phép |
| 11 | HN-EXAM | Any | Any | **Chặn** |
| 12 | Inside | Internet | Web, ứng dụng phổ biến | Cho phép + lọc web, chống mã độc |
| 13 | Any | Any | Any | **Chặn** (mặc định) |

---

## 3.2 Mô hình địa chỉ IP

### 3.2.1 Nguyên tắc

- Dùng dải riêng theo RFC 1918 [11]:
  - Trụ sở: **10.10.0.0/16**.
  - Chi nhánh: **10.20.0.0/16**.
  - VPN truy cập từ xa: **10.30.0.0/24**.
  - Liên kết hạ tầng: **10.255.0.0/16**.
- Mạng khách dùng dải **172.16.0.0/12**, tách hẳn khỏi 10.0.0.0/8, để chính sách chặn dễ kiểm tra.
- Số hiệu VLAN trùng với octet thứ ba (VLAN 20 → 10.10.20.0) khi có thể, để dễ nhớ và dễ xử lý sự cố.
- Kích thước subnet = số thiết bị × 1,2 (dự phòng 20%), làm tròn lên subnet gần nhất.
- Trong mỗi subnet:

| Địa chỉ | Dùng cho |
|---|---|
| .1 | Gateway ảo HSRP (hoặc gateway tường lửa) |
| .2, .3 | IP thật của hai switch L3 |
| .4 – .20 | Thiết bị tĩnh (máy in, máy chủ) |
| Còn lại | DHCP |

- Địa chỉ công cộng trong báo cáo dùng dải minh họa theo RFC 5737 [12]; khi triển khai sẽ thay bằng dải do ISP cấp.

### 3.2.2 Bảng địa chỉ trụ sở TP. HCM (10.10.0.0/16)

| VLAN | Tên | Subnet | Gateway | Số host tối đa | Nhu cầu (×1,2) | Gateway đặt tại |
|---|---|---|---|---|---|---|
| 10 | MGMT-NET (switch tòa A, WLC) | 10.10.10.0/24 | 10.10.10.1 | 254 | ~30 | Core HSRP |
| 11 | AP-MGMT-A (AP tòa A, WLC) | 10.10.11.0/24 | 10.10.11.1 | 254 | ~30 | Core HSRP |
| 20 | STAFF-A (văn phòng tòa A) | 10.10.20.0/24 | 10.10.20.1 | 254 | 160 | Core HSRP |
| 12 | AP-MGMT-B (AP tòa B) | 10.10.12.0/24 | 10.10.12.1 | 254 | 120 | Dist-B HSRP |
| 13 | MGMT-B (switch tầng tòa B) | 10.10.13.0/24 | 10.10.13.1 | 254 | ~40 | Dist-B HSRP |
| 21 | STAFF-B (PC GV, trình chiếu tòa B) | 10.10.21.0/24 | 10.10.21.1 | 254 | 156 | Dist-B HSRP |
| 31 | LAB-F7 | 10.10.32.0/23 | 10.10.32.1 | 510 | 404 | Dist-B HSRP |
| 32 | LAB-F8 | 10.10.34.0/23 | 10.10.34.1 | 510 | 404 | Dist-B HSRP |
| 33 | LAB-F9 | 10.10.36.0/23 | 10.10.36.1 | 510 | 404 | Dist-B HSRP |
| 40 | LIBRARY (PC tra cứu, máy in) | 10.10.40.0/24 | 10.10.40.1 | 254 | 50 | Dist-B HSRP |
| 50 | WIFI-STAFF | 10.10.56.0/22 | 10.10.56.1 | 1.022 | ~1.000 | Core HSRP |
| 60 | WIFI-STUDENT | 10.10.64.0/20 | 10.10.64.1 | 4.094 | ~2.900 | Core HSRP |
| 90 | GUEST (không SVI nội bộ) | 172.16.0.0/22 | 172.16.0.1 | 1.022 | 480 | **GFW-HQ** |
| 100 | SRV-CORE (AD, DNS, DHCP, RADIUS) | 10.10.100.0/24 | 10.10.100.1 | 254 | ~20 | FW |
| 110 | SRV-APP (LMS, hệ thống quản lý) | 10.10.110.0/24 | 10.10.110.1 | 254 | ~30 | FW |
| 120 | RESEARCH-VM | 10.10.120.0/23 | 10.10.120.1 | 510 | 120 | FW |
| 130 | STORAGE (iSCSI) | 10.10.130.0/24 | — (không định tuyến) | 254 | ~20 | — |
| 140 | CLUSTER (di trú VM, heartbeat) | 10.10.140.0/24 | — (không định tuyến) | 254 | ~20 | — |
| 150 | BACKUP | 10.10.150.0/24 | 10.10.150.1 | 254 | ~5 | FW |
| 160 | MGMT-SRV (NMS, syslog, jump host, iDRAC) | 10.10.160.0/24 | 10.10.160.1 | 254 | ~40 | FW |
| 200 | DMZ | 10.10.200.0/24 | 10.10.200.1 | 254 | ~10 | FW |
| 998 | NATIVE (không dùng) | — | — | — | — | — |
| 999 | BLACKHOLE (cổng không dùng) | — | — | — | — | — |

Ghi chú:
- Liên kết core ↔ DIST-B là liên kết định tuyến (L3), nên VLAN quản trị switch và VLAN AP của tòa B (VLAN 12, 13) có gateway riêng trên DIST-B. AP tòa B tìm WLC qua DHCP option 43.
- VLAN 60 có kích thước /20 vì một VLAN Wi-Fi lớn giúp client roaming giữa các tòa mà không đổi IP. Broadcast được kiểm soát bằng proxy ARP và multicast-to-unicast trên WLC. Thời gian thuê DHCP cho Wi-Fi đặt 4 giờ để thu hồi địa chỉ nhanh.
- Dải 10.10.48.0/22, 10.10.80.0 – 10.10.99.255 và 10.10.170.0 – 10.10.199.255 được để trống cho mở rộng.

**Địa chỉ tĩnh quan trọng**

| Thiết bị / Dịch vụ | Địa chỉ |
|---|---|
| CORE-HQ-01 / 02 (SVI VLAN 10) | 10.10.10.2 / 10.10.10.3 |
| DIST-B-01 / 02 | 10.10.10.4 / 10.10.10.5 |
| WLC (management, SSO) | 10.10.10.10 (redundancy: .11, .12) |
| AD-DNS-01 / 02 | 10.10.100.11 / 10.10.100.12 |
| DHCP-01 / 02 | 10.10.100.21 / 10.10.100.22 |
| RADIUS-01 / 02 | 10.10.100.31 / 10.10.100.32 |
| LMS-APP-01 / 02, LMS-DB-01 / 02 | 10.10.110.11 – .12, 10.10.110.21 – .22 |
| QL-APP-01 / 02, QL-DB-01 / 02 | 10.10.110.31 – .32, 10.10.110.41 – .42 |
| WEB-01 / 02, LMS-FE-01 / 02 (DMZ) | 10.10.200.11 – .12, 10.10.200.21 – .22 |
| NMS, Syslog, Jump host | 10.10.160.11, .12, .13 |

### 3.2.3 Bảng địa chỉ chi nhánh Hà Nội (10.20.0.0/16)

| VLAN | Tên | Subnet | Gateway | Số host tối đa | Nhu cầu (×1,2) | Gateway đặt tại |
|---|---|---|---|---|---|---|
| 10 | MGMT-NET | 10.20.10.0/24 | 10.20.10.1 | 254 | ~30 | Core-HN HSRP |
| 11 | AP-MGMT | 10.20.11.0/24 | 10.20.11.1 | 254 | 21 | Core-HN HSRP |
| 20 | STAFF (văn phòng, PC GV, giám thị) | 10.20.20.0/24 | 10.20.20.1 | 254 | ~50 | Core-HN HSRP |
| 30 | EXAM-F2 | 10.20.30.0/24 | 10.20.30.1 | 254 | 192 | FW-HN |
| 31 | EXAM-F3 | 10.20.31.0/24 | 10.20.31.1 | 254 | 192 | FW-HN |
| 50 | WIFI-STAFF | 10.20.50.0/24 | 10.20.50.1 | 254 | ~100 | Core-HN HSRP |
| 60 | WIFI-STUDENT | 10.20.52.0/22 | 10.20.52.1 | 1.022 | ~600 | Core-HN HSRP |
| 90 | GUEST (không SVI nội bộ) | 172.17.0.0/24 | 172.17.0.1 | 254 | 120 | **GFW-HN** |
| 100 | SRV-LOCAL (RODC, DNS, DHCP, RADIUS) | 10.20.100.0/24 | 10.20.100.1 | 254 | ~10 | FW-HN |
| 110 | EXAM-SRV | 10.20.110.0/24 | 10.20.110.1 | 254 | ~10 | FW-HN |
| 150 | BACKUP-NAS (bản sao offsite) | 10.20.150.0/24 | 10.20.150.1 | 254 | ~5 | FW-HN |

### 3.2.4 Liên kết hạ tầng, VPN và địa chỉ công cộng

| Mục đích | Dải |
|---|---|
| Loopback (router-id OSPF) | 10.255.255.0/24: Core-HQ-01 .1, Core-HQ-02 .2, Dist-B-01 .3, Dist-B-02 .4, FW-HQ .5, Core-HN-01 .11, Core-HN-02 .12, FW-HN .13 |
| Liên kết điểm–điểm L3 (/30) | 10.255.0.0/24, ví dụ: Core-01 ↔ Dist-01 10.255.0.0/30, Core-01 ↔ Dist-02 10.255.0.4/30, Core-02 ↔ Dist-01 10.255.0.8/30, Core-02 ↔ Dist-02 10.255.0.12/30, Core-01 ↔ FW 10.255.0.16/30, Core-02 ↔ FW 10.255.0.20/30 |
| Tunnel IPsec site-to-site | Tunnel 1 (ISP1) 10.255.1.0/30; Tunnel 2 (ISP2) 10.255.1.4/30 |
| Pool VPN truy cập từ xa | 10.30.0.0/24 (254 địa chỉ ≥ 180 phiên) |

**Địa chỉ công cộng** (minh họa theo RFC 5737)

| Địa điểm | Kênh | Khối | Phân bổ |
|---|---|---|---|
| Trụ sở | ISP1 | 203.0.113.0/29 | .1 gateway ISP; .2 FW; .3 VIP Web; .4 VIP LMS; .5 VPN gateway; .6 dự phòng |
| Trụ sở | ISP2 | 198.51.100.0/29 | Phân bổ tương tự, làm dự phòng |
| Trụ sở | ISP3 (khách) | IP động của FTTH | Chỉ PAT |
| Chi nhánh | ISP1, ISP2 | 1 IP tĩnh mỗi ISP | Đầu tunnel IPsec |
| Chi nhánh | Khách | IP động | Chỉ PAT |

---

## 3.3 Thiết kế sơ đồ vật lý

### 3.3.1 Sơ đồ vật lý

![Hình 3.2 – Sơ đồ vật lý](images/05_so_do_vat_ly.png)

*Hình 3.2 – Bố trí tòa nhà, phòng kỹ thuật và tuyến cáp (trang 5 của `SoDo_Topology.drawio`).*


**a) Trụ sở – sơ đồ đi dây giữa các tòa và các tầng**

```mermaid
flowchart LR
  subgraph A[Tòa A]
    direction TB
    A4[IDF-A4: 2x 48P stack] 
    A3[IDF-A3: 2x 48P stack]
    A2[IDF-A2: 2x 48P stack]
    subgraph A1[Tầng 1 - Data Center: 4 tủ rack 42U]
      R1[Rack 1 - Biên: FW-HQ-01/02, GFW-HQ, ODF ISP]
      R2[Rack 2 - Lõi: CORE-HQ-01/02, WLC-01/02, ODF trục]
      R3[Rack 3 - Máy chủ: DC-SW-01/02, 4 host Research, 3 host Dịch vụ, 2 host DMZ]
      R4[Rack 4 - Lưu trữ: ME5084, ME5024, Backup server; 1x 24P cho tầng 1]
    end
  end
  subgraph B[Tòa B]
    direction TB
    B10[IDF-B10: 2x 48P]
    B79[IDF-B7..B9: mỗi tầng 8x 48T + 1x 48P, 2 stack]
    B16[IDF-B1..B6: mỗi tầng 1x 48P]
    BMDF[MDF-B tầng 1: DIST-B-01/02]
  end
  A2 & A3 & A4 -- "2x OM4 10G mỗi tầng" --> R2
  B16 & B79 & B10 -- "2x OM4 10G mỗi stack" --> BMDF
  BMDF -- "2x OS2 100G, 2 tuyến cáp khác nhau" --> R2
```

**Mô tả đi dây**
- **Cáp ngang:** Cat6A từ IDF mỗi tầng tới ổ cắm, tối đa 90 m [1]. Mỗi phòng học có 2 ổ (PC GV, trình chiếu) + 1 ổ trên trần cho AP. Mỗi phòng thực hành có 41 ổ + ổ AP.
- **Trục đứng trong tòa:** mỗi IDF có 2 sợi quang OM4 (2 cặp) đi theo 2 đường ống khác nhau tới MDF (tòa B) hoặc DC (tòa A).
- **Giữa hai tòa:** 2 tuyến cáp quang OS2 (12 sợi mỗi tuyến) đi theo 2 đường ngầm khác nhau. Mỗi switch phân phối nối với mỗi core bằng 1 link 100 Gbps; một tuyến cáp bị đứt thì vẫn còn tuyến kia.
- **Cấp nguồn:** AP được cấp nguồn PoE+ từ switch 48P (802.3at, 30 W/cổng).
- **Khối biên:** đường ISP1 và ISP2 đi vào DC qua 2 hướng khác nhau của tòa nhà (yêu cầu ISP kéo theo 2 tuyến khác nhau) để tránh đứt cáp chung.

**b) Trụ sở – sơ đồ kết nối DC**

```mermaid
flowchart TB
  ISP1((ISP1)) --- FW1[FW-HQ-01]
  ISP1 --- FW2[FW-HQ-02]
  ISP2((ISP2)) --- FW1
  ISP2 --- FW2
  FW1 <-- HA link --> FW2
  FW1 -- 2x10G --- C1[CORE-HQ-01]
  FW2 -- 2x10G --- C2[CORE-HQ-02]
  C1 <-- 2x100G LACP --> C2
  C1 -- 2x25G --- D1[DC-SW-01]
  C2 -- 2x25G --- D2[DC-SW-02]
  D1 <-- 2x100G --> D2
  C1 -- 10G --- W1[WLC-01]
  C2 -- 10G --- W2[WLC-02]
  W1 <-- RP port SSO --> W2
  D1 & D2 -- 2x25G mỗi host --- H[9 host Proxmox + Backup]
  D1 & D2 -- 4x25G iSCSI --- S[ME5084 / ME5024<br/>2 controller]
  ISP3((ISP3 FTTH)) --- G[GFW-HQ]
  G -- 1G VLAN 90 --- C1
```

Ghi chú: link từ GFW-HQ tới core chỉ mang VLAN 90 ở lớp 2 (core không có SVI cho VLAN 90), để WLC chuyển lưu lượng khách tới GFW.

**c) Chi nhánh Hà Nội**

```mermaid
flowchart TB
  I1((ISP1 500M)) --- F1[FW-HN-01]
  I2((ISP2 500M)) --- F2[FW-HN-02]
  I1 --- F2
  I2 --- F1
  F1 <-- HA --> F2
  F1 -- 10G --- K1[CORE-HN-01]
  F2 -- 10G --- K2[CORE-HN-02]
  K1 <-- 2x10G LACP --> K2
  K1 & K2 --- SV[2 máy chủ R660xs<br/>RODC, RADIUS, máy chủ thi]
  K1 & K2 --- NAS[NAS sao lưu offsite]
  K1 & K2 -- 2x10G --- T1[Tầng 1: 1x 48P]
  K1 & K2 -- 2x10G --- T2[Tầng 2: stack 4x 48T + 1x 48P - phòng thi]
  K1 & K2 -- 2x10G --- T3[Tầng 3: stack 4x 48T + 1x 48P - phòng thi]
  K1 & K2 -- 2x10G --- T4[Tầng 4: 1x 24P]
  K1 & K2 -- 2x10G --- T5[Tầng 5: 1x 24P]
  I3((FTTH khách 300M)) --- GH[GFW-HN] --- K1
```

Phòng máy chủ chi nhánh đặt ở tầng 1, gồm 2 tủ rack 42U; mỗi tầng 2–5 có 1 tủ IDF treo tường.

### 3.3.2 Các thiết bị dùng trong hệ thống

Lựa chọn hãng:
- **Cisco** cho switch và Wi-Fi: hỗ trợ đầy đủ HSRP, StackWise và WLC HA SSO, đồng thời trùng với môi trường mô phỏng Packet Tracer.
- **Fortinet** cho tường lửa: NGFW có SD-WAN, VPN và năng lực IPS cao trong tầm giá.
- **Dell** cho máy chủ và lưu trữ.

**a) Thiết bị mạng – trụ sở**

| Vai trò | Thiết bị | SL | Thông số chính | Lý do chọn |
|---|---|---|---|---|
| Tường lửa biên | Fortinet FortiGate 600F | 2 | 16 × 1G, 8 × 25G SFP28; FW 139 Gbps; Threat Protection ~10,5 Gbps; IPsec VPN ~55 Gbps [13] | Đủ cho 2 × 2 Gbps Internet + lưu lượng vào DC qua tường lửa; HA, SD-WAN |
| Tường lửa khách | FortiGate 100F | 1 | FW 20 Gbps, captive portal | Mạng khách 1 Gbps |
| Lõi | Cisco Catalyst C9500-48Y4C | 2 | 48 × 25G SFP28, 4 × 100G QSFP28 | Đủ cổng cho uplink tầng, DC, FW, WLC; L3 đầy đủ |
| Phân phối tòa B | Cisco Catalyst C9500-24Y4C | 2 | 24 × 25G, 4 × 100G | 13 stack × 2 uplink, 100G lên core |
| Switch DC | Cisco Nexus 93180YC-FX3 | 2 | 48 × 25G, 6 × 100G | Máy chủ 25G, độ trễ thấp |
| Truy cập PoE | Cisco Catalyst C9200L-48P-4X | 17 | 48 × 1G PoE+, 4 × 10G uplink, stack | AP, PC, trình chiếu |
| Truy cập không PoE | Cisco Catalyst C9200L-48T-4X | 24 | 48 × 1G, 4 × 10G | Phòng thực hành |
| Truy cập nhỏ | Cisco Catalyst C9200L-24P-4X | 1 | 24 × 1G PoE+ | Tầng 1 tòa A |
| Bộ stack | C9200L-STACK-KIT | 35 | — | Ghép stack tầng |
| WLC | Cisco Catalyst 9800-40 | 2 | Tối đa 2.000 AP, 32.000 client, 40 Gbps, HA SSO [14] | 135 AP, ~5.000 client, dư cho mở rộng |
| AP | Cisco Catalyst CW9162I (Wi-Fi 6E) | 118 | 2×2 3 băng tần 2,4/5/6 GHz, uplink 2,5G mGig | Mật độ cao, băng tần 6 GHz giảm nhiễu |
| License AP | Cisco DNA Essentials 3 năm | 118 | — | Bắt buộc cho AP |
| Module, cáp | SFP+ 10G SR, QSFP28 100G LR4/SR4, cáp DAC 25G | — | — | Uplink, liên kết DC |
| Tủ rack | Tủ 42U (DC) / 15–20U (IDF) | 4 / 14 | PDU, quản lý cáp | — |

**b) Máy chủ và lưu trữ – trụ sở**

| Vai trò | Thiết bị | SL | Cấu hình | Ghi chú |
|---|---|---|---|---|
| Cụm nghiên cứu | Dell PowerEdge R760 | 4 | 2 × Intel Xeon Gold 6430 (32 lõi), 768 GB RAM, 2 × SSD boot, 2 × 25G dual-port | 3 host đáp ứng 400 vCPU/1.920 GB RAM (mục 2.3.6) + 1 dự phòng N+1 |
| Cụm dịch vụ | Dell PowerEdge R660 | 3 | 2 × Xeon Silver 4416+ (20 lõi), 384 GB RAM | ~30 VM dịch vụ, N+1 |
| Máy chủ DMZ | Dell PowerEdge R660xs | 2 | 1 × Xeon 16 lõi, 128 GB RAM | Tách vật lý DMZ khỏi cụm nội bộ |
| Lưu trữ nghiên cứu | Dell PowerVault ME5084 (2 controller) | 1 | 24 × 20 TB NL-SAS (480 TB thô, ~360 TB khả dụng với ADAPT), mở rộng tới 84 ổ | Đáp ứng năm 0–1; thêm ~12 ổ vào năm 2–3 là đạt ≥ 550 TB khả dụng mà không phải thay thiết bị (mục 2.3.5) [15] |
| Lưu trữ VM dịch vụ | Dell PowerVault ME5024 (2 controller) | 1 | 12 × 3,84 TB SSD (~35 TB khả dụng) | Hiệu năng cao cho CSDL, VM |
| Sao lưu | Dell PowerEdge R760xd2 | 1 | 12 × 20 TB, Veeam Backup & Replication | Bản sao thứ 2 (tại chỗ); bản thứ 3 đồng bộ ra NAS chi nhánh |

Phần mềm:
- Ảo hóa: **Proxmox VE** (mã nguồn mở, mua subscription hỗ trợ) [16]. Lựa chọn này giảm chi phí license đáng kể so với VMware, vẫn có HA cụm và di trú VM trực tiếp.
- Windows Server Datacenter (giấy phép giáo dục) cho AD, DNS, DHCP, NPS.
- Veeam cho sao lưu.

**c) Chi nhánh Hà Nội**

| Vai trò | Thiết bị | SL | Ghi chú |
|---|---|---|---|
| Tường lửa | FortiGate 200F | 2 | HA, SD-WAN, IPsec; Threat Protection ~3 Gbps, đủ cho 2 × 500 Mbps |
| Tường lửa khách | FortiGate 60F | 1 | Captive portal |
| Lõi | Cisco Catalyst C9300-24T + module C9300-NM-8X | 2 | L3, HSRP, 8 × 10G downlink |
| Truy cập PoE | C9200L-48P-4X | 3 | Tầng 1; 1 switch PoE trong mỗi stack phòng thi |
| Truy cập không PoE | C9200L-48T-4X | 8 | Phòng thi (4 switch/tầng) |
| Truy cập nhỏ | C9200L-24P-4X | 2 | Tầng 4, 5 |
| Bộ stack | C9200L-STACK-KIT | 10 | 2 stack × 5 switch |
| AP | CW9162I | 17 | FlexConnect, quản lý bởi WLC trụ sở |
| Máy chủ | Dell PowerEdge R660xs (16 lõi, 128 GB, 4 × 1,92 TB SSD) | 2 | Cụm 2 node: RODC, DNS, DHCP, RADIUS, máy chủ thi (active/standby) |
| NAS sao lưu offsite | Synology RS2423RP+ + 12 × 16 TB | 1 | Bản sao thứ 3 của dữ liệu quan trọng trụ sở |
| Tủ rack | 42U / IDF | 2 / 4 | — |

**d) Tổng hợp số lượng điểm mạng**

| Hạng mục | Trụ sở | Chi nhánh |
|---|---|---|
| Cổng truy cập (switch) | 17 × 48P + 24 × 48T + 1 × 24P = **1.968 cổng** | 3 × 48P + 8 × 48T + 2 × 24P = **576 cổng** |
| Nhu cầu (mục 2.1.2, đã gồm dự phòng 20%) | ~1.700 | ~470 |
| Điểm cáp Cat6A cần thi công | ~1.430 | ~400 |
| AP | 118 | 17 |

### 3.3.3 Các dịch vụ cần thuê

| # | Dịch vụ | Địa điểm | Thông số | Mục đích |
|---|---|---|---|---|
| 1 | Kênh thuê riêng Internet (leased line) – ISP1 (ví dụ Viettel) | Trụ sở | 2 Gbps trong nước, cam kết quốc tế, SLA ≥ 99,5%, khối IP tĩnh /29 | Internet chính, DMZ, VPN |
| 2 | Kênh thuê riêng Internet – ISP2 (ví dụ VNPT hoặc FPT) | Trụ sở | 2 Gbps, /29, **đi tuyến cáp vật lý khác ISP1** | Dự phòng, cân bằng tải |
| 3 | FTTH doanh nghiệp – ISP3 | Trụ sở | 1 Gbps | Internet riêng cho Wi-Fi khách |
| 4 | Kênh thuê riêng Internet – ISP1 | Chi nhánh | 500 Mbps, 1 IP tĩnh | Internet, tunnel site-to-site chính |
| 5 | Kênh thuê riêng Internet – ISP2 | Chi nhánh | 500 Mbps, 1 IP tĩnh | Dự phòng, tunnel phụ |
| 6 | FTTH doanh nghiệp | Chi nhánh | 300 Mbps | Wi-Fi khách |
| 7 | Tên miền .edu.vn, chứng chỉ SSL wildcard | — | 1 tên miền, 1 chứng chỉ | Website, LMS, VPN |
| 8 | Email đám mây giáo dục (Microsoft 365 A1 / Google Workspace for Education Fundamentals) | — | ~12.600 tài khoản | Email, không đặt tại DC |
| 9 | Subscription phần mềm: Proxmox VE, Veeam, FortiGuard (UTP), Cisco DNA/Smart Net | — | Hằng năm | Cập nhật, hỗ trợ kỹ thuật |

Không thuê kênh WAN riêng (MPLS) giữa hai địa điểm. Lý do: lưu lượng liên chi nhánh chỉ khoảng 100 Mbps (mục 2.4.4), nên VPN IPsec qua 2 ISP đáp ứng đủ yêu cầu và tiết kiệm chi phí đáng kể.

---

## Tài liệu tham khảo bổ sung (tiếp theo danh sách mục 1–2)

[8] *IEEE Standard for Local and Metropolitan Area Networks—Bridges and Bridged Networks*, IEEE Std 802.1Q-2022, 2022.

[9] J. Moy, "OSPF Version 2," RFC 2328, Apr. 1998.

[10] S. Kent and K. Seo, "Security Architecture for the Internet Protocol," RFC 4301, Dec. 2005.

[11] Y. Rekhter, B. Moskowitz, D. Karrenberg, G. J. de Groot, and E. Lear, "Address Allocation for Private Internets," RFC 1918, Feb. 1996.

[12] J. Arkko, M. Cotton, and L. Vegoda, "IPv4 Address Blocks Reserved for Documentation," RFC 5737, Jan. 2010.

[13] Fortinet, "FortiGate 600F Series data sheet," Fortinet, Sunnyvale, CA, USA. [Online]. Available: https://www.fortinet.com

[14] Cisco Systems, "Cisco Catalyst 9800-40 Wireless Controller data sheet," Cisco, San Jose, CA, USA. [Online]. Available: https://www.cisco.com

[15] Dell Technologies, "Dell PowerVault ME5 Series specification sheet," Dell, Round Rock, TX, USA. [Online]. Available: https://www.dell.com

[16] Proxmox Server Solutions, "Proxmox VE administration guide," Proxmox, Vienna, Austria. [Online]. Available: https://pve.proxmox.com
