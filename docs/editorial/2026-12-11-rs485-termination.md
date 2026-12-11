# Điện trở kết thúc RS-485: đặt ở đâu để tránh lỗi bus?

- Ngày biên tập: 11/12/2026, khung 10:00 giờ Việt Nam.
- Trạng thái: đã lưu nháp CMS, chưa xuất bản.
- CMS ID: `NEWS-1796958304452`.
- Slug: `rs485-dien-tro-ket-thuc-hai-dau-tuyen`.
- Chuyên mục: Kiến thức kỹ thuật
- Tác giả: DTPT Techs
- Tag: RS-485, Modbus RTU, Remote I/O
- SEO title: Điện trở kết thúc RS-485: đặt ở đâu để tránh lỗi bus?
- SEO description: Kiểm tra hai đầu tuyến RS-485, termination tích hợp và bias trước khi thêm điện trở. Có cách lập hồ sơ, thử trên bàn và đánh giá lỗi truyền thông.
- Mô tả ngắn: Thêm điện trở 120 Ω vào mọi thiết bị có thể làm bus RS-485 khó hoạt động hơn. Cách xác định đầu tuyến, tách termination khỏi bias và kiểm tra cấu hình trước khi triển khai.
- Đối chiếu 31 bài CMS và catalogue 98 thiết bị: không có nháp hoặc bài ngày 11/12. Bài COM 21/09 chỉ giới thiệu lựa chọn cổng; bài này đi sâu vào topology, tải điện trở và nghiệm thu đường truyền hai dây, không lặp lại bảng chuẩn COM.
- Nguồn đã đọc ngày 11/12: TI SLLA272D (Rev. D, 05/2021), Analog Devices/Maxim (19/11/2001), Modbus Serial Line V1.02 (20/12/2006), Advantech troubleshooting (23/10/2018). Đây là hướng dẫn kỹ thuật nền tảng, không gọi là tin mới hoặc kết quả thử nghiệm của DTPT. Nguồn và phạm vi từng nhận định ở cuối bài.
- Ảnh cover `/products/advantech-adam-4017-plus.jpg`, ảnh Advantech có sẵn trong catalogue đúng nhãn ADAM-4017+, 410 × 410. Dùng minh họa thiết bị RS-485, không suy ra vị trí jumper/termination bên trong. Sơ đồ gốc `docs/editorial/assets/2026-12-11-rs485-termination.svg` giải thích hai đầu cáp; không sao chép hình hoặc waveform hãng, không giả ảnh đo/thiết bị. Hình chỉ vẽ cặp tín hiệu, lược bỏ common/shield/nguồn và pinout. Media `/api/article-media/4273ec50-e7be-4df8-abdc-f0622fb63728`, WebP 720 × 760, đã xem PNG/WebP đủ nội dung.
- Tự biên tập và kiểm tra: 975 từ trước phần đọc thêm/nguồn, tính cả heading và chú thích; SEO title 53 ký tự, description 146 ký tự. Phép tính 120 Ω song song được ghi rõ là ví dụ giả định, không phải số đo. Phân biệt termination/bias và phạm vi hai dây; không đưa pinout, trị số bias hoặc giới hạn chiều dài chung cho mọi thiết bị.
- Ba test renderer đạt; helper `imageMarkdown`/`articleBlocks` xác nhận đúng một ảnh xen kẽ với alt/chú thích. Cover, media và hai URL nội bộ HTTP 200. API xác nhận đúng một nháp, nội dung từng trường khớp hồ sơ, `publishedAt` rỗng; hash của 31 bài trước giữ nguyên. Nháp chưa có trong API public/sitemap.
- Chặn QA: sau đăng nhập, một hộp thoại bảo mật Chrome yêu cầu người dùng xử lý, chặn mở trình sửa/xem trước. Chưa hoàn tất desktop/mobile hoặc xuất bản; không coi việc đã xem asset/đọc DOM danh sách là đã kiểm tra renderer thực tế. Không lưu thay đổi qua UI, không bấm xuất bản hoặc tự xử lý hộp thoại. Giữ ID/slug/media này để tiếp tục sau khi người dùng xử lý; không tạo lại nháp hoặc upload trùng. Trước đăng phải rà nguồn/nội dung, xem trước desktop/mobile, đặt ngày xuất bản thực tế, kiểm tra public/ảnh/metadata/canonical/sitemap sau cache.
- Payload, baseline hash, preflight, PNG/WebP trung gian và validation tại `work/editorial-20261211/` ngoài Git; không lưu token, mật khẩu hoặc session. Source SVG duy trì trong docs, media public lưu PostgreSQL `article_media`. Không đổi ứng dụng, seed hoặc catalogue nên không cần full build ứng dụng.

## Nội dung CMS

Một tuyến RS-485 đọc được vài thiết bị nhưng chập chờn khi nối thêm nút chưa chắc thiếu điện trở. Nếu mọi thiết bị đều bật termination, bộ phát có thể phải chịu tải quá nặng. Câu hỏi cần trả lời là: hai đầu vật lý của tuyến nằm đâu, và những điện trở nào đã nối vào cặp tín hiệu?

Bài áp dụng cho bus RS-485 hai dây bán song công, đặc biệt hệ Modbus RTU. Mạng bốn dây, bộ lặp và thiết bị có cơ chế kết thúc tự động cần manual riêng. Ảnh đại diện là ADAM-4017+ từ catalogue DTPT, nguồn Advantech; không thể hiện mạch termination bên trong.

## 1. Vẽ tuyến cáp trước khi đếm điện trở

Theo hướng dẫn TI [1], cấu trúc bus dùng một tuyến cáp chính, các nút nối bằng nhánh ngắn. Đầu tuyến là điểm cuối của cáp, không phải thiết bị có địa chỉ nhỏ nhất hay mặc định là master. Master nằm giữa tuyến vẫn là một nút ở giữa.

Đánh dấu trên bản vẽ từng đoạn cáp, nhánh rẽ, bộ chuyển đổi và hai điểm cuối. Ghi mã cáp cùng trở kháng đặc tính trong datasheet. Đừng nhầm thông số này với điện trở dây dẫn đo bằng đồng hồ.

Nếu cáp tỏa hình sao qua các nhánh dài, thêm điện trở ở từng nhánh không tự biến nó thành bus đúng thiết kế. Analog Devices minh họa cả lỗi nhiều cáp song song và nhánh quá dài [2]. Cần xem lại topology hoặc phương án phân đoạn trước.

## 2. Khớp điện trở với cáp và vị trí

Điện trở kết thúc hạn chế phản xạ ở đầu đường truyền. Với kiểu kết thúc song song thông dụng, TI nêu điện trở phải khớp trở kháng đặc tính của cáp; tuyến cáp 120 Ω thường dùng một điện trở 120 Ω tại mỗi đầu [1]. Đây không phải lệnh gắn 120 Ω cho mọi mạng serial.

![Sơ đồ RS-485 hai dây: hai điện trở RT ở hai đầu cáp, master ở giữa tuyến](</api/article-media/4273ec50-e7be-4df8-abdc-f0622fb63728> "Minh họa nguyên lý: DTPT Techs, theo \[1\]–\[3\]. Chỉ vẽ cặp tín hiệu, không phải sơ đồ chân thiết bị; RT khớp cáp, thường 120 Ω với cáp 120 Ω phù hợp.")

Một điện trở ở giữa tuyến vẫn để lại đoạn cáp phía sau chưa kết thúc đúng, như ví dụ của Analog Devices [2]. Với Modbus hai dây, hướng dẫn V1.02 yêu cầu kết thúc gần hai đầu bus và không đặt trên nhánh rẽ [3]. Kiểm tra cả điện trở tích hợp trong bộ chuyển đổi trước khi mua linh kiện ngoài.

Ví dụ giả định chỉ gồm các điện trở mắc song song: hai điện trở 120 Ω tạo tải tương đương 60 Ω; bốn điện trở tạo 30 Ω. Phép tính minh họa vì sao bật thêm termination làm tăng tải, không phải số đo nghiệm thu của một hệ thực.

## 3. Tách termination khỏi bias

Bias tạo trạng thái xác định khi đường truyền không có bộ phát hoạt động; termination xử lý phản xạ. Modbus V1.02 yêu cầu tài liệu thiết bị nêu có cần hoặc tích hợp polarization hay không; nếu cần bias cho bus, thực hiện tại một vị trí cho toàn tuyến [3].

Vì vậy, lập hai cột riêng trong hồ sơ: termination và bias, mỗi cột có giá trị, trạng thái bật/tắt và vị trí cấu hình. Không sao chép giá trị bias từ hệ khác: Advantech lưu ý nó phụ thuộc termination và tải các nút [4]. Khả năng failsafe tích hợp cũng phải xác nhận theo thiết bị [1].

Đừng dùng điện trở để chữa mọi timeout. Cần loại trừ sai tham số truyền, địa chỉ trùng, dây tín hiệu đảo hoặc điều khiển chiều truyền không phù hợp. Advantech còn chỉ ra thời gian chuyển từ phát sang nhận có thể làm mất phần trả lời [4].

## 4. Kiểm tra trên bàn, mỗi lần một thay đổi

Trước khi đổi dây hoặc jumper, chụp trạng thái ban đầu và lưu cấu hình. Chỉ thử trong hệ đã được phép tách khỏi quá trình; ngắt và kiểm soát các nguồn theo quy trình an toàn. Không đo điện trở trên bus đang cấp điện hoặc tháo dây của dây chuyền đang chạy.

- Dựng cấu hình mẫu với cáp, bộ chuyển đổi và thiết bị dự kiến dùng; thống nhất tham số truyền, địa chỉ, bản tin đọc và timeout theo manual.
- Đối chiếu hai đầu cáp, termination tích hợp và cấu hình bias với bản vẽ; sửa một điểm mỗi lần, ghi rõ trước/sau.
- Chạy chuỗi yêu cầu đọc không điều khiển cơ cấu chấp hành; lưu số yêu cầu, phản hồi hợp lệ, timeout và lỗi CRC trong thời gian thử đã thống nhất.
- Mở rộng tới topology, chiều dài và tải dự kiến; kiểm tra lại sau khởi động, lưu cấu hình đạt và cách khôi phục trạng thái ban đầu.

Đọc được một giá trị chưa chứng minh đường truyền ổn định. Nếu lỗi còn xuất hiện, người có chuyên môn cần kiểm tra dạng sóng bằng đầu đo phù hợp; không kẹp mass máy hiện sóng tùy tiện vào bus. Không tăng timeout mãi để che lỗi vật lý.

## 5. Đưa hồ sơ tuyến vào yêu cầu báo giá

Gửi nhà cung cấp bản vẽ, mã cáp, chiều dài/nhánh, số nút, tốc độ, model và firmware. Yêu cầu xác nhận termination/bias tích hợp, cách cấu hình, vị trí cần kết thúc và giới hạn của bộ chuyển đổi.

Chốt cả tiêu chí chấp nhận lỗi truyền, bản tin thử, thời lượng nghiệm thu và bộ cấu hình bàn giao. Chi phí tích hợp cần tính công sửa tuyến, đo kiểm, tài liệu và thời gian dừng đã được duyệt; một điện trở rẻ không thay thế được những phần việc đó.

## Đọc thêm tại DTPT

Chọn chuẩn và chế độ từng cổng COM trên Panel PC: https://dtpt.shop/tin-tuc/cong-com-panel-pc-rs232-rs485-can-chot-gi

Module RS-485 trong catalogue, cần đối chiếu manual của cấu hình giao: https://dtpt.shop/san-pham/advantech-adam-4017-plus-8ai-modbus

## Nguồn đối chiếu

[1] Texas Instruments, The RS-485 Design Guide, SLLA272D, Rev. D, 05/2021, mục 3, 6 và 7. https://www.ti.com/lit/an/slla272d/slla272d.pdf

[2] Analog Devices/Maxim, Guidelines for Proper Wiring of an RS-485 (TIA/EIA-485-A) Network, 19/11/2001; mục termination, sai vị trí và nhánh dài. https://www.analog.com/en/resources/technical-articles/rs485-cable-specification-guide--maxim-integrated.html

[3] Modbus Organization, Modbus over Serial Line V1.02, 20/12/2006, mục 3.4.5–3.4.6. https://www.modbus.org/file/secure/modbusoverserial.pdf

[4] Advantech, RS-485 Troubleshooting Guide, 23/10/2018; tải termination, bias và turnaround delay. https://www.advantech.com/en-sg/resources/white-papers/a64b5aa5-c4e8-47df-8559-4abe2063681e
