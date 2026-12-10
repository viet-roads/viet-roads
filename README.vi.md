# Viet Roads

**Game lái xe về Việt Nam, mã nguồn mở, do cộng đồng xây dựng.**

[English](README.md) | Tiếng Việt

> Đây là bản dịch tiếng Việt. Nếu có điểm nào khác với bản tiếng Anh thì **bản tiếng Anh ([README.md](README.md)) được ưu tiên**.

> **Trạng thái: pre-alpha, đang phát triển giai đoạn đầu.** Hiện chưa có bản chơi được. Hãy star hoặc watch repo để theo dõi tiến độ, và xem [CONTRIBUTING.vi.md](CONTRIBUTING.vi.md) nếu bạn muốn giúp sức.

---

## Viet Roads là gì?

Viet Roads là game lái xe miễn phí, mã nguồn mở, lấy bối cảnh Việt Nam. Dự án lấy cảm hứng từ các game như Euro Truck Simulator 2, nhưng được xây dựng công khai, bởi cộng đồng, dành cho những con đường Việt Nam.

Bạn sẽ bắt đầu với một chiếc **xe tải**. Các phiên bản sau hướng tới thêm **xe bus, xe khách và taxi**, cùng chế độ **tự do** để thong thả lái xe. Bản đồ được dựng **từng vùng một** từ dữ liệu thực tế và hiểu biết của cộng đồng, sau đó ghép lại dần cho đến khi phủ cả nước.

## Mục tiêu

- **Việt Nam là trên hết.** Đường thật, nút giao thật, giới hạn tốc độ thật, dựng từ dữ liệu mở và kiến thức người địa phương.
- **Chạy được trên máy yếu.** Đồ họa low-poly kiểu thời PS2 (như GTA: San Andreas) để laptop cũ và điện thoại Android cấu hình thấp vẫn chơi được. Máy mạnh có thêm các tùy chọn chất lượng cao hơn.
- **Do cộng đồng xây dựng.** Bạn không cần là lập trình viên mới giúp được. Dựng một vùng bản đồ, làm một model hay thử nghiệm một bản build đều là đóng góp.
- **Tự do và mở.** Code theo GPL-3.0, asset theo CC BY-SA 4.0.
- **Do con người làm.** Dự án không chấp nhận code do AI sinh ra. Xem [CONTRIBUTING.vi.md](CONTRIBUTING.vi.md).

## Tính năng dự kiến

Chưa có tính năng nào dưới đây được làm xong. Đây là danh sách hướng đi của dự án.

- Lái xe tải với cảm giác trọng lượng, hệ thống treo, số và phanh thuyết phục
- Xe bus, xe khách và taxi, mỗi loại có kiểu công việc riêng
- Chế độ lái tự do
- Bản đồ Việt Nam chia theo vùng, dựng từ dữ liệu OpenStreetMap cộng với chỉnh sửa của cộng đồng
- Ngày và đêm, thời tiết
- Công việc, hàng hóa và một hệ thống kinh tế đơn giản
- Điều khiển bằng bàn phím, tay cầm và cảm ứng
- Cài đặt đồ họa linh hoạt, từ điện thoại yếu đến PC mạnh
- Hỗ trợ mod

## Lộ trình

- [ ] **Giai đoạn 0:** repo, giấy phép, quy tắc đóng góp, project Godot trống
- [ ] **Giai đoạn 1:** một chiếc xe tải lái đã tay trên mặt phẳng, kể cả trên điện thoại Android cấu hình thấp
- [ ] **Giai đoạn 2:** quy trình biến dữ liệu OpenStreetMap thành đường lái được (thử trước với tuyến 5-20 km)
- [ ] **Giai đoạn 3:** bản demo công khai đầu tiên, có video và ảnh chụp màn hình
- [ ] **Giai đoạn 4:** ra mắt cộng đồng, vùng hoàn chỉnh đầu tiên, tài liệu định dạng gói vùng
- [ ] **Về sau:** thêm loại xe, kinh tế, giao thông AI, ghép vùng, mod

## Công nghệ

| | |
|---|---|
| Engine | [Godot](https://godotengine.org/) 4.7.x (bản standard, không phải .NET) |
| Ngôn ngữ | GDScript, thêm C++ (GDExtension) cho phần cần hiệu năng nếu cần |
| Renderer | Compatibility (OpenGL) để chạy được trên máy yếu |
| Dữ liệu bản đồ | [OpenStreetMap](https://www.openstreetmap.org/) |
| Nền tảng mục tiêu | Windows, Linux, Android |

## Bắt đầu (dành cho lập trình viên)

Khung dự án vẫn đang được dựng nên mục này sẽ được bổ sung dần. Hiện tại:

```bash
git clone https://github.com/viet-roads/viet-roads.git
cd viet-roads
git lfs install
git lfs pull
```

Sau đó, khi `project.godot` đã có trong repo, hãy mở nó bằng **Godot 4.7.2** (bản standard, không phải .NET).

## Đóng góp

Mọi hình thức giúp sức đều được chào đón: code, model 3D, texture, âm thanh, dữ liệu bản đồ, kiểm thử, tài liệu và dịch thuật. Vui lòng đọc [CONTRIBUTING.vi.md](CONTRIBUTING.vi.md) trước khi mở pull request. Tóm tắt:

- Pull request **không** được chứa code do AI sinh ra.
- Mỗi commit phải có chữ ký xác nhận (`git commit -s`) theo Developer Certificate of Origin.
- Hãy cư xử tử tế. Xem [CODE_OF_CONDUCT.vi.md](CODE_OF_CONDUCT.vi.md).

## Dữ liệu bản đồ và ghi nguồn

Dữ liệu đường và bản đồ lấy từ **OpenStreetMap**: © OpenStreetMap contributors, theo [Open Database License (ODbL)](https://www.openstreetmap.org/copyright). Các nguồn dữ liệu khác (nếu dùng) được liệt kê trong [LICENSE-ASSETS.md](LICENSE-ASSETS.md).

## Giấy phép

- **Code:** GNU General Public License v3.0, xem [LICENSE](LICENSE).
- **Asset** (model, texture, âm thanh và tương tự): Creative Commons Attribution-ShareAlike 4.0, xem [LICENSE-ASSETS.md](LICENSE-ASSETS.md), trong đó cũng có danh sách nguồn asset.
- **Dữ liệu bản đồ lấy từ OpenStreetMap** vẫn thuộc ODbL.

## Tuyên bố miễn trừ

Viet Roads là dự án độc lập. Dự án không liên kết hay được bảo trợ bởi SCS Software, bất kỳ hãng xe nào hoặc bất kỳ doanh nghiệp vận tải nào. Mọi tên sản phẩm, thương hiệu và logo thuộc về chủ sở hữu tương ứng. Xe và biển hiệu trong game dùng thiết kế riêng.

## Cộng đồng

- Issues và Discussions: ngay trên repo này
- Discord: _sắp có_

Tiếng Việt và tiếng Anh đều được dùng ở mọi nơi trong dự án.
