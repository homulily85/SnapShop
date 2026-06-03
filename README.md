\# SnapShop



SnapShop là ứng dụng thương mại điện tử chuyên biệt dành cho mua sắm nội thất, mang đến trải nghiệm đột phá nhờ tích hợp Thực tế tăng cường (AR - Augmented Reality). Ứng dụng giúp người dùng dễ dàng khám phá, ướm thử nội thất vào không gian thực tế tại nhà, lấy cảm hứng thiết kế và hoàn tất quá trình mua sắm với giao diện trực quan, hiện đại.



Dự án bao gồm hai thành phần chính:

\- \*\*Frontend App\*\*: Ứng dụng di động Android.

\- \*\*Backend API\*\*: Hệ thống máy chủ xử lý dữ liệu và cung cấp API.



\---



\## Công nghệ sử dụng



\*\*Frontend (Android App)\*\*

\- \*\*Ngôn ngữ\*\*: Kotlin

\- \*\*Giao diện\*\*: Jetpack Compose (Material 3 Design System)

\- \*\*Thực tế tăng cường (AR)\*\*: ARCore kết hợp Sceneview

\- \*\*Kiến trúc\*\*: MVVM (Model-View-ViewModel) với Unidirectional Data Flow



\*\*Backend (RESTful API)\*\*

\- \*\*Môi trường \& Framework\*\*: Node.js, Express.js

\- \*\*Cơ sở dữ liệu chính\*\*: MongoDB (lưu trữ người dùng, sản phẩm, đơn hàng, v.v.)

\- \*\*Caching \& In-memory Store\*\*: Redis (tối ưu hiệu năng, lưu sản phẩm đã xem gần đây)

\- \*\*Xác thực\*\*: JSON Web Token (JWT) và bcrypt để mã hóa mật khẩu

\- \*\*Triển khai \& Vận hành\*\*: Docker, Docker Compose, Nginx (Reverse Proxy)



\---



\## Kiến trúc hệ thống



Hệ thống được thiết kế theo mô hình Client-Server:

\- \*\*Kiến trúc Frontend\*\*: Áp dụng MVVM kết hợp phân tách module rõ ràng theo từng tính năng (Feature-based structure bao gồm: `model`, `ui`, `viewmodel`, `data`). Trạng thái giao diện được quản lý qua `UiState` và cập nhật thông qua luồng dữ liệu một chiều (Unidirectional Data Flow).

\- \*\*Kiến trúc Backend\*\*: Chia nhỏ thành các service chuyên biệt (Auth, Product, Cart, Order, Review). Sử dụng middlewares để kiểm tra tính hợp lệ của Token (JWT) trong mỗi request.

\- \*\*Giao tiếp\*\*: Client giao tiếp với Backend thông qua RESTful API, truyền kèm Token định dạng `Bearer` trong header để định danh và phân quyền người dùng (User/Admin). Các thông tin về phiên đăng nhập được stateless hóa ở backend.



\---



\## Các tính năng nổi bật



\### 1. Trải nghiệm Thực tế tăng cường (AR View)

\- Đặt các mô hình 3D nội thất trực tiếp vào không gian thật qua camera để đánh giá độ phù hợp về màu sắc, chất liệu.

\- Các thao tác cảm ứng: Kéo (drag) để di chuyển, véo (pinch) để thay đổi tỉ lệ, xoay (rotate) bằng hai ngón tay.

\- Hiển thị kích thước thật của sản phẩm dưới dạng thông số lớp phủ (Chiều Rộng x Chiều Cao x Chiều Sâu).

\- Hỗ trợ công cụ đo lường (Measure) trên bề mặt thật để đối chiếu với kích thước đồ đạc.

\- Tính năng AR Capture \& Share: Chụp màn hình Before/After và chia sẻ không gian đã bài trí nội thất ảo.



\### 2. SnapStyle (Cảm hứng \& Thiết kế không gian)

\- Cho phép tải lên hình ảnh căn phòng hoặc góc làm việc.

\- Người dùng có thể nhập thêm mô tả (text prompt) về phong cách mong muốn.

\- Hệ thống (AI) sẽ phân tích không gian, tư vấn phong cách thiết kế và đề xuất danh sách các sản phẩm nội thất phù hợp để mua sắm ngay lập tức.



\### 3. Tìm kiếm trực quan (Visual Search)

\- Chụp ảnh một món đồ nội thất bất kỳ (ghế, bàn, sofa, v.v.) qua camera hoặc tải lên từ thư viện.

\- Ứng dụng sẽ nhận diện, bóc tách đặc điểm và trả về các sản phẩm có thiết kế, màu sắc hoặc kiểu dáng tương đồng nhất hiện có trong cửa hàng.



\### 4. Mua sắm nội thất cơ bản

\- Khám phá sản phẩm đa dạng với thông tin chi tiết: Ảnh, giá cả, màu sắc, kích thước, vật liệu, số lượng tồn kho.

\- Hệ thống bộ lọc (Filter) và Sắp xếp (Sort) linh hoạt theo: Danh mục, khoảng giá, số sao đánh giá, tình trạng tồn kho.

\- Lưu lại danh sách sản phẩm Vừa xem gần đây (Recently Viewed).



\### 5. Quản lý Giỏ hàng và Thanh toán

\- Quản lý giỏ hàng: Thêm, sửa số lượng, hoặc xóa sản phẩm.

\- Luồng thanh toán (Checkout) liền mạch: Giỏ hàng ➔ Địa chỉ giao hàng ➔ Phương thức thanh toán ➔ Xác nhận đơn hàng ➔ Theo dõi trạng thái đơn hàng.

\- Xem lại lịch sử các đơn hàng đã đặt.



\### 6. Đánh giá và Nhận xét

\- Khách hàng đã mua sản phẩm có thể tham gia đánh giá (chấm điểm từ 1 đến 5 sao) và để lại bình luận nhận xét chi tiết.

\- Điểm đánh giá trung bình của sản phẩm sẽ tự động được hệ thống tính toán và cập nhật.



\### 7. Xác thực \& Tài khoản

\- Đăng ký và Đăng nhập bảo mật sử dụng JWT.

\- Quản lý Profile cá nhân của người dùng, phân quyền hệ thống cơ bản (User/Admin).



