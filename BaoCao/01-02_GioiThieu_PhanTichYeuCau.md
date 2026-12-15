# 1. GIỚI THIỆU TỔNG QUAN

## 1.1 Mục đích của báo cáo

Báo cáo này trình bày đề xuất thiết kế hạ tầng mạng mới hoàn toàn cho Trường Đại học Y, bao gồm trụ sở chính tại TP. Hồ Chí Minh và chi nhánh tại Hà Nội. Trong vai trò đội tư vấn, nhóm phân tích yêu cầu của nhà trường, đưa ra các giả định và cơ sở tính toán, sau đó đề xuất mô hình mạng logic, quy hoạch địa chỉ IP, sơ đồ vật lý, danh mục thiết bị, dịch vụ cần thuê và dự toán chi phí. Cuối cùng, thiết kế được đối chiếu lại với từng mục tiêu để đánh giá mức độ đáp ứng, đồng thời được hiện thực thu gọn trên Cisco Packet Tracer để chứng minh các chức năng chính.

## 1.2 Tổng quan đề án

Trường Đại học Y có khoảng 12.000 sinh viên và 600 giảng viên, nhân viên, hoạt động tại hai địa điểm:

- **Trụ sở chính (TP. HCM)** gồm hai tòa nhà:
  - Tòa A (4 tầng): tầng 1 đặt trung tâm dữ liệu (Data Center – DC); tầng 2–4 là khu văn phòng các phòng ban với 120 máy tính bàn.
  - Tòa B (10 tầng): tầng 1–6 là phòng học (10 phòng/tầng, 60 chỗ/phòng); tầng 7–9 là phòng thực hành (8 phòng/tầng, 40 máy/phòng); tầng 10 là thư viện.
- **Chi nhánh Hà Nội** phục vụ đào tạo từ xa và tổ chức thi: tầng 1 là văn phòng (20 máy tính bàn); tầng 2–3 là phòng máy thi (4 phòng/tầng, 40 chỗ/phòng); tầng 4–5 là phòng học (4 phòng/tầng, 50 chỗ/phòng).

## 1.3 Yêu cầu chính của đề án

1. Wi-Fi phục vụ ổn định tối đa **4.000 thiết bị xác thực đồng thời** vào giờ cao điểm, kể cả trong các buổi thi trực tuyến.
2. Các dịch vụ, hệ thống học tập và quản lý đạt **mức sẵn sàng cao**; dịch vụ đặt tại DC đạt tối thiểu **99,9%/năm**.
3. **Mạng khách** (Wi-Fi công cộng, tối đa 500 thiết bị) tách hoàn toàn khỏi mạng nội bộ và dùng **đường Internet riêng**.
4. Hệ thống quản lý, quản trị **không mở ra Internet**; chỉ các dịch vụ công khai được truy cập từ Internet thông qua **vùng DMZ**.
5. Có **hạ tầng máy ảo và lưu trữ** cho nghiên cứu (khoảng 100 máy ảo, lưu trữ khả dụng tối thiểu 200 TB, tăng 30%/năm trong 3 năm).
6. Hỗ trợ **VPN truy cập từ xa** cho tối đa 150 giảng viên, nhân viên đồng thời; chi nhánh kết nối về trụ sở bằng **VPN site-to-site**.
7. Phân tích và quyết định dịch vụ nào cần đặt tại chi nhánh, đảm bảo phòng thi vẫn hoạt động khi mất kết nối với trụ sở.

Ngoài ra, thiết kế cần thể hiện rõ: phân đoạn mạng bằng VLAN, dự phòng gateway (HSRP), thiết kế phân lớp cho tòa nhà nhiều tầng, dự phòng đường truyền và phân hoạch lưu lượng ra Internet.

## 1.4 Phạm vi

- **Trong phạm vi:** mạng LAN có dây và không dây tại hai địa điểm, kết nối WAN/Internet, an ninh mạng (tường lửa, DMZ, VPN, xác thực), hạ tầng máy chủ, ảo hóa và lưu trữ tại DC, máy chủ tại chi nhánh, dự toán chi phí.
- **Ngoài phạm vi** (theo đề bài, nhà trường tự đảm bảo): điện, điều hòa, mặt bằng. Hệ thống camera giám sát, điện thoại IP và phần mềm ứng dụng (LMS, phần mềm quản lý) không thuộc phạm vi thiết kế, nhưng hạ tầng được chừa dư cổng và địa chỉ để mở rộng sau.

---

# 2. PHÂN TÍCH YÊU CẦU

## 2.1 Yêu cầu người dùng

### 2.1.1 Các nhóm người dùng

| Nhóm | Quy mô | Thiết bị sử dụng | Nhu cầu truy cập |
|---|---|---|---|
| Ban giám hiệu, nhân viên phòng ban | ~200 người (trong 600 GV/NV) | PC văn phòng, laptop, điện thoại | Hệ thống quản lý (đào tạo, nhân sự, tài chính), LMS, email, Internet |
| Giảng viên | ~400 người | PC tại phòng học, laptop, điện thoại | LMS, hệ thống quản lý điểm, tài nguyên nghiên cứu (VM, lưu trữ), Internet |
| Sinh viên | ~12.000 người | Laptop, điện thoại, PC phòng thực hành, PC phòng thi | LMS, thư viện số, Internet; **không** được truy cập hệ thống quản lý, quản trị |
| Nhà nghiên cứu (GV, học viên) | ~100 máy ảo | Truy cập VM từ mạng nội bộ hoặc qua VPN | Máy ảo, lưu trữ nghiên cứu |
| Thí sinh tại phòng thi Hà Nội | 320 máy | PC phòng thi | **Chỉ** tài nguyên của đợt thi được cho phép |
| Khách | Tối đa 500 thiết bị | Điện thoại, laptop | Chỉ Internet, qua đường truyền riêng |
| Người làm việc từ xa | Tối đa 150 đồng thời | Laptop | Hệ thống nội bộ qua VPN |
| Quản trị viên mạng | ~5 người | PC quản trị | Toàn quyền quản trị thiết bị, chỉ từ vùng quản trị |
| Người dùng Internet | Không xác định | — | Chỉ các dịch vụ công khai trong DMZ (website, cổng tuyển sinh, LMS bản công khai) |

### 2.1.2 Thống kê thiết bị đầu cuối có dây

**Trụ sở chính – Tòa A**

| Tầng | Khu vực | PC | Máy in | AP | Tổng cổng (+20% dự phòng) |
|---|---|---|---|---|---|
| 1 | Trung tâm dữ liệu, sảnh, phòng quản trị | 5 (quản trị) | 1 | 2 | 10 |
| 2 | Văn phòng | 40 | 4 | 6 | 60 |
| 3 | Văn phòng | 40 | 4 | 6 | 60 |
| 4 | Văn phòng, Ban giám hiệu | 40 | 4 | 6 | 60 |

**Trụ sở chính – Tòa B**

| Tầng | Khu vực | PC | Thiết bị trình chiếu (có mạng) | AP | Tổng cổng (+20% dự phòng) |
|---|---|---|---|---|---|
| 1–6 (mỗi tầng) | 10 phòng học | 10 (PC giảng viên) | 10 | 12 | 39 |
| 7–9 (mỗi tầng) | 8 phòng thực hành | 320 + 8 (PC giảng viên) | 8 | 6 | 410 |
| 10 | Thư viện | 40 (tra cứu) | 2 máy in | 8 | 60 |

**Chi nhánh Hà Nội**

| Tầng | Khu vực | PC | Khác | AP | Tổng cổng (+20% dự phòng) |
|---|---|---|---|---|---|
| 1 | Văn phòng, phòng máy chủ | 20 | 2 máy in, máy chủ | 3 | 35 |
| 2 | 4 phòng thi | 160 + 4 (giám thị) | — | 2 | 200 |
| 3 | 4 phòng thi | 160 + 4 (giám thị) | — | 2 | 200 |
| 4 | 4 phòng học | 4 (PC giảng viên) | 4 | 5 | 16 |
| 5 | 4 phòng học | 4 (PC giảng viên) | 4 | 5 | 16 |

Tổng hợp: trụ sở có khoảng **1.300 PC** (120 văn phòng, 984 phòng thực hành, 60 phòng học, 40 thư viện, 5 quản trị và các máy phụ trợ); chi nhánh có khoảng **356 PC**.

## 2.2 Yêu cầu dịch vụ

### 2.2.1 Danh mục dịch vụ và vùng đặt

| Dịch vụ | Vị trí | Ai được truy cập | Mức sẵn sàng |
|---|---|---|---|
| Website trường, cổng tuyển sinh | DMZ (trụ sở) | Internet, mọi vùng nội bộ | Cao (99,9%) |
| LMS (hệ thống học tập, thi trực tuyến) | Front-end ở DMZ, CSDL ở vùng máy chủ nội bộ | Sinh viên, GV; từ Internet qua DMZ | Cao (99,9%) |
| Email | Dịch vụ đám mây (Microsoft 365 hoặc Google Workspace for Education) | Mọi người dùng | Do nhà cung cấp đảm bảo |
| Hệ thống quản lý (đào tạo, nhân sự, tài chính) | Vùng máy chủ nội bộ | **Chỉ** nhân viên, GV (bao gồm qua VPN và site-to-site) | Cao (99,9%) |
| Xác thực (AD, RADIUS/NPS), DNS, DHCP, NTP | Vùng máy chủ nội bộ | Mọi thiết bị nội bộ (ở mức giao thức) | Rất cao (là phụ thuộc của mọi dịch vụ) |
| Hạ tầng ảo hóa nghiên cứu (~100 VM) | Vùng nghiên cứu tại DC | GV, nhà nghiên cứu; sinh viên được cấp quyền | Cao (99,9%) |
| Lưu trữ nghiên cứu (≥ 200 TB) | Vùng lưu trữ tại DC | Qua VM và dịch vụ chia sẻ file | Cao (99,9%) |
| Sao lưu | Vùng lưu trữ, có bản sao ngoài DC | Chỉ hệ thống sao lưu | — |
| Quản trị (giám sát, syslog, quản lý thiết bị, Wi-Fi controller) | Vùng quản trị | **Chỉ** quản trị viên | Cao |
| VPN truy cập từ xa | Tường lửa biên trụ sở | GV, NV (150 đồng thời) | Cao |
| Máy chủ thi cục bộ, xác thực dự phòng | Chi nhánh Hà Nội (xem 2.4) | Phòng thi, người dùng chi nhánh | Phải chạy được khi mất WAN |

### 2.2.2 Ma trận truy cập giữa các vùng

Ký hiệu: ✔ được phép; ✖ cấm; (h) chỉ một số cổng hoặc dịch vụ cụ thể.

| Nguồn \ Đích | Internet | DMZ | Máy chủ quản lý | Máy chủ học tập (LMS CSDL) | Nghiên cứu (VM, lưu trữ) | Quản trị | Phòng thi HN |
|---|---|---|---|---|---|---|---|
| Nhân viên, GV (có dây, Wi-Fi, VPN) | ✔ | ✔ | ✔ | (h) | ✔ | ✖ | ✖ |
| Sinh viên (Wi-Fi, phòng thực hành) | ✔ | ✔ | ✖ | (h) qua front-end | (h) nếu được cấp quyền | ✖ | ✖ |
| Phòng thi Hà Nội | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ | Chỉ máy chủ thi cục bộ |
| Khách (Wi-Fi công cộng) | ✔ (đường riêng) | ✖ (chỉ truy cập địa chỉ công khai qua Internet) | ✖ | ✖ | ✖ | ✖ | ✖ |
| Internet | — | (h) HTTPS | ✖ | ✖ | ✖ | ✖ | ✖ |
| DMZ | (h) cập nhật | — | ✖ | (h) cổng CSDL | ✖ | ✖ | ✖ |
| Quản trị | ✔ | ✔ | ✔ | ✔ | ✔ | — | ✔ |

### 2.2.3 Yêu cầu về an ninh

- Wi-Fi nội bộ xác thực từng người bằng **802.1X/WPA2-WPA3-Enterprise** với tài khoản trường; người dùng được gán VLAN và quyền theo vai trò (sinh viên hay nhân viên) do RADIUS trả về.
- Wi-Fi khách dùng **captive portal**, cách ly giữa các client và đi Internet trên đường truyền riêng, không đi qua tường lửa nội bộ.
- Tường lửa thế hệ mới (NGFW) đặt tại biên trụ sở và chi nhánh, chia vùng: Outside, DMZ, Inside (người dùng), Server, Research, Management.
- Giao diện quản trị thiết bị chỉ mở trên VLAN quản trị riêng, dùng SSH/HTTPS, xác thực qua RADIUS/TACACS+.
- Bảo vệ lớp truy cập: port security, DHCP snooping, Dynamic ARP Inspection, BPDU Guard.

### 2.2.4 Yêu cầu bổ sung từ giảng viên hướng dẫn

- Phân đoạn mạng bằng **VLAN** theo chức năng và theo tầng.
- Dự phòng gateway bằng **HSRP** trên cặp switch lớp phân phối hoặc lõi.
- Thiết kế **phân lớp** cho tòa nhà nhiều tầng: lớp truy cập theo tầng, lớp phân phối theo tòa, lớp lõi.
- **Dự phòng** thiết bị và đường truyền, **phân hoạch lưu lượng ra Internet** theo nhóm người dùng.

## 2.3 Giả định và cơ sở tính toán

### 2.3.1 Các giả định chung

| # | Giả định | Lý do |
|---|---|---|
| G1 | Giờ cao điểm 7h00–11h30 và 13h00–17h00; giờ cao điểm nhất là khi có thi trực tuyến | Lịch học điển hình |
| G2 | Khoảng cách giữa tòa A và tòa B < 300 m, có sẵn đường cáp ngầm giữa hai tòa | Hai tòa cùng khuôn viên |
| G3 | Mỗi tầng có một phòng kỹ thuật (IDF) ở vị trí trung tâm; mọi điểm cuối cách IDF < 90 m | Chuẩn TIA-568 giới hạn cáp ngang 90 m [1] |
| G4 | Cáp ngang Cat6A; cáp trục dùng cáp quang OM4 (trong tòa) và OS2 (giữa hai tòa) | Hỗ trợ 10 Gbps, AP Wi-Fi 6/6E với uplink mGig |
| G5 | Mỗi phòng học có 1 PC giảng viên và 1 thiết bị trình chiếu nối mạng | Phục vụ giảng dạy |
| G6 | Mỗi phòng thực hành có thêm 1 PC giảng viên; tầng văn phòng có khoảng 1 máy in / 10 người | Nhu cầu phổ biến |
| G7 | Con số 4.000 thiết bị Wi-Fi xác thực là tổng của hai địa điểm: trụ sở 3.400, chi nhánh 600 | Chi nhánh có 400 chỗ học và văn phòng; phòng thi dùng mạng có dây |
| G8 | 500 thiết bị Wi-Fi khách: trụ sở 400, chi nhánh 100 | Theo tỷ lệ quy mô |
| G9 | Email dùng dịch vụ đám mây giáo dục (miễn phí hoặc chi phí thấp cho trường học) | Giảm tải cho DC và chi phí vận hành |
| G10 | Cấu hình VM nghiên cứu trung bình: 4 vCPU, 16 GB RAM, 200 GB đĩa | Mức phổ biến cho phân tích dữ liệu y sinh |
| G11 | Hệ số tăng trưởng người dùng và thiết bị cho 3 năm: dự phòng 20% | Đề bài tính tăng trưởng lưu trữ trong 3 năm |

### 2.3.2 Tính toán số Access Point

Thông số dùng để tính:

- Một AP Wi-Fi 6 (802.11ax, 2 băng tần) phục vụ ổn định khoảng **50 thiết bị hoạt động** với chất lượng tốt; giới hạn kỹ thuật lớn hơn nhiều, nhưng giữ 50 để đảm bảo chất lượng khi thi trực tuyến [2], [3].
- Phòng học 60 chỗ: giờ cao điểm mỗi sinh viên dùng trung bình 1–1,5 thiết bị, nhưng giới hạn toàn trường là 4.000 thiết bị đồng thời. Bố trí **1 AP/phòng học** để mỗi phòng có một vùng phủ riêng, đủ khi thi.

| Khu vực | Cách bố trí | Số AP |
|---|---|---|
| Tòa B tầng 1–6 | 10 AP phòng học + 2 AP hành lang, × 6 tầng | 72 |
| Tòa B tầng 7–9 | PC dùng mạng có dây; 1 AP / 2 phòng + 2 AP hành lang = 6, × 3 tầng | 18 |
| Tòa B tầng 10 (thư viện) | Mật độ cao, khu đọc mở | 8 |
| Tòa A tầng 2–4 | 6 AP/tầng × 3 | 18 |
| Tòa A tầng 1 | Sảnh, phòng quản trị | 2 |
| **Trụ sở** | | **118** |
| Chi nhánh tầng 1 | Văn phòng, sảnh | 3 |
| Chi nhánh tầng 2–3 | Chỉ phục vụ giám thị; SSID sinh viên tắt trong giờ thi | 4 |
| Chi nhánh tầng 4–5 | 4 AP phòng học + 1 AP hành lang, × 2 | 10 |
| **Chi nhánh** | | **17** |

Kiểm tra năng lực:

- Trụ sở: 118 AP × 50 = **5.900 thiết bị** ≥ 3.400 (nội bộ) + 400 (khách) = 3.800, còn dư khoảng 55% cho việc thiết bị dồn về một khu vực.
- Chi nhánh: 17 AP × 50 = **850 thiết bị** ≥ 600 + 100 = 700.
- Băng thông Wi-Fi một phòng học khi thi: 60 thiết bị × 2 Mbps = 120 Mbps, nằm trong khả năng của một AP Wi-Fi 6 (thực tế 400–600 Mbps với kênh 80 MHz). Uplink AP 2,5 Gbps (mGig) hoặc 1 Gbps.

Số AP lớn (135) và 4.000 người dùng xác thực đòi hỏi **Wireless LAN Controller có dự phòng** (cặp HA tại DC trụ sở), license ≥ 150 AP, và hệ thống RADIUS dự phòng (2 máy chủ).

### 2.3.3 Tính toán băng thông

**a) Internet trụ sở (mạng nội bộ)**

| Nguồn lưu lượng | Số thiết bị | Hệ số đồng thời | Băng thông TB / thiết bị | Nhu cầu |
|---|---|---|---|---|
| Wi-Fi xác thực | 3.400 | 40% | 1,5 Mbps | 2.040 Mbps |
| PC phòng thực hành | 984 | 50% | 1 Mbps | 492 Mbps |
| PC văn phòng, phòng học, thư viện | ~320 | 50% | 1 Mbps | 160 Mbps |
| **Cộng lưu lượng người dùng** | | | | **2.692 Mbps** |
| Trừ phần truy cập dịch vụ nội bộ tại DC (LMS, VM, lưu trữ) ~30% | | | | −808 Mbps |
| **Lưu lượng người dùng ra Internet** | | | | **~1.884 Mbps** |
| VPN truy cập từ xa | 150 | 100% | 2 Mbps | 300 Mbps |
| Dịch vụ công khai DMZ (website, LMS từ xa) | ~1.000 phiên | — | 0,5 Mbps | 500 Mbps |
| VPN site-to-site với chi nhánh | — | — | — | 100 Mbps |
| **Tổng** | | | | **~2.784 Mbps** |

**Đề xuất:** 2 kênh Internet thuê riêng (leased line) từ **2 ISP khác nhau**, mỗi kênh 2 Gbps trong nước (cam kết kèm băng thông quốc tế tối thiểu), chạy active/active.

- Bình thường: 4 Gbps, đáp ứng nhu cầu và dư khoảng 40% cho tăng trưởng.
- Mất 1 ISP: còn 2 Gbps, đáp ứng khoảng 72% nhu cầu đỉnh. Chính sách QoS và phân hoạch lưu lượng ưu tiên theo thứ tự: (1) LMS/thi trực tuyến và dịch vụ DMZ; (2) VPN và site-to-site; (3) nhân viên; (4) sinh viên.
- Phân hoạch Internet: dịch vụ DMZ và VPN ưu tiên ISP1; Wi-Fi sinh viên ưu tiên ISP2; khi một ISP lỗi thì lưu lượng chuyển sang ISP còn lại.

**b) Internet khách tại trụ sở:** 400 thiết bị × 50% × 2 Mbps = 400 Mbps → **1 kênh FTTH doanh nghiệp 1 Gbps** riêng, tách hoàn toàn khỏi mạng nội bộ, đúng yêu cầu "đường truyền Internet riêng". Không cần dự phòng vì không phải dịch vụ quan trọng.

**c) Chi nhánh Hà Nội**

| Nguồn | Tính toán | Nhu cầu |
|---|---|---|
| Wi-Fi xác thực | 600 × 40% × 1,5 Mbps | 360 Mbps |
| PC văn phòng, giảng viên | 28 × 50% × 1 Mbps | 14 Mbps |
| Phòng thi | Dùng máy chủ thi cục bộ, không đi WAN | ~0 Mbps |
| VPN site-to-site (hệ thống quản lý, đồng bộ dữ liệu thi, sao lưu) | — | 100 Mbps |
| **Tổng** | | **~474 Mbps** |

**Đề xuất:** 2 kênh Internet từ 2 ISP, mỗi kênh 500 Mbps; VPN site-to-site IPsec chạy trên cả hai kênh, tự chuyển khi một kênh lỗi. Wi-Fi khách dùng 1 kênh FTTH 300 Mbps riêng (100 × 50% × 2 Mbps = 100 Mbps).

### 2.3.4 VPN truy cập từ xa

- 150 người dùng đồng thời, cộng 20% dự phòng → **license tối thiểu 180 phiên** SSL/IPsec VPN trên tường lửa biên.
- Băng thông: 150 × 2 Mbps = 300 Mbps; năng lực mã hóa VPN của tường lửa phải ≥ 1 Gbps.
- Xác thực VPN qua AD/RADIUS, khuyến nghị thêm xác thực đa yếu tố (MFA). Người dùng VPN được gán vào vùng "nhân viên từ xa", có quyền như nhân viên nhưng không vào được vùng quản trị.

### 2.3.5 Lưu trữ

Dung lượng khả dụng theo năm, với tăng trưởng 30%/năm:

| Năm | Công thức | Dung lượng khả dụng |
|---|---|---|
| 0 (ban đầu) | 200 | 200 TB |
| 1 | 200 × 1,3 | 260 TB |
| 2 | 200 × 1,3² | 338 TB |
| 3 | 200 × 1,3³ | **439,4 TB** |

- Cộng 20% dung lượng trống để hệ thống vận hành tốt: 439,4 / 0,8 ≈ **550 TB khả dụng** cần có vào năm thứ 3.
- Với cơ chế bảo vệ dữ liệu RAID 6 hoặc erasure coding (hiệu suất khoảng 75%), dung lượng thô cần khoảng 550 / 0,75 ≈ **733 TB**.
- Phương án đầu tư: giai đoạn 1 trang bị khoảng **300 TB khả dụng** (đáp ứng năm 0–1 và còn dư), hệ thống lưu trữ cho phép mở rộng bằng thêm khay đĩa hoặc node đến ≥ 550 TB mà không phải thay thiết bị.
- **Sao lưu theo quy tắc 3-2-1:** máy chủ sao lưu riêng tại DC, đặt ở phòng hoặc tủ khác, và một bản sao offsite (sao lưu sang chi nhánh hoặc đám mây) cho dữ liệu quan trọng (hệ thống quản lý, LMS). Ước tính dữ liệu quan trọng khoảng 20 TB, chưa tính dữ liệu nghiên cứu thô.

### 2.3.6 Hạ tầng ảo hóa

**a) Cụm nghiên cứu (100 VM)**

| Tài nguyên | Tính toán | Nhu cầu |
|---|---|---|
| vCPU | 100 × 4 = 400 vCPU; tỷ lệ vCPU:lõi vật lý 3:1 | ~134 lõi vật lý |
| RAM | 100 × 16 GB = 1.600 GB, không overcommit, +20% | ~1.920 GB |
| Đĩa VM | 100 × 200 GB | 20 TB (lấy từ hệ thống lưu trữ chung) |

Chọn host có 2 CPU × 32 lõi (64 lõi) và 768 GB RAM:

- Cần 3 host cho tải (192 lõi, 2.304 GB RAM).
- Thêm 1 host theo nguyên tắc **N+1** → **4 host**. Khi một host lỗi hoặc bảo trì, VM tự chuyển sang host khác nhờ cơ chế HA.

**b) Cụm dịch vụ (học tập, quản lý, xác thực, quản trị)**

- Ước tính khoảng 30 VM: 2 AD/DNS, 2 RADIUS, 2 DHCP, LMS (web ×2, CSDL ×2), hệ thống quản lý (app ×2, CSDL ×2), WLC ảo hoặc quản lý Wi-Fi, giám sát, syslog, sao lưu, web DMZ ×2…
- Tách riêng khỏi cụm nghiên cứu để tải nghiên cứu không ảnh hưởng đến dịch vụ: **3 host** (N+1).
- Máy chủ DMZ đặt trên host riêng hoặc trên cụm dịch vụ nhưng tách mạng bằng VLAN và tường lửa.

### 2.3.7 Phân tích mức sẵn sàng 99,9%

- 99,9%/năm tương đương thời gian ngừng tối đa: (1 − 0,999) × 8.760 h = **8,76 giờ/năm**.
- Nếu một thành phần đơn lẻ (switch, tường lửa, máy chủ, đường truyền) có độ sẵn sàng khoảng 99,5%, khi mắc nối tiếp nhiều thành phần thì độ sẵn sàng giảm. Ví dụ 4 thành phần nối tiếp: 0,995⁴ ≈ 98,0% → **không đạt**.
- Khi mỗi thành phần được nhân đôi (song song): A = 1 − (1 − 0,995)² = 99,9975%; 4 khối nối tiếp đều có dự phòng: 0,999975⁴ ≈ **99,99%** → **đạt**.

Vì vậy mọi thành phần trên đường đi tới dịch vụ tại DC đều phải có dự phòng:

| Thành phần | Cách dự phòng |
|---|---|
| Đường Internet | 2 ISP |
| Tường lửa biên | Cặp HA active/standby |
| Switch lõi, phân phối | Cặp switch (stack/VSS hoặc HSRP) |
| Đường uplink | Kép, gộp kênh (EtherChannel/LACP) |
| Máy chủ | Cụm N+1 |
| Lưu trữ | Bộ điều khiển kép, RAID |
| Nguồn điện thiết bị | Nguồn kép, UPS (nhà trường đảm bảo điện) |
| Dịch vụ cốt lõi | AD, DNS, DHCP, RADIUS mỗi loại 2 máy |

Lớp truy cập (switch tầng) không cần dự phòng thiết bị; một switch tầng lỗi chỉ ảnh hưởng cục bộ, được khắc phục bằng thiết bị dự phòng nguội (cold spare).

## 2.4 Phân tích dịch vụ đặt tại chi nhánh Hà Nội

### 2.4.1 Vấn đề

Chi nhánh có 320 máy phòng thi. Nếu toàn bộ hệ thống thi đặt tại trụ sở:

- Mọi bài thi phụ thuộc vào kênh WAN (VPN qua Internet) giữa Hà Nội và TP. HCM. **Mất kết nối giữa buổi thi** sẽ làm hỏng cả đợt thi của 320 thí sinh.
- Lưu lượng thi đi qua WAN: 320 × 1 Mbps ≈ 320 Mbps, tăng chi phí kênh truyền.
- Xác thực đăng nhập máy (AD, RADIUS) cũng phụ thuộc WAN; khi mất WAN, người dùng không đăng nhập được.

### 2.4.2 So sánh phương án

| Tiêu chí | PA1: Tập trung hoàn toàn tại trụ sở | PA2: Đặt dịch vụ thi và xác thực dự phòng tại chi nhánh (**chọn**) | PA3: Đặt đầy đủ dịch vụ tại chi nhánh |
|---|---|---|---|
| Phòng thi khi mất WAN | Ngừng hoàn toàn | Thi bình thường | Thi bình thường |
| Băng thông WAN | Cao (~450 Mbps) | Thấp (~100 Mbps) | Thấp |
| Dự phòng | Phải có WAN dự phòng rất tốt | 2 ISP + dịch vụ cục bộ | Phải nhân đôi nhiều hệ thống |
| Phân đoạn | Đơn giản | Thêm vùng máy chủ thi tại chi nhánh | Phức tạp, dữ liệu bị phân tán |
| Chi phí | Thấp về thiết bị, cao về kênh | Trung bình (2 máy chủ nhỏ) | Cao |
| Quản trị | Dễ | Vừa phải | Khó, dữ liệu không nhất quán |

### 2.4.3 Quyết định

Đặt tại chi nhánh Hà Nội:

1. **Máy chủ thi cục bộ** (bản cài LMS hoặc hệ thống thi riêng cho phòng thi), chạy trên **2 máy chủ vật lý** dạng cụm nhỏ hoặc active/standby. Đề thi được đồng bộ từ trụ sở xuống trước buổi thi; bài làm và kết quả được lưu cục bộ, đồng bộ về trụ sở sau buổi thi.
2. **Domain Controller chỉ đọc (RODC) kiêm DNS và DHCP**, cùng **RADIUS cục bộ**, để người dùng chi nhánh và Wi-Fi vẫn đăng nhập được khi mất WAN.
3. **Không** đặt hệ thống quản lý tại chi nhánh: hệ thống quản lý chỉ có một bản tại trụ sở (đảm bảo nhất quán dữ liệu), chi nhánh truy cập qua VPN site-to-site đúng như yêu cầu đề bài.

### 2.4.4 Tác động đến thiết kế

| Khía cạnh | Tác động |
|---|---|
| Băng thông | Lưu lượng thi không đi WAN; VPN site-to-site chỉ cần khoảng 100 Mbps, đủ cho truy cập quản lý, đồng bộ đề thi, kết quả và sao lưu |
| Dự phòng | 2 ISP + 2 tunnel IPsec cho site-to-site; máy chủ thi 2 node; tường lửa chi nhánh cặp HA; switch lõi chi nhánh cặp + HSRP |
| Phân đoạn | Thêm VLAN máy chủ thi và VLAN phòng thi riêng. Tường lửa chỉ cho phép phòng thi → máy chủ thi (HTTPS) và các dịch vụ hạ tầng cần thiết (DHCP, DNS). Phòng thi **không** ra Internet, không tới mạng khác. Trong đợt thi, chính sách được bật hoặc tắt theo lịch (time-based ACL) để chỉ mở tài nguyên của đợt thi |
| Chi phí | Thêm 2 máy chủ, 1 tủ rack nhỏ, UPS, license phần mềm; bù lại giảm được chi phí băng thông WAN và tránh rủi ro hủy thi |
| Hoạt động khi mất kết nối | Phòng thi vẫn thi bình thường do máy chủ thi và xác thực đều ở chi nhánh. Kết quả được lưu cục bộ và tự đồng bộ khi kết nối phục hồi. Chỉ mất tạm thời truy cập hệ thống quản lý và Internet (nếu cả 2 ISP lỗi) |

## 2.5 Tổng hợp yêu cầu kỹ thuật đầu vào cho thiết kế

| Hạng mục | Trụ sở | Chi nhánh |
|---|---|---|
| Wi-Fi nội bộ (xác thực 802.1X) | 3.400 thiết bị, 118 AP | 600 thiết bị, 17 AP |
| Wi-Fi khách | 400 thiết bị, FTTH 1 Gbps riêng | 100 thiết bị, FTTH 300 Mbps riêng |
| PC có dây | ~1.300 | ~356 |
| Internet nội bộ | 2 × 2 Gbps, 2 ISP | 2 × 500 Mbps, 2 ISP |
| VPN | Truy cập từ xa 180 phiên; điểm cuối site-to-site | Site-to-site 2 tunnel |
| Lưu trữ | 300 TB khả dụng ban đầu, mở rộng ≥ 550 TB; sao lưu 3-2-1 | Bản sao offsite cho dữ liệu quan trọng |
| Ảo hóa | Cụm nghiên cứu 4 host, cụm dịch vụ 3 host | 2 máy chủ (thi, RODC, RADIUS) |
| Sẵn sàng | ≥ 99,9% cho dịch vụ DC: dự phòng mọi thành phần lõi | Phòng thi hoạt động độc lập khi mất WAN |
| Phân vùng | Outside, DMZ, Nhân viên, Sinh viên, Phòng thực hành, Khách, Máy chủ, Nghiên cứu, Quản trị | Nhân viên, Sinh viên, Phòng thi, Máy chủ thi, Khách, Quản trị |

---

## Tài liệu tham khảo (cho mục 1–2)

[1] Telecommunications Industry Association, *Balanced Twisted-Pair Telecommunications Cabling and Components Standard*, ANSI/TIA-568.2-D, 2018.

[2] *IEEE Standard for Information Technology—Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications, Amendment 1: Enhancements for High-Efficiency WLAN*, IEEE Std 802.11ax-2021, 2021.

[3] Cisco Systems, "Wireless high client density design guide," Cisco, San Jose, CA, USA. [Online]. Available: https://www.cisco.com

[4] *IEEE Standard for Local and Metropolitan Area Networks—Port-Based Network Access Control*, IEEE Std 802.1X-2020, 2020.

[5] T. Li, B. Cole, P. Morton, and D. Li, "Cisco Hot Standby Router Protocol (HSRP)," RFC 2281, Mar. 1998.

[6] K. Scarfone and P. Hoffman, "Guidelines on firewalls and firewall policy," NIST, Gaithersburg, MD, USA, SP 800-41 Rev. 1, Sep. 2009.

[7] Cisco Systems, "Campus LAN and wireless LAN solution design guide," Cisco Validated Design. [Online]. Available: https://www.cisco.com
