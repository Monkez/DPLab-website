# Trạng thái dự án dành cho AI agent

> Cập nhật: 28/10/2026

## Quyết định cố định

- Thương hiệu: **DTPT Techs**.
- Slogan hiện tại: **Thiết bị đo lường và tự động hóa**
- Không mô tả DTPT Techs như dịch vụ order/nhập hộ. Nội dung công khai nhấn mạnh công nghệ, chất lượng, giá trị đầu tư, uy tín và hỗ trợ kỹ thuật.
- Catalogue có giỏ hàng với hai lựa chọn báo giá/đặt đơn. Đặt đơn nhận thông tin giao hàng; nhân viên xác nhận giá, phí ship và lịch giao trước khi thực hiện.

## Giỏ hàng và đặt đơn 02/10/2026

- Nút sản phẩm là “Thêm vào giỏ”; giữ giỏ/cấu hình qua reload bằng khóa localStorage cũ `dtpt_quote_items`.
- API mới `POST /api/orders` kiểm tra giỏ không rỗng, họ tên, sđt và địa chỉ. Lưu trong bảng `quotes` JSONB cùng báo giá, phân biệt `requestType`, mã ORD và snapshot giá/cấu hình từ server; không cần migration/reset.
- Admin “Báo giá & đơn hàng” hiển thị địa chỉ, email, cấu hình và giá lúc gửi; giữ quyền `quotes.view`/`quotes.manage`.
- Tạm tính chưa gồm phí ship; giá liên hệ hiện “Chờ báo giá”. Chỉ báo đã thêm đơn sau khi lưu API; lỗi giữ form/giỏ. Không có API thì đặt đơn tạm ngưng, báo giá vẫn soạn email.

## Quy ước nội dung

- Viết trực tiếp về thiết bị, công việc và điều kiện cung cấp; tránh khẩu hiệu chung chung, câu đối ngắn và tự nhận uy tín/chất lượng khi thiếu bằng chứng.
- Migration `storefront_copy_20260917` chỉ thay câu mẫu cũ khớp chính xác; giữ nội dung chủ website đã sửa khác và các cài đặt còn lại.

## Cải tiến hành trình khách hàng 17/09/2026

- Danh mục seed 89 model, thêm MEAN WELL HDR-60-24 giá liên hệ; 8 model nổi bật được chọn lại theo nhóm ứng dụng, vẫn sửa được qua CMS.
- Pháp nhân và liên hệ do chủ website xác nhận: CÔNG TY TNHH DTPT-TECHS, 0110774870; 0903463185; dtpttechs@gmail.com; ĐKKD tại tầng 4, 146 Trần Vỹ, Phú Diễn, Hà Nội.
- Có trang `/huong-dan-mua-hang`, tìm kiếm không dấu/mobile, lọc thương hiệu/ngân sách, form tư vấn không cần chọn sản phẩm; họ tên/điện thoại bắt buộc, email/đơn vị tùy chọn. Offline chỉ soạn email và giữ danh sách.
- Mật khẩu tạo/đổi tài khoản không còn tối thiểu 10 ký tự; không rỗng khi tạo, để trống khi sửa để giữ mật khẩu cũ.
- Hai migration một lần cập nhật liên hệ/nội dung danh mục và thứ tự/nổi bật. Giữ version catalogue v5 để tránh cơ chế reset dữ liệu cũ.
- Xem `docs/vietnam-market-and-customer-audit.md` cho cơ sở thị trường, kiểm thử và giới hạn.

## Trạng thái triển khai

- Đã thay taxonomy laptop bằng 8 ngành hàng công nghiệp. Catalogue v5 hiện có 88 model, đúng 11 sản phẩm cho từng ngành hàng; mỗi model có ảnh thực tế/ảnh series, thông số và nguồn giá nội bộ.
- Đã bổ sung nhánh `Panel PC & HMI` với QY-P8156, BE-PX09 và Axiomtek GOT315A-ELK-WCD ở ba mức cấu hình/độ bền.
- Đã mở rộng Advantech ADAM-4000/6000, Seeed edge AI, Hikrobot machine vision, LiDAR Trung Quốc, camera nhiệt, PUSR, RIGOL/SIGLENT và Delta Automation; backend seed chuyển sang `dtpt-industrial-v5-88-products`.
- 70 model mở rộng dùng chung dữ liệu frontend/backend tại `backend/src/catalogExpansion.js`; tổng số ID và slug đã được kiểm tra duy nhất.
- Mega-menu `Lĩnh vực` có vùng hover nối và thời gian đóng trễ để con trỏ đi từ nút xuống bảng menu không bị mất trạng thái.
- Đã thay giao diện trang chủ, catalogue, chi tiết, RFQ và admin.
- Backend dùng bảng `quotes`, sinh ID phía server, kiểm tra product ID/số lượng và không còn credential mặc định hard-code.
- Frontend build, lint và QA trình duyệt desktop/mobile đã đạt ngày 21/08/2026.
- Kiến trúc production mục tiêu đã chuyển hoàn toàn sang Railway: service `frontend`, service `backend` và service `Postgres`; không dùng Vercel/Render sau khi cutover hoàn tất.
- Domain mục tiêu: `https://www.dtpt.shop` cho frontend và `https://api.dtpt.shop` cho backend. Frontend cần build-time variable `VITE_API_URL=https://api.dtpt.shop`.
- Frontend Railway dùng Root Directory `/`; backend dùng `/backend`. Catalogue mở rộng được đặt trong backend và frontend import trực tiếp, giúp backend deploy độc lập mà không nhân đôi dữ liệu.
- Giá trên giao diện là giá bán tại Việt Nam đã gồm VAT; không hiển thị giá gốc hay công thức lợi nhuận. Giá nội bộ ưu tiên thị trường VN, nếu chưa có thì dùng landed cost + lợi nhuận 15% + VAT dự phòng. Chi tiết nằm tại `docs/catalog-data-sources.md`.
- Dịch vụ Vercel/Render cũ phải được giữ nguyên đến khi dữ liệu PostgreSQL đã chuyển, Railway checks đạt và DNS ổn định; sau đó mới tắt để có đường rollback.
- Admin đã được nâng thành CMS chuyên sâu: CRUD/ẩn hiện sản phẩm, tag, giá, thông số, ảnh, SEO; quản lý ngành hàng/phân nhóm; sửa logo, slogan, liên hệ và toàn bộ nội dung chính; chỉnh màu, kiểu thẻ và công tắc hiển thị từng khu vực.
- Taxonomy storefront lấy từ `settings.categories`. Settings cũ được merge sâu với mặc định ở cả frontend và backend, không cần migration JSONB.
- Backend đã thêm validation tối thiểu cho product/settings và allow-list CORS cho `dtpt.shop` / `www.dtpt.shop`.
- CMS mới đã deploy production trên `https://www.dtpt.shop/admin` từ commit `2152993`; frontend và backend đều đã qua health/bootstrap check.
- Tab `Thương hiệu` hỗ trợ chọn favicon riêng cho tab trình duyệt, độc lập với logo header/footer.
- Admin đã có RBAC phía backend và tab `Tài khoản`: root lấy từ Railway, role preset/quyền tùy chỉnh, tạo/sửa/đặt lại mật khẩu/khóa/xóa tài khoản phụ. Schema `admin_users` tự migration, quyền được kiểm tra lại từ database ở mỗi request.
- Login admin không reload document; frontend refresh bootstrap trực tiếp sau khi lưu token để tránh quay lại form đăng nhập do race condition session.
- Đã sửa async route wrapper chuyển tiếp Express `next`, tránh lỗi 500 trên `/api/admin/me` và `/api/admin/users` khi RBAC middleware cho phép request.
- Đã bổ sung CMS Tin tức: bảng `articles`, 3 bài seed, danh sách/chi tiết public, bài nổi bật ở trang chủ, CRUD admin và quyền `articles.manage`.
- Hero trang chủ có CTA `Tin tức` riêng; header và khối bài viết cuối trang cũng đều dẫn tới `/tin-tuc` trên desktop/mobile.
- Header desktop giữ cùng lưới 1180px với body, dùng logo/menu/tìm kiếm/CTA dạng gọn và khóa nhãn một dòng; dưới 1120px tự chuyển sang menu mobile.
- SEO kỹ thuật có canonical, Open Graph/Twitter, JSON-LD Organization/Product/Article và sitemap động từ PostgreSQL. Frontend server chèn metadata vào HTML trước khi trả crawler; hướng dẫn Search Console tại `docs/seo-and-news-guide.md`.
- Có `check-seo.bat [frontend-url]` để kiểm tra HTTP, title, description, canonical, JSON-LD, robots và sitemap sau deploy.
- Ngày hiển thị trên storefront/admin được chuẩn hóa `dd/mm/yyyy` theo múi giờ Việt Nam; giá trị ngày trong form và API vẫn dùng ISO.
- Admin có dashboard `Lưu lượng` chuyên sâu: so sánh kỳ trước, lượt xem/người/phiên, tỷ lệ thoát, thời gian phiên, xu hướng ngày, trang/sản phẩm, nguồn, UTM, thiết bị, trình duyệt, hệ điều hành, khung giờ và lượt xem gần đây. Tracking không lưu IP và loại trừ `/admin`; root/owner có nút xác nhận để xóa toàn bộ dữ liệu lưu lượng.

## File cần đọc

- `docs/ke-hoach-chuyen-doi-dtpt-techs.md`
- `docs/technical-implementation.md`
- `docs/catalog-data-sources.md`
- `docs/deploy-railway.md`
- `docs/seo-and-news-guide.md`
- `README.md`

## Việc nên làm tiếp

- Xin media kit/quyền sử dụng ảnh trực tiếp từ hãng hoặc nhà phân phối trước khi chạy quảng cáo/brochure.
- Xác nhận giá, VAT, bảo hành và lead time trong từng báo giá; giá website chỉ là ngân sách tham khảo.
- Bổ sung email thông báo RFQ và CRM ở giai đoạn sau.
- Thực hiện checklist cutover Railway trong `docs/deploy-railway.md`; chưa được ghi nhận là production cho tới khi người dùng hoàn tất tạo service, secrets và DNS trên tài khoản Railway.

## 14/09/2026 — Ảnh trong bài

- Bổ sung chèn nhiều ảnh tại con trỏ Markdown, sửa/thay/xóa riêng từng ảnh, alt/caption, preview chung renderer public; giữ cover và bài cũ.
- `article_media` BYTEA lưu ảnh WebP bằng PostgreSQL, tự tạo bảng khi boot; POST cần articles.manage, GET công khai. Không xóa media khi xóa bài. Backend cần sharp và phải deploy trước frontend.
- Build/lint/unit và tích hợp PostgreSQL local đã kiểm tra. Dữ liệu QA riêng, không dùng production. Chưa xác minh triển khai Railway lần này.

## Production xác minh 18/09/2026

- Railway project DTPT-XuatNhapKhau (141c25ae-8dd2-4ddf-8afa-241cbc3f0992), environment production. Frontend fontend-dtpt-shop phục vụ https://dtpt.shop; backend backend-dtpt-shop tại https://dtpt-shop-production.up.railway.app. Cả hai tự deploy qua GitHub. Đây là địa chỉ thực tế, khác các domain mục tiêu trong hướng dẫn cũ.
- API health/bootstrap đã trả 200 với catalogue SBC mới. Không dùng api.dtpt.shop/www.dtpt.shop để kết luận site lỗi.
- Catalogue 98 model, 9 cấu hình SBC; giá 7 cấu hình giảm 10% theo chủ website, 2 ROCK 5B giữ liên hệ. Migration embedded_prices_20260918_10pct chạy một lần, giữ trường nội dung khác và chỉnh sửa giá CMS về sau.

## 18/09/2026 — Tùy chọn sản phẩm

- Generic variants (tối đa 6 loại/100 cấu hình) trong JSON sản phẩm: options, giá, model, trạng thái, ảnh và thông số. Admin sửa trong trang sản phẩm; danh mục hiển thị giá thấp nhất, detail yêu cầu chọn đủ tùy chọn.
- Seed 98 bản ghi/93 hiển thị: gom Pi 5, Orange Pi 5 Plus, ROCK 5B. Migration product_variants_20260918 trong transaction giữ dữ liệu CMS; 5 bản ghi cũ draft + redirectTo. Không bump catalogVersion vì sẽ reset catalogue.
- RFQ dùng khóa productId + variantId, lưu nhãn/model snapshot từ server; tự ánh xạ ID cũ. Link slug cũ 301 đến trang chung + query variant, canonical trang chung.
- QA local: lưu giá cấu hình qua admin/API, chọn RAM + màu sắc trên mobile không tràn, gửi RFQ hai cấu hình và đọc lại đúng hai dòng. 27 test, lint và build đạt. Production đã chạy migration thành công: API trả 3 dòng gộp và đủ 8 cấu hình với giá cũ; frontend chọn Pi 5 2 GB trả 2.187.000 ₫. Link Pi 5 8 GB chuyển 301 sang trang chung và chọn đúng SBC-102.

## 25/09/2026 — Biên tập chuyên sâu

- Chuẩn nội dung định kỳ tăng lên khoảng 700–1.000 từ, yêu cầu luận điểm, nguồn sơ cấp, phân tích tác động/đánh đổi và checklist thực hành; không kéo dài bằng nội dung lặp.
- Đã xuất bản bài `docs/editorial/2026-09-25-gige-vs-usb3-vision.md` về GigE Vision 3.0 và cách chọn GigE/USB3 tại `/tin-tuc/gige-vision-hay-usb3-vision-camera-cong-nghiep` (CMS `NEWS-1790305948369`). Đã kiểm tra API công khai, URL, ảnh cover, canonical, sitemap, metadata, JSON-LD và giao diện desktop/mobile; không thêm vào seed production.

## 28/09/2026 — Hướng dẫn chọn nguồn 24VDC cho Panel PC

- Đã xuất bản bài `docs/editorial/2026-09-28-panel-pc-24v-power-supply.md` tại `/tin-tuc/chon-nguon-24vdc-cho-panel-pc` (CMS `NEWS-1790564826425`). Bài dùng ví dụ thông số Axiomtek GOT315A-ELK-WCD và MEAN WELL HDR-60-24 để giải thích tải cực đại, dòng khởi động, suy giảm theo nhiệt, sụt áp và bảo vệ nhánh.
- Đã kiểm tra API công khai, URL, ảnh cover, canonical, sitemap, metadata, robots, JSON-LD Article và giao diện desktop/mobile; không thêm vào seed production.

## 30/09/2026 — Windows on Arm cho Panel PC

- Đã xuất bản bài `docs/editorial/2026-09-30-arm-panel-pc-windows-ltsc.md` tại `/tin-tuc/panel-pc-arm-windows-11-ltsc-co-thay-duoc-x86` (CMS `NEWS-1790737511005`). Bài phân tích TPC-200W/QCS6490, tách ứng dụng x86/x64 được giả lập khỏi yêu cầu driver Arm64 và đưa checklist pilot trước khi thay Panel PC x86.
- Cover dùng ảnh TPC-200W chính thức tải vào `article_media`. Frontend và SEO server đã sửa để phân giải đường dẫn `/api/article-media/...` qua backend; build, lint và 27 test đạt. Production đã kiểm tra API, URL, cover, canonical, sitemap, metadata, JSON-LD cùng giao diện desktop/mobile; không thêm vào seed production.

## 05/10/2026 — Chọn máy hiện sóng theo phép đo

- Đã xuất bản docs/editorial/2026-10-05-oscilloscope-selection.md — https://dtpt.shop/tin-tuc/chon-may-hien-song-bang-thong-lay-mau-bo-nho (CMS NEWS-1791169835830).
- Nguồn sơ cấp Keysight/Tektronix; ảnh RIGOL DHO804 từ catalogue có alt/chú thích, không dùng như kết quả thử nghiệm.
- Lưu nháp, kiểm tra renderer desktop/mobile rồi xuất bản qua API có quyền `articles.manage`; API public trả đúng một bản ghi.
- Đã kiểm tra URL/ảnh HTTP 200, canonical, sitemap, metadata server sau cache và JSON-LD Article; kiểm thử renderer ảnh đạt. Không thêm seed hoặc thay đổi dữ liệu CMS khác.

## 07/10/2026 — Chọn ống kính machine vision

- Đã xuất bản `docs/editorial/2026-10-07-machine-vision-lens-selection.md` tại https://dtpt.shop/tin-tuc/chon-ong-kinh-machine-vision-fov-tieu-cu-khoang-cach (CMS `NEWS-1791342692911`).
- Bài 1.000 từ, nguồn Edmund Optics/Basler; ví dụ FOV/tiêu cự và mật độ pixel là phép tính giả định, không gán cho model trong ảnh. Tái sử dụng ảnh Hikrobot và VA Imaging trong catalogue, có nguồn/chú thích; không tạo benchmark hoặc xác nhận cấu hình từ ảnh.
- Đã kiểm tra nháp CMS desktop/mobile, renderer ảnh, API public đúng một bản ghi, URL/hai ảnh HTTP 200, title/description server, Article schema/ngày, canonical hiện hành `https://dtpt.shop` và sitemap. Giữ nguyên 12 bài CMS khác; không thêm seed, reset DB hay lưu thông tin đăng nhập.

## 09/10/2026 — Độ tin cậy dữ liệu MQTT

- Đã xuất bản `docs/editorial/2026-10-09-mqtt-data-reliability.md` tại https://dtpt.shop/tin-tuc/mqtt-qos-1-chong-mat-du-lieu-nha-may (CMS `NEWS-1791531139817`), lúc 14:35 giờ Việt Nam cho lượt 10:00 bị trễ; lượt 09:00 đã được kiểm tra riêng.
- Bài 997 từ, đối chiếu OASIS/AWS/Eclipse Mosquitto; phân biệt PUBACK với lưu ứng dụng, bộ đệm gateway với phiên broker, xử lý trùng và nghiệm thu phục hồi. Ví dụ 3 MB chỉ tính payload giả định, không gán cho model trong ảnh. Dùng ảnh USR-M300/USR-G806W sẵn có, ghi nguồn và giới hạn minh họa.
- Nháp và bài công khai đã kiểm tra desktop/mobile, ảnh/chú thích, API, URL, metadata server, canonical hiện hành, Article schema và sitemap; ba test renderer đạt. Giữ nguyên 13 bài khác, không thêm seed/reset DB hay lưu credential.

## 12/10/2026 — Chọn USB DAQ theo phép đo nhiều kênh

- Đã xuất bản `docs/editorial/2026-10-12-usb-daq-selection.md` tại https://dtpt.shop/tin-tuc/chon-usb-daq-toc-do-tung-kenh-do-chinh-xac (CMS `NEWS-1791774664193`), lúc 10:13 giờ Việt Nam.
- Bài 995 từ, đối chiếu tài liệu NI; phân biệt tốc độ tổng/từng kênh, độ phân giải/sai số, đầu vào và ghi liên tục. Ví dụ tính toán có điều kiện, không gán cho model trong ảnh SMACQ USB-3300 series; giữ giới hạn xác minh trong hồ sơ biên tập.
- Nháp và bài công khai đã kiểm tra desktop/mobile, ảnh/chú thích, API, URL, metadata server sau cache, canonical hiện hành, Article schema và sitemap; ba test renderer đạt. Giữ nguyên 14 bài khác, không thêm seed/reset DB hay lưu credential.

## 14/10/2026 — Hợp tác OPC UA FX và TSN

- Đã xuất bản `docs/editorial/2026-10-14-opc-ua-fx-tsn.md` tại https://dtpt.shop/tin-tuc/opc-ua-fx-tsn-hop-tac-moi-mang-nha-may (CMS `NEWS-1791947069055`), lúc 10:08 giờ Việt Nam.
- Bài 998 từ, đối chiếu thông cáo OPC Foundation/Avnu và tài liệu IEEE; tách mục tiêu hợp tác khỏi chứng nhận thiết bị, phân tích yêu cầu đầu cuối và checklist pilot. Hai ảnh catalogue có nguồn/giới hạn minh họa, không khẳng định hỗ trợ TSN/FX từ ảnh.
- API, URL, ảnh, metadata server, canonical, Article schema, sitemap và DOM/AX desktop/mobile đã kiểm tra; ba test renderer đạt. Công cụ screenshot lỗi, giới hạn rà giao diện bằng ảnh chụp được ghi trong hồ sơ. Giữ nguyên 15 bài khác; không thêm seed/reset DB hoặc lưu credential.

## 16/10/2026 — Đọc thông số tầm đo LiDAR

- Đã xuất bản `docs/editorial/2026-10-16-lidar-range.md` tại https://dtpt.shop/tin-tuc/chon-lidar-tam-do-do-phan-xa-muc-tieu (CMS `NEWS-1792120282677`), lúc 10:12 giờ Việt Nam; rút gọn tiêu đề lúc 10:14, giữ ngày xuất bản.
- Bài 992 từ, nguồn Livox/Benewake; phân biệt tầm cắt và tầm theo phản xạ, điều kiện đo sai số, FOV/thời gian tích lũy, vùng gần và nghiệm thu. Hai ảnh hãng mới lưu qua `article_media`; ảnh TF03 ghi rõ series. Không dùng ảnh catalogue mang nhãn MID-360 để minh họa đúng model Mid-360S.
- Nháp/bài công khai desktop/mobile đã rà bằng screenshot và DOM; ba test renderer, API, URL, ảnh, metadata sau cache, canonical, Article schema và sitemap đạt. Giữ nguyên 16 bài khác; không thêm seed/reset DB hoặc lưu credential.

## 19/10/2026 — Raspberry Pi Smart Display Module

- Đã xuất bản `docs/editorial/2026-10-19-raspberry-pi-sdm.md` tại https://dtpt.shop/tin-tuc/raspberry-pi-smart-display-module-man-hinh-nha-may (CMS `NEWS-1792378847730`), lúc 10:01 giờ Việt Nam.
- Bài 997 từ, tin mở bán 29/09 kết hợp phân tích lựa chọn SDM/máy rời, tương thích khe/tín hiệu, phần mềm, pilot và vòng đời. Nguồn Raspberry Pi/Intel; một ảnh từ tài liệu Raspberry Pi CC BY-SA 4.0 lưu qua `article_media`, ghi nguồn/giấy phép. Không khẳng định tồn kho hoặc thử nghiệm DTPT.
- Nháp/bài công khai desktop/mobile đã rà bằng screenshot và DOM; ba test renderer, API, URL, ảnh, metadata server sau cache, canonical, Article schema và sitemap đạt. Giữ nguyên 17 bài khác; không thêm seed/reset DB hoặc lưu credential.

## 21/10/2026 — Kế hoạch vòng đời Xavier NX

- Đã xuất bản `docs/editorial/2026-10-21-jetson-xavier-lifecycle.md` tại https://dtpt.shop/tin-tuc/jetson-xavier-nx-eol-du-phong-hay-chuyen-orin (CMS `NEWS-1792556715537`), lúc 11:26 giờ Việt Nam cho lượt 10:00 chạy muộn.
- Phân tích dự phòng/chuyển Orin theo thông báo NVIDIA 13/05 và tình trạng J20 của Seeed; phân biệt hạn nhận đơn, giao cuối, bộ máy và phần mềm. Hai ảnh series từ Seeed Wiki CC BY-SA 4.0, ghi nguồn/giới hạn cấu hình; không suy ra tồn kho hoặc thử nghiệm DTPT.
- Nháp/bài công khai desktop/mobile đã rà bằng screenshot và DOM; ba test renderer, API, URL, hai ảnh, metadata server sau cache, canonical, Article schema và sitemap đạt. Giữ nguyên 18 bài khác; không thêm seed/reset DB hoặc lưu credential.
- `work/editorial-20261021/` là dữ liệu tạm do agent tạo (hai ảnh nguồn và snapshot bài public); thao tác dọn bị bộ kiểm tra công cụ chặn, giữ ngoài commit.

## 23/10/2026 — Ghép đầu vào vòng dòng 4–20 mA

- Đã xuất bản `docs/editorial/2026-10-23-current-loop-input.md` tại https://dtpt.shop/tin-tuc/vong-dong-4-20ma-chon-module-analog-input (CMS `NEWS-1792724828822`), lúc 10:09 giờ Việt Nam.
- Nguồn NI/TI/Fluke; tập trung nguồn vòng, tải, cách ly, quy đổi và thử trên bàn. Dùng ảnh catalogue ADAM-4017+ và hình ngân sách điện áp giả định do DTPT biên tập; SVG duy trì tại `docs/editorial/assets/2026-10-23-loop-voltage-budget.svg`, ảnh public lưu qua `article_media`. Không gán ví dụ 250 Ω cho ADAM.
- Ba test renderer, nháp/public desktop/mobile bằng screenshot/DOM, API, URL, ảnh, metadata server sau cache, canonical, Article schema và sitemap đạt. Giữ nguyên 19 bài khác, không thêm seed/reset DB hoặc lưu credential. PNG trung gian/hash đối chiếu tại `work/editorial-20261023/` giữ ngoài commit.

## 26/10/2026 — Phạm vi dự phòng mạng công nghiệp

- Đã xuất bản `docs/editorial/2026-10-26-industrial-network-redundancy.md` tại https://dtpt.shop/tin-tuc/du-phong-mang-cong-nghiep-ring-nguon-kep (CMS `NEWS-1792988651218`), lúc 11:26 giờ Việt Nam cho lượt 10:00 chạy muộn.
- Bài 995 từ, nguồn Schneider/3onedata/Moxa/Cisco; phân tích lỗi cáp/nguồn/switch/đầu cuối, điểm hỏng chung, giao thức và nghiệm thu dữ liệu ứng dụng. Tái sử dụng ảnh catalogue IES618-2F, bổ sung sơ đồ khái niệm gốc lưu SVG và `article_media`; không gán thông số MRP cho IES618 hoặc đưa số liệu thử chưa đo.
- Ba test renderer, nháp/public desktop/mobile bằng screenshot/DOM, API, URL, hai ảnh, metadata server sau cache, canonical, Article schema và sitemap đạt. Giữ nguyên 20 bài khác; không thêm seed/reset DB hoặc lưu credential. PNG trung gian/hash đối chiếu tại `work/editorial-20261026/` giữ ngoài commit.

## 28/10/2026 — Phơi sáng camera và nhòe chuyển động

- Đã xuất bản `docs/editorial/2026-10-28-motion-blur-exposure.md` tại https://dtpt.shop/tin-tuc/camera-cong-nghiep-nhoe-tinh-thoi-gian-phoi-sang (CMS `NEWS-1793156640175`), lúc 10:07 giờ Việt Nam.
- Bài 979 từ, nguồn Basler/Baumer/CCS/Advanced Illumination; phân biệt fps/phơi sáng/shutter, tính nhòe theo pixel và thử ánh sáng/trigger. Ảnh VA Imaging có sẵn chỉ minh họa dạng camera; sơ đồ tính toán gốc lưu SVG và `article_media`, không gán ví dụ 300 fps/1.000 pixel cho model trong ảnh.
- Ba test renderer, nháp/public desktop/mobile bằng screenshot/DOM, API, URL, hai ảnh, metadata server sau cache, canonical, Article schema và sitemap đạt; giữ nguyên 21 bài khác. Không sửa source/seed/catalogue hoặc reset DB; PNG trung gian/hash tại `work/editorial-20261028/` giữ ngoài commit, không lưu credential.

## 30/10/2026 — iNA300 và phạm vi chứng nhận gateway điện lực

- Đã xuất bản `docs/editorial/2026-10-30-ina300-utility-gateway.md` tại https://dtpt.shop/tin-tuc/ina300-tram-dien-chung-nhan-moi-truong-an-toan-mang (CMS `NEWS-1793329906815`), lúc 10:14 giờ Việt Nam.
- Bài 964 từ, tin Axiomtek ngày 29/10 và phân tích phạm vi IEC/IEEE, đánh đổi LAN Bypass, phần mềm, nghiệm thu và chi phí vận hành; nguồn NIST bổ sung bối cảnh OT. Dữ kiện thiết bị là công bố hãng, lịch tháng 12/2026 chưa xác nhận hàng Việt Nam, không gán hiệu năng hoặc edition chứng nhận chưa có hồ sơ. Screenshot trang sản phẩm dùng đúng hướng dẫn hãng, bản nguồn lưu tại `docs/editorial/assets/2026-10-30-ina300-axiomtek-screenshot.jpg`, bản public lưu `article_media`.
- Ba test renderer, nháp/public desktop/mobile bằng screenshot/DOM, danh sách Tin tức, API, URL, ảnh, metadata server sau cache, canonical, Article schema và sitemap đạt; giữ nguyên 22 bài khác. Renderer hiển thị URL tham khảo dạng văn bản để sao chép. Không sửa source/seed/catalogue, không reset DB; dữ liệu đối chiếu tại `work/editorial-20261030/` ngoài commit, không lưu credential.

## 06/11/2026 — Điện trở dây dẫn và phép đo Pt100

- Đã xuất bản bản nháp 02/11 tại https://dtpt.shop/tin-tuc/pt100-ba-day-sai-so-dien-tro-day-dan (CMS `NEWS-1793589057442`), lúc 10:07 giờ Việt Nam ngày 06/11. Bản duyệt ở `docs/editorial/2026-11-02-pt100-lead-resistance.md`; giữ đúng ID/slug và hai ảnh đã upload.
- Bài 959 từ, nguồn TE/NI/Analog Devices; giải thích điện trở dây, giới hạn bù ba dây, phần cứng bốn dây và kiểm tra điện/lắp nhiệt. Ảnh đầu dò thật của Suyash Dwivedi theo CC BY-SA 4.0, kèm hình tính toán gốc `docs/editorial/assets/2026-11-02-pt100-two-wire-budget.svg`; ví dụ 100 + 0,5 + 0,5 = 101 Ω là giả định.
- Ba test renderer, nháp/public desktop/mobile 390 px, API, URL, ảnh, metadata server sau cache, canonical, Article schema và sitemap đạt; giữ nguyên 23 bài khác. Renderer hiển thị URL tham khảo dạng văn bản để sao chép. Không tạo bài/ảnh trùng hoặc sửa source/seed/catalogue/DB. Dữ liệu đối chiếu tại `work/editorial-20261106/` và ảnh nguồn cũ tại `work/editorial-20261102/` ngoài commit, không lưu credential.

## 11/11/2026 — Chia tải camera qua nhiều nút DSP820

- Đã xuất bản bản nháp 09/11 tại https://dtpt.shop/tin-tuc/dsp820-chia-tai-edge-ai-nhieu-camera (CMS `NEWS-1794193390907`), lúc 10:05 giờ Việt Nam ngày 11/11. Bài 872 từ phân tích chia luồng camera, đo độ trễ đến PLC, thử mất nút và điều kiện lắp. Hồ sơ và quyền dùng screenshot trang hãng tại `docs/editorial/2026-11-09-dsp820-edge-ai-partition.md`.
- Đối chiếu giải Taiwan Excellence với Axiomtek, dùng OpenVINO 2026 làm nguồn phương pháp đo; thông số DSP820 theo hãng, ví dụ phân việc là giả định. Ba test renderer đạt khi soạn nháp. QA nháp/public desktop/mobile, API, URL, ảnh, metadata server sau cache, canonical, Article schema và sitemap đã đạt ngày 11/11, giữ nguyên 24 bài khác. Dữ liệu đối chiếu tại `work/editorial-20261111/` và bản chuẩn bị `work/editorial-20261109/` ngoài commit, không lưu credential.

## 13/11/2026 — Ngân sách công suất PoE cho camera

- Đã xuất bản https://dtpt.shop/tin-tuc/chon-switch-poe-camera-ngan-sach-cong-suat (CMS `NEWS-1794539759879`), lúc 10:19 giờ Việt Nam. Bài 878 từ tách số cổng LAN/PoE, giới hạn mỗi cổng/tổng budget, PSE/PD và tải camera khi bật tính năng phụ. Hồ sơ nguồn/quyền ảnh tại `docs/editorial/2026-11-13-poe-camera-power-budget.md`.
- Nguồn NETGEAR/TI/Axis/Cisco. Ảnh thật bên trong Allied Telesis của -stk theo CC BY-SA 4.0; phép tính 4 × 15,4 = 61,6 W so với 53 W sử dụng thông số NETGEAR GS108PEv3, SVG tại `docs/editorial/assets/2026-11-13-poe-budget.svg`. Ghi rõ model ảnh và model tính toán riêng trong bài.
- Ba test renderer, nháp/public desktop/mobile 390 px, API, URL, ảnh, metadata server sau cache, canonical, Article schema và sitemap đạt; giữ nguyên 25 bài khác. Dữ liệu đối chiếu/ảnh nguồn tại `work/editorial-20261113/` ngoài commit, không lưu credential. Renderer hiển thị URL nguồn và nội bộ dạng văn bản để sao chép.

## 16/11/2026 — HMI hay Panel PC Windows

- Đã xuất bản https://dtpt.shop/tin-tuc/hmi-hay-panel-pc-windows-phan-mem-phuc-hoi (CMS `NEWS-1794799030586`), lúc 10:18 giờ Việt Nam. Bài so sánh đầu tư, 995 từ tính cả heading và ghi nguồn ảnh: phần mềm/giấy phép, chuyển đổi dự án, lắp đặt, bàn thử phục hồi và phạm vi báo giá. Hồ sơ tại `docs/editorial/2026-11-16-hmi-panel-pc-lifecycle.md`.
- Đối chiếu Siemens TIA Portal V21, Microsoft Windows IoT Enterprise và Axiomtek. Tái sử dụng ảnh GOT315A-ELK-WCD đúng model trong catalogue, ghi nguồn và phạm vi IP65 mặt trước; không gán thử nghiệm hoặc cấu hình phần mềm chưa xác nhận.
- Ba test renderer, nháp/public desktop/mobile 390 px, API, URL, ảnh, canonical, metadata server sau cache, Article schema và sitemap đạt; giữ nguyên 26 bài trước. Payload/hash/validation tại `work/editorial-20261116/` ngoài Git, không lưu credential. Chỉ đổi nội dung CMS và tài liệu, không sửa ứng dụng hoặc seed.

## 23/11/2026 — Jetson, CODESYS và ranh giới AI/PLC

- Đã xuất bản https://dtpt.shop/tin-tuc/jetson-codesys-ethercat-gop-ai-plc (CMS `NEWS-1795402869570`), lúc 10:04 giờ Việt Nam. Bài 980 từ phân tích công bố Advantech ngày 19/11: điều kiện gộp AI với PLC, hạn dùng kết quả thị giác, kernel/mạng thời gian thực, thử tải/lỗi và phạm vi giấy phép. Hồ sơ tại `docs/editorial/2026-11-23-jetson-codesys-motion.md`.
- CODESYS là nguồn sơ cấp bổ sung về nền tảng, không xác nhận độc lập hiệu năng MIC-742-AT/MIC-732-AO. Dùng sơ đồ gốc `docs/editorial/assets/2026-11-23-ai-plc-boundary.svg`, ảnh public lưu `article_media`, có nhãn minh họa phân vai và phạm vi an toàn.
- Ba test renderer, nháp/public desktop/mobile 390 px, API, URL, ảnh, canonical, metadata server sau cache, Article schema và sitemap đạt; giữ nguyên 27 bài trước. Payload/hash/validation tại `work/editorial-20261123/` ngoài Git, không lưu credential. Không sửa ứng dụng, seed hoặc catalogue.

## 25/11/2026 — Ghép cảm biến PNP/NPN với ngõ vào PLC

- Đã xuất bản https://dtpt.shop/tin-tuc/cam-bien-pnp-npn-chon-dung-ngo-vao-plc (CMS `NEWS-1795575882916`), lúc 10:07 giờ Việt Nam. Bài 923 từ tính cả chú thích sơ đồ: đường dòng, COM dùng chung, phân biệt NO/NC và kiểm tra trên bàn. Hồ sơ tại `docs/editorial/2026-11-25-pnp-npn-plc-input.md`.
- Nguồn OMRON/Schneider Electric. Ảnh cảm biến của Ekbsensor theo CC BY-SA 4.0, không suy ra pinout/số dây từ vỏ; sơ đồ gốc `docs/editorial/assets/2026-11-25-pnp-npn-current.svg` minh họa nguyên lý khi ON. Hai ảnh public lưu `article_media`.
- Ba test renderer, nháp/public desktop/mobile 390 px, API, URL, ảnh, canonical, metadata server sau cache, Article schema và sitemap đạt; giữ nguyên 28 bài trước. Payload/hash/validation và ảnh nguồn tại `work/editorial-20261125/` ngoài Git, không lưu credential. Không sửa ứng dụng, seed hoặc catalogue.

## 04/12/2026 — Camera màu hay đơn sắc

- Đã xuất bản nháp 27/11 tại https://dtpt.shop/tin-tuc/camera-mau-hay-don-sac-chon-theo-loi-can-phat-hien (CMS `NEWS-1795748889531`), lúc 10:10 giờ Việt Nam ngày 04/12. Giữ nguyên ID/slug/media và nội dung, không tạo trùng. Hồ sơ `docs/editorial/2026-11-27-color-monochrome-camera.md`: 976 từ về đặc trưng lỗi, Bayer/Mono 8, ánh sáng, chi phí trạm và nghiệm thu trên mẫu. Nguồn Basler/KEYENCE, không có thử nghiệm đối đầu của DTPT.
- Ảnh cover Hikrobot đúng nhãn MV-CS050-10GM từ catalogue; sơ đồ gốc `docs/editorial/assets/2026-11-27-mono-bayer.svg`, media `/api/article-media/13ce30e5-761d-4379-a871-a34243885b66`. Ba test renderer, xem asset và kiểm tra URL ảnh/bài nội bộ đạt; giữ nguyên 29 bài trước. Dữ liệu chuẩn bị tại `work/editorial-20261127/` ngoài Git, không lưu credential.
- Đã hoàn tất nháp/public desktop/mobile 390 px bằng screenshot/DOM ngày 04/12; API, URL, hai ảnh, metadata server sau cache, canonical, Article schema và sitemap đạt. Baseline mới giữ nguyên 29 bài khác. Payload/hash/validation tại `work/editorial-20261204/` ngoài Git, không lưu credential. Không sửa ứng dụng, seed hoặc catalogue.

## 09/12/2026 — IO-Link Package 2026 và yêu cầu chọn master

- Đã xuất bản nháp 07/12 tại https://dtpt.shop/tin-tuc/io-link-2026-du-thao-chon-master-iodd (CMS `NEWS-1796612696876`), lúc 10:09 giờ Việt Nam ngày 09/12. Giữ nguyên ID/slug/media/nội dung, không tạo trùng. Bài 927 từ về trạng thái review và kiểm tra master–cảm biến/IODD/Data Storage; hồ sơ `docs/editorial/2026-12-07-io-link-2026-draft.md`.
- Đã xác minh lại trang Downloads ngày 09/12 trước đăng: Package 2026 vẫn review đến 17/12/2026, Package 2025 vẫn ghi released. Không diễn giải thay đổi trong ZIP dự thảo chưa đọc; ifm/Balluff là nguồn bối cảnh kỹ thuật, không xác nhận độc lập thiết bị hỗ trợ dự thảo. Sơ đồ gốc `docs/editorial/assets/2026-12-07-io-link-layers.svg`, cover media `/api/article-media/7d9dc09a-3061-46d8-bd74-a8fb9276d57a`.
- Nháp/public desktop/mobile 390 px qua Chrome, API, URL, hình, metadata server sau cache, canonical, Article schema và sitemap đạt; baseline mới giữ nguyên 30 bài khác. Ba test renderer đã đạt ngày 07/12. Payload/hash/validation và nguồn kiểm tra lại tại `work/editorial-20261209/`, dữ liệu chuẩn bị tại `work/editorial-20261207/` ngoài Git; không lưu credential, không đổi ứng dụng, seed hoặc catalogue.

## 11/12/2026 — Nháp điện trở kết thúc RS-485 chờ kiểm duyệt giao diện

- Đã lưu một nháp CMS `NEWS-1796958304452`, slug `rs485-dien-tro-ket-thuc-hai-dau-tuyen`, chưa xuất bản/ngày đăng rỗng. Bài 975 từ về hai đầu cáp, termination/bias, tải điện trở và nghiệm thu trên bàn; không trùng phạm vi lựa chọn cổng COM của bài 21/09. Hồ sơ `docs/editorial/2026-12-11-rs485-termination.md`, nguồn TI/Analog Devices/Modbus Organization/Advantech đã đối chiếu ngày 11/12.
- Cover ADAM-4017+ có sẵn trong catalogue; sơ đồ gốc `docs/editorial/assets/2026-12-11-rs485-termination.svg`, media `/api/article-media/4273ec50-e7be-4df8-abdc-f0622fb63728`. Ba test renderer, xem PNG/WebP và kiểm tra URL hình/tham chiếu nội bộ đạt; API xác nhận nội dung từng trường khớp, giữ nguyên 31 bài trước. Dữ liệu đối chiếu tại `work/editorial-20261211/` ngoài Git, không lưu credential.
- Chưa hoàn tất preview desktop/mobile: hộp thoại bảo mật Chrome sau đăng nhập đang chặn thao tác, cần người dùng xử lý. Đã giữ tab CMS để tiếp tục; không tự xử lý hộp thoại, sửa nội dung cũ hoặc xuất bản. Khi trở lại, giữ đúng ID/slug/media, duyệt nháp rồi xuất bản với ngày thực tế và kiểm tra public/ảnh/metadata/canonical/sitemap; không tạo trùng. Không đổi ứng dụng, seed hoặc catalogue.
