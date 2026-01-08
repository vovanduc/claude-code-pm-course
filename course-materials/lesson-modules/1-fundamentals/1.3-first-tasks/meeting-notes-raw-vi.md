# GHI CHÚ CUỘC HỌP - THỨ HAI 10/7 - NGÀY BẬN RỘN

## Cuộc họp 1: Đồng bộ Sản phẩm với Sarah & Jordan (9 giờ sáng)

**Người tham dự:** sarah (trưởng phòng sản phẩm), jordan (thiết kế), tôi
**Bối cảnh:** đồng bộ sản phẩm hàng tuần

- Thảo luận về ưu tiên Q4
- Sarah muốn đẩy dark mode lên ưu tiên cao hơn
  - "tính năng được yêu cầu nhiều nhất cho đến nay"
  - đội kỹ thuật yêu cầu (đặc biệt là mike)
  - có thể giúp tăng retention?

jordan trình bày mockup ban đầu cho dark mode
- trông tốt! rất sạch sẽ
- sử dụng hệ thống màu hiện có của chúng ta
- câu hỏi: còn ảnh do người dùng tải lên thì sao? vấn đề tương phản?
- jordan sẽ điều tra

### THẢO LUẬN VỀ ONBOARDING:

sarah: "chúng ta cần đạt 60% activation vào cuối Q1"
- hiện tại: 45% (không tốt lắm)
- thời gian hoàn thành task đầu tiên: 45 phút (quá chậm)
- đối thủ linear: ~15 phút

**Ý tưởng được thảo luận:**
- thư viện template (dự án được xây dựng sẵn mà người dùng có thể bắt đầu)
- trải nghiệm lần chạy đầu tiên tốt hơn
- video hướng dẫn? (jordan nói có thể không, người dùng bỏ qua video)
- tour tương tác (jordan thích cái này)

**MỤC HÀNH ĐỘNG:**
- tôi: nghiên cứu đối thủ làm gì cho onboarding (asana, linear, clickup)
- jordan: wireframe cho concept tour tương tác
- sarah: nói chuyện với customer success về các rào cản activation phổ biến

cũng thảo luận về tiến độ ứng dụng di động
- đúng tiến độ cho ra mắt Q1 (tin tốt!)
- alex (PM di động) demo beta tuần sau

---

## Cuộc họp 2: Kiểm tra với Stakeholder Mike (CTO) (11:30 sáng)

mike (cto) muốn thảo luận về hệ thống thông báo

### BỐI CẢNH:
thông báo đang rất lộn xộn hiện tại
- quá nhiều email (người dùng phàn nàn)
- không đủ ngữ cảnh trong thông báo
- thông báo di động không hoạt động tốt
- người dùng bỏ lỡ các cập nhật quan trọng

**Quan điểm của Mike:**
"đội kỹ thuật đang chìm trong thông báo"
- kỹ sư trung bình nhận 40-50 thông báo/ngày
- hầu hết là nhiễu
- thứ quan trọng bị chôn vùi

### THẢO LUẬN:

**1. Smart batching (nhóm các thông báo tương tự)**
- mike: "như github làm - một email cho nhiều sự kiện"
- tôi: có lý, nhưng cần xác định cái gì được nhóm

**2. Tùy chọn thông báo cần đại tu**
- hiện tại: nhị phân (bật/tắt cho mỗi loại thông báo)
- cần: chi tiết (theo dự án, theo người, theo mức độ khẩn cấp)

**3. Chế độ digest**
- nhóm các thông báo không khẩn cấp
- gửi một lần mỗi ngày (hoặc hai lần mỗi ngày?)
- mike: "tôi muốn digest buổi sáng, không phải bị gián đoạn liên tục"

**4. Thông báo nhận biết múi giờ**
- đừng thông báo lúc 2 giờ sáng!
- tôn trọng giờ làm việc
- mike đề cập họ đã xây dựng cái này ở công ty trước

### CÂN NHẮC KỸ THUẬT:
- dịch vụ thông báo hiện tại đồng bộ (làm chậm API)
- cần chuyển sang hàng đợi async (redis? kafka?)
- mike ước tính 2 sprint
- cần thay đổi schema database (thiết kế lại bảng preferences)

### QUAN NGẠI từ Mike:
- đội đang ở công suất tối đa (công việc ứng dụng di động)
- điều này sẽ đẩy dark mode lùi lại
- đề xuất Q2 thay vì Q1?

**Ý kiến của tôi:** thông báo quan trọng nhưng dark mode dễ thấy hơn
sarah có thể không đồng ý - cần thảo luận ưu tiên

### HÀNH ĐỘNG:
- tôi: soạn thảo PRD cho cải tiến thông báo
- tôi: nói chuyện với customer success - bao nhiêu ticket liên quan đến thông báo?
- tôi: phân tích đối thủ (các công cụ khác xử lý như thế nào?)
- mike: đặc tả kỹ thuật nếu chúng ta quyết định tiến hành

**Ghi chú ngẫu nhiên:** mike đề cập kết quả khảo sát hạnh phúc kỹ sư
- sự hài lòng với công cụ: 7.2/10 (giảm từ 7.8 quý trước)
- dark mode được đề cập nhiều lần trong comment
- vấn đề hiệu suất được đề cập (3 người)

---

## Cuộc họp 3: Phiên Lập kế hoạch - Thư viện Template (2 giờ chiều)

**Phiên brainstorm** cho dự án thư viện template
**Người tham dự:** tôi, jordan (thiết kế), alex (PM di động), jamie (trưởng nhóm kỹ thuật)

### BỐI CẢNH:
người dùng mất mãi mới bắt đầu
luồng người dùng mới:
1. đăng ký
2. nhìn chằm chằm vào workspace trống
3. ... bây giờ làm gì?
4. tạo dự án đầu tiên thủ công
5. tạo task đầu tiên thủ công
6. cuối cùng bắt đầu sử dụng sản phẩm (45 phút sau!)

**MỤC TIÊU:** đưa người dùng đến giá trị nhanh hơn

### CONCEPT THƯ VIỆN TEMPLATE:
template dự án được xây dựng sẵn mà người dùng có thể sử dụng
- "ra mắt sản phẩm"
- "lập kế hoạch sprint"
- "quy trình tuyển dụng"
- "lịch nội dung"
- "theo dõi bug"
- v.v.

### THẢO LUẬN:

**jordan:** "chúng ta nên hiển thị template ngay sau khi đăng ký"
- modal: "chọn một template để bắt đầu"
- có thể bỏ qua (tạo dự án trống)
- template có task thực, không chỉ cấu trúc

**tôi:** "chúng ta cần bao nhiêu template?"
- jordan: "bắt đầu với 5-7, mở rộng sau"
- quá nhiều = nghịch lý của sự lựa chọn
- quá ít = không đủ đa dạng

**alex:** "ứng dụng di động cũng nên có template"
- trải nghiệm nhất quán
- người dùng di động có thể cần template nhiều hơn (màn hình nhỏ hơn, khó thiết lập hơn)

**jamie (kỹ thuật):** "cấu trúc dữ liệu template?"
- file json? bản ghi database?
- cần versioning (template tiến hóa)
- cần hỗ trợ custom field (template có thể sử dụng chúng)

### QUAN NGẠI:

**jamie:** "template khó"
- người dùng tùy chỉnh template
- cập nhật template không ảnh hưởng đến dự án hiện có
- hoặc CÓ? (có thể là một tính năng!)

**tôi:** "quyền riêng tư/bảo mật?"
- khách hàng doanh nghiệp có thể muốn template RIÊNG TƯ
- template dành riêng cho đội (không chỉ toàn cục)
- sarah đã đề cập điều này trước đây

### GHI CHÚ NGHIÊN CỨU ĐỐI THỦ:
- **Asana** có thư viện template (khổng lồ! 100+ template)
  - tổ chức theo danh mục
  - một số được "chứng nhận" bởi Asana
  - người dùng có thể tạo/chia sẻ template
- **Notion** có template (inline, UX tốt)
- **ClickUp** có template (áp đảo, quá nhiều tùy chọn)
- **Linear:** KHÔNG có template (thú vị! họ chỉ có dự án trống)

### CÂU HỎI MỞ:
1. khám phá template - người dùng tìm template như thế nào?
2. tùy chỉnh template - chỉnh sửa trước khi tạo dự án?
3. template cộng đồng - để người dùng chia sẻ?
4. phân tích template - template nào phổ biến?

**Ước tính kỹ thuật của jamie:** 3-4 sprint
- hệ thống lưu trữ template
- logic render template
- UI để duyệt template
- UI để tạo từ template
- hệ thống versioning (nếu chúng ta muốn cập nhật)

**alex:** "cái này có thể đợi đến sau khi ứng dụng di động ra mắt?"
- vấn đề công suất đội lại nữa
- ứng dụng di động = ưu tiên Q1
- cái này có thể là Q2

### QUYẾT ĐỊNH: cần ưu tiên với Sarah
- thư viện template là Q1 hay Q2?
- gắn với OKR activation (quan trọng!)
- nhưng công suất đội bị hạn chế

### MỤC HÀNH ĐỘNG:
- tôi: viết one-pager về thư viện template (phạm vi, mục tiêu, timeline)
- tôi: thu thập dữ liệu về activation drop-off (người dùng bỏ cuộc ở đâu?)
- jordan: mockup nhanh về UI lựa chọn template
- jamie: ước tính kỹ thuật chi tiết hơn
- alex: kiểm tra xem ứng dụng di động có cần hỗ trợ template khi ra mắt không (hay sau?)

---

## GHI CHÚ NGẪU NHIÊN / PARKING LOT:

- sarah muốn thảo luận về lộ trình API v2 tuần sau
- customer success báo cáo khách hàng doanh nghiệp yêu cầu SSO tùy chỉnh
  (chúng ta có SAML nhưng họ muốn giao thức khác? cần điều tra)
- mike đề cập về suy thoái hiệu suất trong tìm kiếm (đang xem xét)
- marketing muốn làm chiến dịch ra mắt dark mode (đi trước quá xa?)
- ai đó trên slack đề cập đối thủ "motion" (chưa nghe nói - cần kiểm tra)

**Nhắc nhở cá nhân:** cần xem lại PRD di động của alex vào thứ tư

### SẮP TỚI TUẦN NÀY:
- thứ ba: phỏng vấn khách hàng (admin doanh nghiệp từ salesforce)
- thứ tư: review thiết kế (mockup cuối cùng dark mode)
- thứ năm: lập kế hoạch sprint
- thứ sáu: all-hands

### DỮ LIỆU CẦN LẤY:
- phân tích funnel activation (drop-off ở đâu?)
- khối lượng ticket thông báo (3 tháng qua)
- tần suất yêu cầu tính năng (dark mode vs template vs thông báo)
- kết quả khảo sát (nps, sự hài lòng người dùng)

---

## ƯU TIÊN ĐANG NỔI LÊN:

1. **ứng dụng di động** (cam kết, Q1)
2. **dark mode** (được yêu cầu nhiều, tinh thần đội, tương đối nhanh)
3. **activation/onboarding** (OKR-quan trọng, nhưng chính xác là gì?)
  - template? tour tương tác? cả hai?
4. **thông báo** (điểm đau, nhưng phức tạp, có thể Q2)
5. **tính năng doanh nghiệp** (các biến thể sso, quyền nâng cao - đang tiến hành)

**cần làm rõ với sarah về cái gì thực sự là Q1 vs Q2**

---

## THEO DÕI CẦN THIẾT:

✓ nghiên cứu đối thủ về onboarding (tôi)
- PRD cho thông báo (tôi)
- one-pager về thư viện template (tôi)
- nói chuyện với customer success về thông báo & activation (tôi)
- review PRD di động (tôi)
- wireframe cho concept tour tương tác (jordan)
- mockup cuối cùng dark mode (jordan)
- đặc tả kỹ thuật cho thông báo (mike)
- ước tính kỹ thuật cho template (jamie)

**tuần bận rộn phía trước!**
