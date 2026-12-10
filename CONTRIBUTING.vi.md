# Đóng góp cho Viet Roads

[English](CONTRIBUTING.md) | Tiếng Việt

> Đây là bản dịch tiếng Việt. Nếu có điểm nào khác với bản tiếng Anh thì **bản tiếng Anh ([CONTRIBUTING.md](CONTRIBUTING.md)) được ưu tiên**.

Cảm ơn bạn đã muốn góp sức xây dựng Viet Roads. Dự án do các tình nguyện viên làm ra, và mọi đóng góp đều quý: code, model, texture, âm thanh, dữ liệu bản đồ, kiểm thử, tài liệu và dịch thuật.

Vui lòng đọc hết trang này trước khi mở pull request đầu tiên. Trang này được viết ngắn gọn có chủ đích, và giải thích những quy tắc mà chúng tôi coi trọng nhất.

## Các cách đóng góp

- **Dữ liệu bản đồ:** dựng hoặc cải thiện một vùng, đối chiếu đường với ngoài đời, bổ sung giới hạn tốc độ và biển báo.
- **Asset:** model 3D (xe, nhà, vật thể), texture, hiệu ứng âm thanh, nhạc.
- **Code:** gameplay, vật lý xe, giao diện, công cụ xử lý dữ liệu bản đồ, tối ưu hiệu năng.
- **Kiểm thử:** thử các bản build, đặc biệt trên máy cũ và điện thoại Android cấu hình thấp, rồi báo lại kết quả.
- **Tài liệu và dịch thuật:** hướng dẫn, bài viết, dịch giữa tiếng Anh và tiếng Việt.

Nếu bạn mới tham gia, hãy tìm các issue có nhãn `good first issue`.

## Trước khi bắt đầu

1. Xem các issue và pull request hiện có để tránh làm trùng.
2. Với việc lớn hơn một sửa lỗi nhỏ, hãy **mở issue trước** và mô tả điều bạn muốn làm. Làm vậy tránh mất công vô ích nếu ý tưởng không hợp với dự án.
3. Muốn dựng một vùng bản đồ mới? Hãy mở issue để "giữ chỗ", tránh hai người cùng dựng một khu vực.

## Chính sách về AI

**Chúng tôi không chấp nhận code do AI sinh ra.**

Pull request không được chứa code do công cụ AI tạo sinh viết ra, toàn bộ hay một phần. Điều này bao gồm mô hình ngôn ngữ lớn, trợ lý AI dạng chat, agent AI viết code và các công cụ AI sinh ra từng khối code cho bạn. Quy định áp dụng kể cả khi bạn đã xem lại hoặc sửa kết quả sau đó.

Những gì được phép:

- Công cụ lập trình mang tính xác định: trình biên dịch, linter, formatter, công cụ refactor và gợi ý tên (autocomplete) thông thường.
- Tự học. Bạn hỏi công cụ gì để hiểu một khái niệm là việc của bạn, miễn là code bạn nộp do chính bạn viết, không dán hay chỉnh sửa lại code do AI sinh ra.

**Asset:** quy tắc tương tự áp dụng cho model, texture và âm thanh. Chỉ nộp sản phẩm do chính bạn làm hoặc lấy từ nguồn có giấy phép tương thích, và không nộp asset do AI sinh ra.

<!-- QUYẾT ĐỊNH CỦA NGƯỜI QUẢN LÝ: đoạn về asset ở trên là mặc định chặt hơn. Nếu bạn quyết định cho phép asset do AI sinh ra, hãy sửa ở đây và trong CONTRIBUTING.md. -->

**Tài liệu và bản dịch** không thuộc phạm vi chính sách này, nhưng nên được người thành thạo ngôn ngữ đó xem lại.

**Vì sao?** Chủ yếu vì chưa rõ ràng về bản quyền và giấy phép của sản phẩm do AI sinh ra, và vì chúng tôi muốn một dự án do con người làm ra, nơi mọi người hiểu từng dòng mình bảo trì.

**Thực thi thế nào.** Chúng tôi không thể phát hiện chắc chắn code do AI sinh ra, nên chính sách này dựa vào sự trung thực của bạn. Việc ký xác nhận commit (xem bên dưới) là lời cam kết rằng bạn đã tuân thủ. Người bảo trì có thể yêu cầu bạn giải thích các phần trong thay đổi của mình. Đóng góp vi phạm sẽ bị đóng, và vi phạm lặp lại có thể bị cấm tham gia. Nếu không chắc một công cụ có thuộc diện bị cấm hay không, hãy hỏi trong pull request trước khi nộp.

## Developer Certificate of Origin (DCO)

Mỗi commit phải có dòng `Signed-off-by`. Khi thêm dòng này, bạn xác nhận [Developer Certificate of Origin 1.1](https://developercertificate.org/), tóm tắt là:

- Bạn là người viết ra đóng góp đó, hoặc có quyền nộp nó theo giấy phép của dự án; và
- Bạn hiểu rằng đóng góp cùng chữ ký của bạn là công khai và được lưu giữ vĩnh viễn.

Trong dự án này, chữ ký của bạn còn xác nhận rằng code của bạn **không có code do AI sinh ra**, như mô tả ở trên.

Ký bằng cách commit với `-s`:

```bash
git commit -s -m "Add handbrake to truck controls"
```

Quên ký? Sửa commit cuối bằng `git commit --amend -s --no-edit`. Muốn ký cả một nhánh: `git rebase --signoff main`.

Hãy dùng tên thật, hoặc tên bạn vẫn được biết đến, và email bạn kiểm soát. Địa chỉ `noreply` của GitHub cũng được.

## Thiết lập môi trường phát triển

1. Cài **Git** và **Git LFS**, rồi chạy `git lfs install` một lần.
2. Cài **Godot 4.7.2**, bản standard (không phải .NET).
3. Fork repo, clone bản fork của bạn rồi chạy `git lfs pull`.
4. Mở `project.godot` trong Godot.

Với công cụ bản đồ, bạn cũng cần **Python 3** và các gói trong `tools/requirements.txt` (khi tệp này có).

Dự án dùng renderer **Compatibility**. Vui lòng không dựa vào các tính năng chỉ có ở Forward+ cho gameplay hay bất cứ thứ gì game không thể thiếu.

## Quy trình pull request

1. Tạo nhánh từ `main`, ví dụ `feature/handbrake` hoặc `fix/road-gap`.
2. Mỗi pull request chỉ tập trung vào **một việc** và nên vừa phải.
3. Ký xác nhận mọi commit (`git commit -s`).
4. Viết mô tả rõ ràng: đã thay đổi gì, vì sao, và đã kiểm tra thế nào. Kèm ảnh chụp hoặc video ngắn nếu liên quan đến hình ảnh.
5. Nếu thay đổi có thể ảnh hưởng hiệu năng, hãy thử trên một thiết bị cấu hình thấp nếu có thể, và ghi lại kết quả đo.
6. Hãy kiên nhẫn và phản hồi khi được review. Người bảo trì review theo khả năng, vì ai cũng là tình nguyện viên.

**Thông điệp commit:** một câu tóm tắt ngắn ở thể mệnh lệnh (khoảng 70 ký tự trở xuống), ví dụ `Fix gap between road chunks`, sau đó cách một dòng trống rồi thêm chi tiết nếu cần.

## Quy ước code

- GDScript theo [hướng dẫn phong cách chính thức của GDScript](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html): `snake_case` cho hàm và biến, `PascalCase` cho class.
- Dùng kiểu tĩnh (static typing) khi hợp lý.
- Khuyến khích dùng [`gdtoolkit`](https://github.com/Scony/godot-gdscript-toolkit) (`gdformat` và `gdlint`).
- Ghi chú **vì sao** làm vậy, không ghi những điều hiển nhiên về **cái gì**.
- Giữ script và scene nhỏ gọn, đúng một nhiệm vụ.

## Yêu cầu về hiệu năng

Viet Roads phải chơi được trên máy yếu. Làm mức tham khảo, hãy nhắm tới:

| Hạng mục | Gợi ý |
|---|---|
| Xe người chơi | khoảng 3.000 đến 8.000 tam giác |
| Xe AI | khoảng 500 đến 2.000 tam giác |
| Nhà, cây, biển báo | vài trăm tam giác mỗi vật |
| Texture | 128 đến 512 px, gộp vào atlas khi có thể |
| Vật thể lặp lại (cây, cột điện, hàng rào) | dùng `MultiMesh` |
| Mesh | có LOD khi hữu ích |
| Bóng và ánh sáng | ưu tiên ánh sáng nướng sẵn hoặc vertex color; tính năng thời gian thực phải là tùy chọn |

Các con số này là gợi ý, không phải giới hạn cứng. Nếu cần vượt, hãy giải thích lý do trong pull request.

## Đóng góp dữ liệu bản đồ

- Dữ liệu đường lấy từ **OpenStreetMap (OSM)**. Nếu một con đường sai trong OSM, cách tốt nhất thường là **sửa ngay trên OSM**, vì điều đó có lợi cho mọi người. Sau đó tạo lại vùng.
- Các chỉnh sửa riêng cho game, không thích hợp đưa vào OSM, có thể lưu dưới dạng ghi đè (override) cạnh dữ liệu vùng.
- **Không dùng** Google Maps, các bản đồ độc quyền khác, hay ảnh vệ tinh từ nguồn cấm sử dụng, và không sao chép từ bản đồ có bản quyền. Vẽ theo nguồn mà giấy phép cho phép thì được; nếu phân vân, hãy hỏi.
- Hiểu biết địa phương rất quý: giới hạn tốc độ, mặt đường, biển báo, bố cục nút giao. Hãy cho chúng tôi biết bạn thấy gì và ở đâu.
- Định dạng gói vùng sẽ được mô tả trong `docs/`. Trong lúc chờ, hãy trao đổi qua issue trước khi bắt đầu một vùng mới.

## Đóng góp asset

- Làm asset **tự sáng tạo**, hoặc dùng nguồn **CC0, CC BY hoặc tương thích CC BY-SA 4.0**.
- Ghi tác giả, nguồn và giấy phép của từng asset vào [LICENSE-ASSETS.md](LICENSE-ASSETS.md).
- **Không dùng asset lấy từ game khác**, và không dùng tài liệu có bản quyền.
- **Không dùng thương hiệu, logo, nhãn hiệu thật**, và không làm model theo hãng xe hay doanh nghiệp vận tải thật. Hãy dùng thiết kế tự sáng tạo hoặc chung chung.
- Tuân theo các gợi ý về hiệu năng ở trên và quy ước đặt tên trong `docs/` khi có.

## Giấy phép cho đóng góp

- Code bạn đóng góp theo giấy phép **GPL-3.0**, giống dự án.
- Asset bạn đóng góp theo **CC BY-SA 4.0**, trừ khi có giấy phép tương thích khác được thống nhất và ghi trong `LICENSE-ASSETS.md`.
- Dữ liệu bản đồ lấy từ OpenStreetMap vẫn thuộc **ODbL**.

## Báo lỗi

Hãy mở một issue và cung cấp:

- Phiên bản game hoặc commit
- Hệ điều hành và thiết bị (với điện thoại: tên máy và phiên bản Android)
- Card đồ họa, nếu biết
- Điều bạn mong đợi, điều đã xảy ra, và các bước tái hiện lỗi
- Ảnh chụp, video hoặc log nếu hữu ích

## Giao tiếp

- Tiếng Anh và tiếng Việt đều được dùng trong issue, pull request và thảo luận.
- Hãy tử tế và tin vào thiện chí của nhau. Ai ở đây cũng là tình nguyện viên. Xem [Quy tắc ứng xử](CODE_OF_CONDUCT.vi.md).

Cảm ơn bạn đã cùng đưa những con đường Việt Nam vào game.
