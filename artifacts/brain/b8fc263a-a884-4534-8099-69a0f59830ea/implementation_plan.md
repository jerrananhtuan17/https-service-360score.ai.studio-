# TỉSố360 — Cổng cập nhật tỉ số thể thao đa môn

Xây dựng ứng dụng web cập nhật tỉ số, lịch thi đấu, kết quả và bảng xếp hạng cho 6 môn thể thao: **Bóng đá, Bóng rổ, Tennis, Đua xe F1, Cầu lông và Bóng chuyền**. Hệ thống sử dụng nguồn dữ liệu thật theo thời gian thực qua máy chủ trung gian (kết hợp API thể thao công khai và tìm kiếm trực tuyến bằng Gemini) cùng giao diện bảng điểm gọn gàng, hỗ trợ đầy đủ tiếng Việt.

## Đánh giá người dùng & Các quyết định quan trọng

> [!IMPORTANT]
> **Xác nhận định hướng trước khi triển khai:**
> - **Phạm vi 6 môn thể thao**: Đầy đủ Bóng đá (Ngoại hạng Anh, La Liga, Serie A, Bundesliga, Champions League, Ligue 1, V-League/khu vực), Bóng rổ (NBA, WNBA), Tennis (ATP, WTA), Đua xe F1 (chặng đua, vòng phân hạng, bảng xếp hạng tay đua), Cầu lông (BWF World Tour, các giải quốc tế) và Bóng chuyền (giải chuyên nghiệp quốc tế & đại học).
> - **Nguồn dữ liệu thật (không dùng dữ liệu giả)**: Đề xuất kết hợp API tỉ số công khai miễn phí (ESPN Scoreboard cho Bóng đá, Bóng rổ, Tennis, Bóng chuyền; OpenF1 & ESPN F1 cho Đua xe F1) với **Gemini kèm tìm kiếm Google trực tuyến** ở phía máy chủ để cập nhật Cầu lông (BWF) và các giải đấu khu vực không có API mở, luôn kèm đường dẫn nguồn kiểm chứng.
> - **Giao diện đề xuất**: Phong cách tối giản, hiện đại, mật độ thông tin cao lấy cảm hứng từ bảng điểm phát sóng chuyên nghiệp; mặc định tông sáng sắc nét và có nút chuyển đổi Sáng / Tối mượt mà.

- **Lưu trữ cá nhân (mặc định khuyến nghị)**: Lưu danh sách giải đấu/đội bóng/trận đấu yêu thích, bộ lọc gần nhất và giao diện Sáng/Tối ngay trên trình duyệt để người dùng theo dõi ngay mà không cần đăng nhập.
- **Tự động làm mới**: Cung cấp chế độ tự động cập nhật định kỳ (mỗi 60 giây cho dữ liệu API trực tiếp, kèm nút làm mới thủ công và đồng hồ đếm thời gian cập nhật gần nhất) để giảm tải cho nguồn dữ liệu.

## 1. Tổng quan & Ý tưởng cốt lõi

- **Chức năng chính**: Cho phép người hâm mộ theo dõi toàn bộ trận đấu đang diễn ra, sắp diễn ra và đã kết thúc trong ngày theo từng môn thể thao hoặc từng giải đấu; xem chi tiết diễn biến/thống kê trận đấu, bảng điểm từng hiệp/set (với bóng rổ, tennis, cầu lông, bóng chuyền), kết quả chặng đua & khoảng cách tay đua (với F1), và tra cứu trực tiếp bằng ô tìm kiếm.
- **Đối tượng sử dụng**: Người xem thể thao tại Việt Nam muốn một điểm truy cập duy nhất, nhanh, rõ ràng thay vì phải mở nhiều trang khác nhau cho từng môn.
- **Giá trị cốt lõi**: Đồng nhất trải nghiệm đọc tỉ số trên 6 môn thể thao có cấu trúc điểm hoàn toàn khác nhau (bàn thắng & phút thi đấu, hiệp đấu, set/game/tie-break, vòng đua/thời gian về đích) trong một bố cục quét mắt tức thì.

## 2. Trải nghiệm người dùng & Thiết kế giao diện

### Luồng sử dụng chính
1. **Trang tổng quan tỉ số hôm nay**: Người dùng mở trang sẽ thấy ngay danh sách các trận nổi bật theo 6 môn, lọc nhanh theo trạng thái (`Tất cả`, `Đang diễn ra`, `Sắp đá`, `Đã kết thúc`, `Yêu thích`) và chọn ngày thi đấu (`Hôm qua`, `Hôm nay`, `Ngày mai` hoặc lịch chọn ngày).
2. **Chuyển đổi theo môn & giải đấu**: Cột điều hướng bên trái (hoặc thanh cuộn ngang trên thiết bị di động) hiển thị 6 môn thể thao kèm các giải đấu đang có trận. Nhấp vào một môn/giải sẽ thu gọn bảng điểm về đúng môn đó cùng bộ lọc riêng.
3. **Xem chi tiết trận đấu (Ngăn kéo trượt)**: Nhấp vào bất kỳ dòng trận đấu nào để mở bảng chi tiết bên phải hiển thị tỉ số từng hiệp/set, thông tin sân vận động, thời gian bắt đầu theo giờ Việt Nam, diễn biến nổi bật/thống kê cơ bản và nút gắn sao yêu thích.
4. **Chuyên mục Đua xe F1**: Tự động đổi bố cục dòng tỉ số sang dạng bảng xếp hạng chặng đua (Hạng, Tay đua, Đội đua, Thời gian/Khoảng cách, Số vòng) và hiển thị lịch phiên chạy (Tập tự do, Phân hạng, Sprint, Đua chính).
5. **Tra cứu mở rộng & Cầu lông trực tuyến**: Khi chuyển sang tab Cầu lông hoặc nhập tên giải/đội/tay vợt bất kỳ vào ô tra cứu, máy chủ sử dụng Gemini + Google Search để trả về tỉ số thực tế kèm danh sách nguồn tham khảo có thể nhấp mở.

### Định hướng thị giác & Hệ thống thiết kế
- **Phong cách thẩm mỹ**: Tối giản, thể thao phát sóng hiện đại (editorial scoreboard) — sạch sẽ, giàu tương phản, ưu tiên tốc độ đọc số liệu thay vì hiệu ứng thừa.
- **Bảng màu & Tỉ lệ 60–30–10**:
  - *60% Nền trung tính*: Trắng mát (`#F8FAFC`) ở chế độ sáng và Xám đen slate (`#0B1120`) ở chế độ tối.
  - *30% Bề mặt cấu trúc*: Thẻ/bảng phẳng trắng (`#FFFFFF`) hoặc slate đậm (`#111827`) phân tách bằng đường viền mảnh `1px` (`#E2E8F0` / `#1E293B`), tuyệt đối không lồng thẻ trong thẻ.
  - *10% Điểm nhấn có chủ đích*: Xanh lục bảo/cobalt cho thao tác chính và tab đang chọn; đỏ crimson (`#DC2626`) chỉ dành cho trạng thái **TRỰC TIẾP** kèm chữ rõ ràng; xanh lá (`#16A34A`) cho kết thúc/chiến thắng; hổ phách (`#D97706`) cho sắp diễn ra/tạm hoãn.
- **Kiểu chữ & Phân cấp số liệu**:
  - Tiêu đề & thương hiệu: `Bricolage Grotesque` hoặc `Outfit` (nét gọn, hiện đại, hỗ trợ tiếng Việt đẹp).
  - Nội dung & bảng trận đấu: `Plus Jakarta Sans` hoặc `Manrope` (cỡ 13px–15px dễ đọc).
  - Toàn bộ tỉ số, phút thi đấu, thứ hạng, giờ bắt đầu, set đấu: `JetBrains Mono` kết hợp `tabular-nums` để các cột số thẳng hàng tuyệt đối, không bị giật khung khi cập nhật.
- **Kỷ luật giao diện bảng điểm**:
  - *Thanh đầu trang 3 vùng tối giản*: Logo chữ đơn `TỉSố360` — 4–5 liên kết điều hướng ngắn (`Tỉ số`, `Lịch đấu`, `F1`, `Yêu thích`) — 1 nút thao tác chính (`Làm mới`).
  - *Không lạm dụng nhãn viên thuốc (Zero-Pill)*: Thông tin phụ như giải đấu, vòng đấu, sân thi đấu, giờ đấu được trình bày bằng chữ gọn gàng phân tách bằng dấu chấm giữa (`·`). Chỉ dùng nút/tab có nền cho bộ lọc tương tác.
  - *Mật độ bảng hợp lý*: Chiều cao mỗi dòng trận 44px–52px trên desktop, vùng chạm ≥ 44px trên di động; phân nhóm bằng thanh tiêu đề giải đấu phẳng có đường kẻ mảnh.
- **Hình ảnh & Minh họa**: Tạo 3–4 ảnh biên tập sắc nét cho banner tiêu điểm thể thao/đường đua F1 và khung giới thiệu giải đấu nổi bật, kèm nền đồ họa CSS dự phòng để không bao giờ xuất hiện khung ảnh lỗi. Các biểu tượng môn thể thao dùng bộ icon nét mảnh đồng bộ.

### Trạng thái đầy đủ & Phản hồi tương tác
- **Đang tải**: Khung xương (skeleton) đúng kích thước dòng trận để tránh nhảy bố cục.
- **Trống**: Thông báo tiếng Việt rõ ràng khi ngày chọn không có trận, kèm nút gợi ý xem ngày gần nhất hoặc làm mới dữ liệu.
- **Lỗi kết nối**: Giữ lại dữ liệu cũ nếu có, hiển thị thông báo ngắn gọn nguyên nhân và nút `Thử lại` cho từng nguồn dữ liệu độc lập (ví dụ lỗi F1 không làm mất bảng tỉ số bóng đá).
- **Chuyển động nhẹ**: Phản hồi hover/chuyển tab ≤ 200ms chỉ dùng `transform` và `opacity`; số tỉ số đổi giá trị sẽ nhấn nhẹ bằng chuyển sắc ngắn.

## 3. Quyết định sản phẩm & Đánh đổi

- **Kiến trúc nguồn dữ liệu lai (Hybrid Live Feed)**
  - *Lựa chọn*: Máy chủ Node/Express gom dữ liệu từ API công khai không cần khóa (ESPN Scoreboard cho Bóng đá, Bóng rổ, Tennis, Bóng chuyền; OpenF1 & ESPN cho F1) và dùng **Gemini (`gemini-helium`) + Google Search grounding** cho Cầu lông (BWF) và các giải bổ sung như V-League / giải châu Á.
  - *Lý do*: Đảm bảo 100% dữ liệu thật, tốc độ phản hồi nhanh cho các giải lớn và vẫn bao phủ đủ cả 6 môn (bao gồm Cầu lông — môn hiếm có API mở miễn phí) kèm trích dẫn nguồn đáng tin cậy.
  - *Phương án đã loại*: Dùng dữ liệu giả lập (trái yêu cầu cập nhật tỉ số thật) hoặc yêu cầu người dùng tự đăng ký nhiều API key phức tạp.

- **Bộ nhớ đệm máy chủ (In-memory Caching)**
  - *Lựa chọn*: Lưu đệm kết quả theo từng môn và ngày (30–60 giây cho API công khai trực tiếp, 5–10 phút cho truy vấn tìm kiếm Gemini).
  - *Lý do*: Tránh bị chặn giới hạn lượt gọi từ các nguồn công khai và giữ tốc độ mở trang nhanh chóng, ổn định chi phí API.

- **Quản lý mục yêu thích phía trình duyệt**
  - *Lựa chọn*: Sử dụng `localStorage` cho các trận đấu/giải đấu đánh dấu sao, múi giờ và chế độ Sáng/Tối.
  - *Lý do*: Trải nghiệm tức thì, không ép người dùng đăng ký tài khoản khi chỉ cần xem tỉ số và theo dõi đội yêu thích.

## 4. Kiến trúc kỹ thuật & Chiến lược dữ liệu

### Sơ đồ hệ thống tổng thể

```
┌──────────────────────────────────────────────────────────────────────┐
│                         TRÌNH DUYỆT (React SPA)                      │
│  ┌──────────────┐   ┌──────────────────────┐   ┌──────────────────┐  │
│  │ Thanh điều   │   │ Thanh lọc & Ngày     │   │ Bộ nhớ trình     │  │
│  │ hướng (3 vùng│   │ (Trạng thái/Tìm kiếm)│   │ duyệt localStor. │  │
│  │ + Theme)     │   └──────────┬───────────┘   │ (Yêu thích/Theme)│  │
│  └──────┬───────┘              ▼               └────────┬─────────┘  │
│         │          ┌───────────────────────┐            │            │
│  ┌──────▼───────┐  │ Danh sách bảng tỉ số  │◄───────────┘            │
│  │ Cột chọn môn │─►│ (Nhóm theo giải đấu)  │                         │
│  │ & giải đấu   │  └───────────┬───────────┘                         │
│  │ (6 môn)      │              │ nhấp dòng trận                      │
│  └──────────────┘              ▼                                     │
│                    ┌───────────────────────┐                         │
│                    │ Ngăn chi tiết trận    │                         │
│                    │ (Hiệp/Set, F1, Nguồn) │                         │
│                    └───────────┬───────────┘                         │
└────────────────────────────────┼─────────────────────────────────────┘
                                 │ HTTP JSON (/api/*)
                                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│                   MÁY CHỦ TRUNG GIAN (Express + tsx)                 │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ Lớp chuẩn hóa dữ liệu & Bộ nhớ đệm (TTL cache theo môn/ngày)   │  │
│  └───┬────────────────────┬────────────────────┬──────────────────┘  │
│      │                    │                    │                     │
│      ▼                    ▼                    ▼                     │
│ ┌─────────────┐   ┌──────────────┐   ┌────────────────────────────┐  │
│ │ ESPN Public │   │ OpenF1 API   │   │ Gemini Interactions API    │  │
│ │ Scoreboard  │   │ (Kết quả F1, │   │ (gemini-helium +           │  │
│ │ Bóng đá,    │   │  Phiên chạy, │   │  google_search grounding)  │  │
│ │ Bóng rổ,    │   │  Tay đua)    │   │ Cầu lông BWF, giải VN/     │  │
│ │ Tennis, BC  │   │              │   │ khu vực & tra cứu tự do    │  │
│ └─────────────┘   └──────────────┘   └────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

### Mô hình dữ liệu thống nhất
Mọi nguồn dữ liệu đều được máy chủ chuẩn hóa về một cấu trúc trận đấu/sự kiện duy nhất trước khi gửi về giao diện:
- **Môn thể thao (`sport`)**: `football` | `basketball` | `tennis` | `f1` | `badminton` | `volleyball`.
- **Giải đấu (`league`)**: Mã giải, tên hiển thị tiếng Việt, quốc gia/khu vực, độ ưu tiên hiển thị.
- **Trận đấu (`MatchEvent`)**: Mã duy nhất, trạng thái chuẩn (`live`, `upcoming`, `finished`, `postponed`), nhãn thời gian (`67'`, `Q3 04:12`, `Set 2`, `Vòng 42/57`, `FT`), thời gian bắt đầu ISO, sân/địa điểm, hai đối thủ (tên, viết tắt, logo nếu có, điểm tổng, điểm từng hiệp/set, trạng thái thắng/giao bóng).
- **Chuyên biệt F1 (`RaceStanding`)**: Danh sách thứ hạng tay đua (vị trí, mã tay đua, tên đầy đủ, đội đua, khoảng cách/thời gian, số vòng hoàn thành, điểm thưởng).
- **Nguồn trích dẫn (`sources`)**: Danh sách đường dẫn trang web thực tế (từ Google Search grounding đối với Cầu lông và tra cứu mở rộng) để người dùng kiểm chứng trực tiếp.

### Ánh xạ tương tác & Luồng trạng thái
- **Chọn môn / giải đấu**: Cập nhật tham số lọc đang hoạt động → gọi `/api/scores?sport=...&date=...` (ưu tiên cache máy chủ) → hiển thị khung xương khi chưa có dữ liệu → đổ danh sách nhóm theo giải đấu.
- **Chuyển ngày thi đấu**: Đổi định dạng `YYYYMMDD` gửi lên máy chủ để tải đúng lịch đấu/kết quả của ngày đã chọn (hoặc mùa giải hiện tại cho F1).
- **Lọc trạng thái (`Đang diễn ra` / `Sắp đá` / `Đã kết thúc` / `Yêu thích`)**: Lọc tức thì trên dữ liệu đã tải phía trình duyệt, hiển thị số lượng trận tương ứng bên cạnh tab.
- **Gắn sao yêu thích**: Bật/tắt mã trận hoặc mã giải trong `localStorage`, đồng bộ tức thì giữa bảng điểm, cột bên và tab `Yêu thích`.
- **Ô tìm kiếm nhanh**: Lọc ngay trên danh sách trận hiện có; nếu người dùng nhấn tìm trực tuyến cho đội bóng/giải đấu chưa có trên bảng, gọi `/api/search-scores` (Gemini + Google Search) để lấy kết quả thực tế kèm liên kết nguồn.
- **Ngăn chi tiết trận đấu**: Hiển thị chi tiết hiệp/set, thông tin sân đấu, nút sao chép tỉ số nhanh và đối với F1 hiển thị toàn bộ bảng phân hạng chặng đua.
- **Nút làm mới & Tự động cập nhật**: Bật/tắt chu kỳ 60 giây hoặc bấm thủ công để bỏ qua bộ đệm ngắn hạn và lấy dữ liệu mới nhất, hiển thị rõ mốc giờ cập nhật cuối cùng.

### Lưu ý kỹ thuật khi triển khai
- Sử dụng đầy đủ chế độ Sáng/Tối chuẩn Tailwind v4 (`@custom-variant dark (&:where(.dark, .dark *));`) để đảm bảo độ tương phản ở mọi thành phần.
- Toàn bộ lệnh gọi `@google/genai` (với `ai.interactions.create`, `model: "gemini-helium"`, `tools: [{ type: "google_search" }]`, `store: false`) chỉ đặt ở phía máy chủ thông qua biến môi trường `GEMINI_API_KEY`.
- Khi một nguồn dữ liệu trả về lỗi hoặc thiếu trận trong ngày, API trả về trạng thái lỗi minh bạch theo từng môn để giao diện hiển thị thông báo rõ ràng thay vì che giấu bằng dữ liệu giả.
