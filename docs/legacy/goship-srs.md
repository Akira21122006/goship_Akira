> **STATUS: LEGACY REFERENCE ONLY (GoShip v1.0 Group Project)**
> Tài liệu này đã được lược bỏ phần hành chính, sơ đồ ảnh rỗng và bảng trùng lặp từ báo cáo đồ án cũ.
> KHÔNG coi đây là chuẩn bắt buộc cho DeliA01 v2.0; mọi đánh giá phải đối chiếu theo `.agents/rules/delivery-audit-rubric.md`.
>
> **Các mâu thuẫn nội bộ đã xác nhận sẵn trong SRS gốc (không đánh nhầm thành lỗi code):**
> 1. Thứ tự xuất hóa đơn: `QD16`/`QD21` xuất sau khi giao thành công, còn `UC013` xuất sau khi khách thanh toán.
> 2. Lỗi dán nhầm nội dung: Lab 4.2 dán lệch bảng thao tác giữa Hồ sơ / Chỉnh sửa thông tin / Đặt đơn; Lab 1.2 dòng 17 dán nhầm mô tả từ chối đơn;

# LAB 1 - XÁC ĐỊNH YÊU CẦU

## Nhu cầu người dùng và Yêu cầu của phần mềm (NGHIỆP VỤ)

|  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **STT** | **Nhu cầu** | **Nghiệp vụ** |  | **Ai** | | | **Mức độ hỗ trợ** | **Phân loại yêu cầu** |
| **Lãnh đạo** | **Bộ phận thực hành** | **Bộ phận liên quan** | **Hệ thống ngoài** |
| 1 | Hệ thống cung cấp giao diện quản lý để người điều phối có thể tiến hành phân công đơn hàng trực tiếp cho các shipper. | Phân công đơn hàng |  | Điều phối viên | Shipper |  | Bán tự động | CRUD |
| 2 | Người điều phối được cung cấp một bản đồ tổng quan để theo dõi trực tiếp vị trí của các shipper đang hoạt động theo thời gian thực. | Theo dõi vị trí các shipper |  | Điều phối viên | Shipper | GPS | Bán tự động | CRUD |
| 3 | Shipper sử dụng ứng dụng di động để tiếp nhận thông tin về các đơn hàng được giao và cập nhật trạng thái đơn sau khi nhận hàng. | Nhận đơn hàng |  | Shipper |  |  | Bán tự động | CRUD |
| 4 | Shipper cần xem chi tiết thông tin của đơn hàng và cập nhật trạng thái “Đang giao” trong quá trình thực hiện giao hàng. | Xem chi tiết đơn hàng / Cập nhật trạng thái: Đang giao |  | Shipper |  |  | Bán tự động | CRUD |
| 5 | Ứng dụng cung cấp tính năng xem bản đồ chi tiết nhằm hỗ trợ shipper xác định rõ tuyến đường và vị trí cần giao hàng. | Xem chi tiết tuyến đường giao hàng |  | Shipper |  | Google Maps | Bán tự động | Search |
| 6 | Ứng dụng trên thiết bị shipper liên tục thu thập tọa độ GPS và gửi dữ liệu vị trí về cho hệ thống máy chủ. | Thu thập tọa độ Shipper |  | Hệ thống | Shipper | GPS | Tự động | CRUD |
| 7 | Khi hoàn tất giao hàng, shipper phải chụp ảnh thông qua camera tích hợp và đăng tải lên hệ thống làm minh chứng. | Đăng tải ảnh minh chứng |  | Shipper | Khách hàng |  | Bán tự động | Upload |
| 8 | Shipper xác nhận đã giao hàng thành công sau khi đăng tải ảnh minh chứng. | Xác nhận giao hàng thành công |  | Shipper | Khách hàng |  | Bán tự động | CRUD |
| 9 | Khách hàng (người gửi lẻ hoặc shop bán hàng) có thể tạo yêu cầu vận chuyển/giao hàng thông qua ứng dụng di động. | Đặt đơn vận chuyển |  | Khách hàng |  |  | Bán tự động | CRUD |
| 10 | Khách hàng được cung cấp tính năng theo dõi tiến độ đơn hàng và vị trí thực tế của shipper đang cầm đơn hàng của mình. | Theo dõi tiến độ đơn hàng |  | Khách hàng | Shipper |  | Bán tự động | CRUD |
| 11 | Khách hàng có thể theo dõi vị trí của shipper trên bản đồ khi đơn hàng đang ở trạng thái “Đang giao hàng”. | Theo dõi vị trí shipper |  | Khách hàng | Shipper | GPS | Bán tự động | Search |
| 12 | Khi đơn hàng được giao đến và shipper xác nhận giao, hệ thống tự động xuất hóa đơn thanh toán phí vận chuyển. | Xuất hóa đơn thanh toán |  | Shipper | Khách hàng |  | Tự động | CRUD |
| 13 | Khách hàng thực hiện xác nhận thanh toán hóa đơn vận chuyển thông qua các cổng thanh toán điện tử. | Xác nhận thanh toán |  | Khách hàng |  |  | Bán tự động | CRUD |
| 14 | Khách hàng có thể xem lại hình ảnh làm bằng chứng giao hàng từ shipper sau khi đơn hàng hoàn tất. | Xem ảnh minh chứng |  | Khách hàng | Shipper | Shipper | Bán tự động | Search |
| 15 | Trong các trường hợp phát sinh sự cố hoặc phát hiện đơn hàng bất thường, hệ thống cho phép người điều phối có toàn quyền hủy đơn đặt giao hàng trên giao diện quản lý. | Hủy đơn đặt giao hàng từ điều phối viên |  | Điều phối viên | Shipper |  | Bán tự động | CRUD |
| 16 | Khi có thông báo phân công đơn hàng mới, ứng dụng cho phép shipper từ chối nhận đơn kèm lý do cụ thể (xe hỏng, quá tải, kẹt xe…); đơn hàng sẽ được trả về hệ thống để điều phối viên phân công lại. | Từ chối đơn đặt giao hàng từ shipper |  | Shipper | Điều phối viên |  | Bán tự động | CRUD |
| 17 | Khi có thông báo phân công đơn hàng mới, ứng dụng cho phép shipper từ chối nhận đơn kèm lý do cụ thể (xe hỏng, quá tải, kẹt xe…); đơn hàng sẽ được trả về hệ thống để điều phối viên phân công lại. | Xác nhận giao hàng thất bại từ shipper |  | Shipper | Khách hàng |  | Bán tự động | CRUD |
| 18 | Khách hàng được quyền chủ động hủy yêu cầu vận chuyển trên ứng dụng di động khi đơn hàng vẫn đang ở trạng thái “Chờ giao hàng”. | Hủy yêu cầu vận chuyển từ khách hàng |  | Khách hàng | Điều phối viên |  | Bán tự động | CRUD |

## Quy định

|  |  |  |
| --- | --- | --- |
| **Mã quy định** | **Tên quy định** | **Nội dung** |
| BR\_assignOrder\_01 | Quyền phân công đơn hàng | Chỉ tài khoản có vai trò Admin / Điều phối viên mới được thực hiện thao tác phân công đơn hàng cho shipper. |
| BR\_assignOrder\_02 | Trạng thái shipper khi phân công | Chỉ phân công cho tối đa**1** Shipper duy nhất đang ở trạng thái (Online). |
| BR\_assignOrder\_03 | Ràng buộc số lượng shipper của một đơn hàng | Một đơn hàng tại một thời điểm chỉ được phân công cho tối đa **1** Shipper duy nhất |
| BR\_assignOrder\_04 | Ràng buộc trạng thái cần để phân công | Chỉ có thể thao tác phân công cho các đơn hàng có trạng thái "Chờ giao" |
| BR\_assignOrder\_05 | Ràng buộc trạng thái sau khi phân công | Ngay sau khi phân công thành công, trạng thái đơn hàng phải được chuyển sang "Chờ giao" |
| BR\_shipperTracking\_01 | Quyền theo dõi shipper | Chỉ tài khoản có vai trò Admin / Điều phối viên mới được thực hiện thao tác theo dõi vị trí tất cả các shipper. |
| BR\_shipperTracking\_02 | Phạm vi quyền theo dõi shipper | Chỉ thực hiện theo dõi các shipper trong trạng thái hoạt động và đang phụ trách ít nhất một đơn hàng. |
| BR\_TakingOrder\_01 | Quyền xem đơn hàng của shipper | Shipper chỉ có quyền xem thông tin chi tiết của các đơn hàng do điều phối viên phân công cho mình. |
| BR\_updateOrderStatus\_01 | Điều kiện cập nhật trạng thái | Shipper chỉ được cập nhật trạng thái “Đang giao” / “Đã giao” khi đang trực tiếp thực hiện đơn hàng đó. |
| BR\_updateOrderStatus\_02 | Mở khóa tính năng sau xác nhận | Sau khi hoàn tất cập nhật trạng thái đơn hàng, hệ thống sẽ mở khóa tính năng đăng tải ảnh minh chứng cho shipper. |
| BR\_viewRoute\_01 | Phạm vi xem tuyến đường | Shipper chỉ được phép xem địa chỉ nhận / giao hàng của các đơn hàng được phụ trách. |
| BR\_viewRoute\_02 | Hiển thị tuyến đường trên bản đồ | Tuyến đường được hiển thị trên bản đồ phải thể hiện rõ vị trí của shipper và vị trí giao hàng. |
| QD10 | BR\_collectCoordinates\_01 – Tự động thu thập GPS | Hệ thống chỉ cập nhật **2** thuộc tính ViDoHienTai và KinhDoHienTai trong bảng **SHIPPER.** |
| QD11 | BR\_collectCoordinates\_02 – Không cho phép tắt thủ công | Không cho phép shipper tự ý tắt thủ công chức năng thu thập tọa độ GPS trong giờ làm việc. |
| QD12 | BR\_collectCoordinates\_03 - Khoảng cách kích hoạt GPS | Hệ thống chỉ gửi tọa độ GPS mới lên Server khi Shipper di chuyển tối thiểu **20 mét** so với vị trí đã gửi trước đó. |
| QD13 | BR\_CaptureOrderImage\_01 – Ảnh minh chứng từ camera tích hợp | Ảnh phải chụp từ Camera app, dung lượng tối đa **500 KB** sau nén. |
| QD14 | BR\_CaptureOrderImage\_02 – Watermark thông tin | Trên ảnh minh chứng phải hiển thị các thông tin: thời gian chụp, tọa độ chụp, mã đơn hàng và tối đa phải có ít nhất 1 ảnh minh chứng.. |
| QD15 | BR\_confirmShipping\_01 – Điều kiện xác nhận giao hàng | Hệ thống chỉ có thể xác nhận giao đơn giao hàng thành công sau khi shipper đã thực hiện thành công bước chụp và đăng tải ảnh minh chứng |
| QD16 | BR\_confirmShipping\_02 – Hành động sau xác nhận | Ngay sau khi xác nhận giao hàng thành công, hệ thống tự động chuyển trạng thái đơn hàng. |
| QD17 | BR\_createRequestShipping\_01 – Thông tin bắt buộc khi tạo đơn | Khách hàng phải điền đầy đủ thông tin người gửi, người nhận (họ tên, số điện thoại, địa chỉ) và thông tin hàng hóa trước khi tạo yêu cầu vận chuyển. |
| QD18 | BR\_orderTracking\_01 – Theo dõi đơn hàng | Khách hàng có thể xem trạng thái và vị trí hiện tại của đơn hàng do mình đặt. |
| QD19 | BR\_orderTracking\_02 – Ước tính thời gian giao | Hệ thống tự động ước tính và hiển thị thời gian dự kiến đơn hàng được giao đến. |
| QD20 | BR\_shipperTrackingForCus\_01 – Theo dõi shipper bởi khách hàng | Khách hàng chỉ được cấp quyền xem vị trí shipper khi đơn hàng thuộc quyền sở hữu của họ chuyển sang trạng thái “Đang giao hàng”. |
| QD21 | BR\_issueInvoice\_01 – Điều kiện xuất hóa đơn | Hệ thống chỉ xuất hóa đơn sau khi shipper xác nhận giao hàng và hệ thống xác nhận đã giao hàng thành công và khách hàng đã thực hiện thanh toán thành công. |
| QD22 | BR\_issueInvoice\_02 – Hóa đơn chỉ đọc | Hóa đơn kể từ khi được xuất ra chỉ là thông tin dạng “Chỉ đọc”, không cho phép chỉnh sửa nội dung. |
| QD23 | BR\_invoiceConfirm\_01 – Tự động xác nhận thanh toán | Hệ thống phải tự động kiểm tra và ghi nhận thanh toán từ khách hàng thông qua hình thức thanh toán ngân hàng.. |
| QD24 | BR\_invoiceConfirm\_02 – Cập nhật trạng thái hóa đơn | Sau khi xác nhận thanh toán thành công, hệ thống tự động chuyển trạng thái hóa đơn sang “Đã thanh toán”. |
| QD25 | BR\_viewOrderIMG\_01 – Xem ảnh minh chứng | Khách hàng chỉ được phép xem ảnh minh chứng khi đơn hàng đang ở trạng thái “Đã giao”. |
| QD26 | BR\_viewOrderIMG\_02 – Phạm vi xem ảnh | Khách hàng chỉ được phép xem những ảnh minh chứng từ đơn hàng do chính mình sở hữu. |
| QD27 | BR\_canceledByCoordinator\_01 – Điều kiện hủy đơn (Điều phối viên) | Điều phối viên chỉ có thể thao tác hủy đơn khi đơn hàng đang ở trạng thái “Chờ giao” hoặc “Đang giao”. |
| QD28 | BR\_canceledByCoordinator\_02 – Xử lý sau hủy đối với shipper | Trường hợp đơn hàng đã được phân công cho shipper, hệ thống phải lập tức thông báo tới thiết bị của shipper, loại bỏ đơn khỏi danh sách cần giao và vô hiệu hóa tính năng theo dõi vị trí shipper liên quan đến đơn đó. |
| QD29 | BR\_cancelByShipper\_01 – Bắt buộc nhập lý do từ chối | Shipper bắt buộc phải chọn lý do từ chối có sẵn hoặc tự nhập lý do trên giao diện văn bản khi bấm [Từ chối đơn giao hàng]. |
| QD30 | BR\_cancelByShipper\_02 – Giới hạn số lần từ chối | Shipper chỉ được phép từ chối tối đa **3 đơn hàng** trong cùng **một ngày** làm việc. |
| QD31 | BR\_cancelByShipper\_03 – Cửa sổ thời gian được phép từ chối | Quyền từ chối của shipper chỉ được cấp trong vòng **1 phút** đầu tiên kể từ khi nhận được phân công đơn giao hàng. |
| QD32 | BR\_deliveryFailed\_01 – Bắt buộc chọn lý do giao thất bại | Shipper bắt buộc chọn **1 trong 2 lý do**: *"Khách từ chối nhận"* hoặc *"Không liên lạc được".* |
| QD33 | BR\_deliveryFailed\_02 – Đính kèm ảnh minh chứng cuộc gọi | Nếu chọn *"Không liên lạc được"*, bắt buộc đính kèm **1 ảnh cuộc gọi nhỡ** với tối thiểu **3 cuộc gọi** đến số người nhận. |
| QD34 | BR\_canceledByCus\_01 – Điều kiện hủy đơn (Khách hàng) | Khách hàng chỉ có thể thao tác hủy đơn khi đơn giao hàng đang ở trạng thái “Chờ giao hàng”. |
| QD35 | BR\_canceledByCus\_02 – Chuyển trạng thái sau khi hủy | Sau khi khách hàng xác nhận hủy, hệ thống chuyển trạng thái đơn giao hàng thành “Đã hủy” và thông báo cho điều phối viên. |
| QD36 | BR\_receiveOrder - Tự động từ chối sau thời gian phản hồi | Nếu shipper không thực hiện bất kì thao tác “Từ chối đơn giao hàng” hay “Xác nhận đơn giao hàng” trên giao diện sau **1 phút** kể từ khi nhận được thông báo phân công đơn giao hàng, hệ thống sẽ tự động từ chối đơn giao hàng. |

## Danh sách yêu cầu

### Danh sách yêu cầu tiến hóa

Liên quan đến phần quy định

|  |  |  |  |
| --- | --- | --- | --- |
| **Danh sách yêu cầu tiến hóa** | | | |
| **STT** | **Nghiệp vụ** | **Tham số cần thay đổi** | **Miền giá trị cần thay đổi** |
| 1 | Phân công đơn hàng | Số lượng Shipper tối đa được phân công cho 01 đơn hàng tại một thời điểm | Cố định tối đa 01 Shipper duy nhất. |
| 2 | Theo dõi vị trí các shipper | Cơ chế xử lý hiển thị tọa độ trên bản đồ điều hành khi Shipper mất kết nối mạng | Duy trì hiển thị vị trí cuối cùng ghi nhận được từ thiết bị của shipper đó. |
| 3 | Xem chi tiết tuyến đường giao hàng | Tiêu chuẩn thuật toán lựa chọn tuyến đường di chuyển tối ưu trên bản đồ số | Tuyến đường ngắn nhất và thời gian di chuyển thuận tiện nhất. |
| 4 | Thu thập tọa độ Shipper | Chu kỳ tần suất hệ thống tự động quét và thu thập dữ liệu định vị GPS chạy ngầm | Cấu hình linh hoạt theo đơn vị giây ( có giá trị từ 5 giây <= Chu kỳ <= 60 giây.) |
| 5 | Đăng tải ảnh minh chứng | Quy chuẩn vị trí đóng dấu mốc thời gian và vị trí địa lý trực tiếp lên hình ảnh | Cố định tại góc trên cùng bên phải của bức ảnh. |

### Danh sách yêu cầu bảo mật

Sẽ gồm các yêu cầu nghiệp vụ + yêu cầu tiến hóa + yêu cầu hệ thống

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| **STT** | **Nghiệp vụ** | **Điều phối viên (Admin)** | **Shipper (Giao hàng)** | **Khách hàng (Customer)** |  |
| 1 | Phân công đơn hàng | **Có quyền (CRUD):**  Đăng nhập, duyệt danh sách và thực hiện lệnh điều phối. | **Không có quyền** | **Không có quyền** |  |
| 2 | Theo dõi vị trí các shipper | **Có quyền (Read):**  Xem vị trí trực tuyến của toàn bộ shipper trên bản đồ tổng. | **Không có quyền** | **Không có quyền** |  |
| 3 | Nhận đơn hàng | **Không có quyền** | **Có quyền (Read/Update):**  Tiếp nhận và xác nhận xử lý đơn hàng được chỉ định. | **Không có quyền** |  |
| 4 | Cập nhật trạng thái giao hàng: Đang giao | **Không có quyền** | **Có quyền (Update):**  Chuyển đổi trạng thái đơn hàng trên ứng dụng di động. | **Không có quyền** |  |
| 5 | Xem chi tiết đơn hàng | **Có quyền (Read):**  Xem để quản lý tổng quan. | **Có quyền (Read):**  Chỉ xem được chi tiết các đơn hàng mình được phân công. | **Có quyền (Read):**  Chỉ xem được chi tiết các đơn hàng do mình tạo lập. |  |
| 6 | Xem chi tiết tuyến đường giao hàng | **Không có quyền** | **Có quyền (Read):**  Chỉ được gọi bản đồ dẫn đường cho đơn hàng mình đang giao. | **Không có quyền**  . |  |
| 7 | Thu thập tọa độ Shipper | **Có quyền (Read):**  Đọc luồng dữ liệu GPS đổ về phục vụ giám sát. | **Bắt buộc (Chạy ngầm)**:  Ứng dụng tự động thu thập, không có quyền tắt thủ công. | **Không có quyền** |  |
| 8 | Đăng tải ảnh minh chứng | **Không có quyền** | **Có quyền (Create):**  Chụp ảnh thực tế từ camera tích hợp để đẩy lên Cloud. | **Không có quyền** |  |
| 9 | Xác nhận giao hàng thành công | **Không có quyền** | **Có quyền (Update):**  Bấm xác nhận hoàn tất đơn hàng sau khi đã up ảnh. | **Không có quyền** |  |

### Danh sách yêu cầu tương thích

Chỉ liên quan đến các nghiệp vụ có HỆ THỐNG NGOÀI

|  |  |  |  |
| --- | --- | --- | --- |
| **Danh sách yêu cầu tương thích** | | | |
| **STT** | **Nghiệp vụ** | **Đối tượng** | **Ghi chú** |
| 1 | Xem chi tiết tuyến đường giao hàng | Hệ thống Bản đồ số (OpenStreetMap) | Tương thích hoàn toàn với OpenStreetMap dành cho nền tảng Android di động |
| 2 | Xác nhận thanh toán | Cổng thanh toán trực tuyến điện tử bên thứ ba | Tương thích với cổng API kết nối an toàn của ngân hàng |
| 3 | Phân công đơn hàng | Hệ thống push notification |  |
| 4 | Thu thập tọa độ Shipper | Hệ điều hành thiết bị di động (Android) | Tương thích với Location Services API của Android |

# LAB 2 - MÔ HÌNH HÓA YÊU CẦU

## Bảng Usecase

|  |  |  |
| --- | --- | --- |
| **Code** | **Package** | **Tên Usecase** |
| UC01 | Phân công/ Vận chuyển | Phân công đơn hàng |
| UC02 | Giám sát quy trình | Theo dõi vị trí các Shipper |
| UC03 | Phân công/ Vận chuyển | Nhận đơn hàng |
| UC04 | Phân công/ Vận chuyển | Cập nhật trạng thái giao hàng: Đang giao |
| UC05 | Phân công/ Vận chuyển | Xem chi tiết thông tin đơn hàng |
| UC06 | Phân công/ Vận chuyển | Xem tuyến đường giao hàng |
| UC07 | Giám sát quy trình | Thu thập tọa độ GPS Shipper |
| UC08 | Phân công/ Vận chuyển | Tải lên hình ảnh minh chứng |
| UC09 | Phân công/ Vận chuyển | Xác nhận giao hàng thành công |
| UC10 | Giám sát/Thanh toán khách hàng | Đặt đơn vận chuyển |
| UC11 | Giám sát/Thanh toán khách hàng | Theo dõi tiến độ đơn hàng |
| UC12 | Giám sát/Thanh toán khách hàng | Theo dõi vị trí Shipper |
| UC13 | Phân công/ Vận chuyển | Xuất hóa đơn thanh toán |
| UC14 | Giám sát/Thanh toán khách hàng | Thanh toán hóa đơn |
| UC15 | Giám sát/Thanh toán khách hàng | Xem ảnh minh chứng giao hàng |
| UC16 | Phân công/ Vận chuyển | Hủy đơn hàng từ Admin |
| UC17 | Phân công/ Vận chuyển | Từ chối đơn hàng |
| UC18 | Phân công/ Vận chuyển | Báo cáo giao hàng thất bại |
| UC19 | Giám sát/Thanh toán khách hàng | Hủy đơn hàng từ Khách hàng |

## **Đặc tả Usecase**

### Usecase **Phân công đơn hàng**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Phân công đơn hàng | **Code** | UC01 |
| **Description** | Cho phép Điều phối viên gán các đơn hàng đang ở trạng thái "Chờ phân công" (lấy từ «centralBuffer» Danh sách các đơn chờ phân công) trực tiếp cho một Shipper đang Active phù hợp để thực hiện giao hàng. | | |
| **Actor** | Điều phối viên (chính); Shipper (nhận thông báo qua Mobile App) | **Trigger** | Điều phối viên bấm "Chọn phân công đơn hàng" trên giao diện điều phối. |
| **Pre-condition** | (1) Tài khoản đăng nhập có role Điều phối viên/Admin;  (2) «centralBuffer» Danh sách các đơn chờ phân công có ít nhất 01 đơn;  (3) Có ít nhất 01 Shipper đang "Active". | | |
| **Post condition** | Đơn được gán mã Shipper; trạng thái chuyển từ "Chờ phân công" sang "Chờ xác nhận"; đơn được đẩy vào «centralBuffer» Danh sách đơn phụ trách; push notification đến Mobile App Shipper | | |
| **Error situations** | (a) Không còn Shipper Active;  (b) Đơn đã bị thay đổi trạng thái/đã được phân công bởi Điều phối viên khác;  (c) Mất kết nối đến server. | | |
| **System state in error situations** | Đơn giữ nguyên trong «centralBuffer» Danh sách các đơn chờ phân công; không gán Shipper; ghi log lỗi. | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Phân công thành công** | | | |
| 1 | Điều phối viên bấm "Chọn phân công đơn hàng". | 1a | Hệ thống đọc «centralBuffer» Danh sách các đơn chờ phân công và hiển thị giao diện phân công. |
| 2 | Điều phối viên chọn 1 đơn cần phân công. | 2a | Hệ thống hiển thị danh sách Shipper "Active" kèm vị trí trên bản đồ. |
| 3 | Điều phối viên chọn 1 Shipper phù hợp. | 3a | Hệ thống kiểm tra BR\_assignOrder\_02 (Shipper Active) và BR\_assignOrder\_03 (chưa gán đơn khác). |
| 4 | Điều phối viên bấm "Xác nhận phân công". | 4a | Hệ thống gán Shipper, chuyển trạng thái sang "Chờ xác nhận", đẩy đơn vào «centralBuffer» Danh sách đơn phụ trách, cập nhật «datastore» Đơn giao hàng, gửi push notification đến Mobile App Shipper, hiển thị MSG\_AS\_01. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow : Không còn Shipper Active** | | | |
| 1 | Điều phối viên mở panel chọn Shipper. | 1a | Hệ thống phát hiện không có Shipper Active → hiển thị MSG\_AS\_02, nút "Xác nhận phân công" bị disable. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Process A : Đơn đã bị thay đổi trạng thái** | | | |
| 1 | Điều phối viên bấm "Xác nhận phân công". | 1a | Hệ thống phát hiện đơn không còn ở "Chờ phân công" → hiển thị MSG\_AS\_03, tự động làm mới danh sách. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Process B: Điều phối viên chủ động hủy đơn (thay vì phân công)** | | | |
| 1 | Điều phối viên bấm "Chọn hủy đơn giao hàng". | 1a | Hệ thống chuyển sang luồng "Hủy đơn đặt giao hàng từ điều phối viên", cập nhật «datastore» Đơn giao hàng (status = "Đã hủy"), gỡ đơn khỏi «centralBuffer» Danh sách các đơn chờ phân công, hiển thị MSG\_AS\_05. |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| **BR\_assignOrder\_01** | Phân quyền phân công | Chỉ Admin/Điều phối viên được phân công (liên kết QD01). |
| **BR\_assignOrder\_02** | Trạng thái Shipper | Chỉ phân công cho Shipper "Active" (liên kết QD02). |
| **BR\_assignOrder\_03** | Phân công duy nhất | 1 đơn tại 1 thời điểm chỉ gán cho tối đa 01 Shipper. |
| **BR\_assignOrder\_04** | Trạng thái đơn được phân công | Chỉ phân công đơn ở trạng thái "Chờ phân công" trong «centralBuffer» Danh sách các đơn chờ phân công. |
| **BR\_assignOrder\_05** | Chuyển trạng thái tự động | Sau phân công, trạng thái phải tự động đổi sang "Chờ xác nhận". |

**System Message**

|  |  |
| --- | --- |
| **MSG\_AS\_01** | "Phân công đơn cho Shipper thành công. Đã gửi thông báo đến Shipper." |
| **MSG\_AS\_02** | "Hiện không có Shipper nào ở trạng thái hoạt động. Vui lòng thử lại sau." |
| **MSG\_AS\_03** | "Đơn hàng đã được cập nhật trạng thái bởi thao tác khác. Vui lòng làm mới danh sách." |
| **MSG\_AS\_04** | "Không thể kết nối đến máy chủ. Vui lòng kiểm tra đường truyền." |
| **MSG\_AS\_05** | "Đã hủy đơn thành công. Đơn được gỡ khỏi danh sách chờ phân công." |

### Usecase **Theo dõi vị trí các shipper**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Theo dõi vị trí các shipper | **Code** | UC02 |
| **Description** | Cho phép Điều phối viên theo dõi vị trí của các shipper đang hoạt động theo thời gian thực trên bản đồ tổng quan quản trị | | |
| **Actor** | Điều phối viên | **Trigger** | Điều phối viên nhấn chọn mục "Theo dõi vị trí Shipper" trên thanh menu điều hướng. |
| **Pre-condition** | (1) Người dùng đã đăng nhập thành công vào hệ thống với quyền hạn Điều phối viên/Admin  (2) | | |
| **Post condition** | Bản đồ hiển thị trực quan và cập nhật liên tục các điểm tọa độ vị trí của các Shipper | | |
| **Error situations** | Shipper bị mất kết nối mạng Internet hoặc mất tín hiệu GPS đột ngột | | |
| **System state in error situations** | Hệ thống giữ nguyên biểu tượng định vị của Shipper nhưng đóng băng hiển thị tại vị trí cuối cùng nhận được | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Giám sát vị trí thời gian thực thành công** | | | |
| 1 | Điều phối viên truy cập vào tính năng bản đồ giám sát tổng quan (BM02) | 2 | Hệ thống lọc danh sách các Shipper có trạng thái hoạt động "Active" (BR\_shipperTracking\_01) |
|  |  | 3 | 3. Hệ thống tiếp nhận dữ liệu tọa độ GPS từ thiết bị Shipper và hiển thị trực quan lên bản đồ điều phối (BR\_shipperTracking\_02). |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Process: Shipper bị mất kết nối mạng Internet hoặc mất tín hiệu GPS đột ngột** | | | |
|  |  | 3a | Hệ thống hiển thị vị trí cuối cùng nhận được từ shipper đó (BR\_shipper\_Tracking\_04) |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| **(BR\_shipperTracking\_01)** | Quyền truy cập theo dõi | Chỉ tài khoản có role Admin/ Điều phối viên mới được thực hiện thao tác theo dõi vị trí các shipper |
| **(BR\_shipperTracking\_02)** | Đối tượng theo dõi | Chỉ thực hiện theo dõi các shipper có trạng thái hoạt động "Active" |
| **(BR\_shipperTracking\_04)** | Vị trí khi mất kết nối với shipper | Trường hợp có shipper mất kết nối mạng, hiển thị vị trí cuối cùng nhận được từ shipper đó |

### Usecase **Nhận đơn hàng**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Nhận đơn hàng | **Code** | UC03 |
| **Description** | Cho phép Shipper xem chi tiết đơn hàng vừa được Điều phối viên phân công và xác nhận tiếp nhận để thực hiện giao hàng. | | |
| **Actor** | Shipper | **Trigger** | Shipper nhận push notification về đơn hàng mới được phân công trên ứng dụng di động. |
| **Pre-condition** | (1) Shipper đã đăng nhập app với vai trò Shipper và trạng thái "Active";  (2) Có đơn được Điều phối viên phân công trong «centralBuffer» Danh sách đơn phụ trách;  (3) Đơn đang ở trạng thái "Chờ xác nhận". | | |
| **Post condition** | Đơn chuyển từ "Chờ xác nhận" sang "Chờ giao hàng"; đơn tiếp tục nằm trong danh sách đơn phụ trách của Shipper. | | |
| **Error situations** | (a) Shipper không thao tác trong 60 giây kể từ khi nhận notification;  (b) Điều phối viên hủy đơn trước khi Shipper xác nhận;  (c) Mất kết nối mạng khi Shipper gửi phản hồi. | | |
| **System state in error situations** | (a) Hệ thống áp dụng BR\_TakingOrder\_02, tự động từ chối đơn sau 60 giây và hiển thị MSG\_TO\_02;  (b) Hệ thống cập nhật đơn sang "Đã hủy", gỡ khỏi danh sách đơn phụ trách và hiển thị MSG\_TO\_03;  (c) Hệ thống không ghi nhận phản hồi, giữ nguyên trạng thái hiện tại và hiển thị MSG\_TO\_04. | | |
|  |  | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Nhận đơn thành công** | | | |
| 1 | Shipper nhận push notification "Bạn có 1 đơn hàng mới". | 1a | Mobile App hiển thị màn hình thông tin đơn + 2 nút [Xác nhận] / [Từ chối]. Hệ thống đọc «centralBuffer» Danh sách đơn phụ trách và «datastore» Đơn giao hàng. |
| 2 | Shipper bấm "Xem chi tiết" (include UC05). | 2a | Hệ thống hiển thị thông tin chi tiết: mã đơn, COD, hạn chót, người gửi/nhận, khối lượng. |
| 3 | Shipper bấm "Xác nhận đơn giao hàng" trong vòng 60 giây. | 3a | Hệ thống kiểm tra BR\_TakingOrder\_01, chuyển trạng thái sang "Chờ giao hàng", cập nhật «datastore» Đơn giao hàng, hiển thị MSG\_TO\_01. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Tự động từ chối sau 1 phút** | | | |
| 1 | Shipper không thao tác (không bấm Xác nhận hoặc Từ chối). | 1a | Sau 60 giây, hệ thống tự động từ chối (BR\_TakingOrder\_02), hiển thị MSG\_TO\_02. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Process A: Shipper từ chối đơn** | | | |
| 1 | Shipper bấm "Từ chối đơn giao hàng". | 1a | Hệ thống kiểm tra BR\_cancelByShipper\_02/03, gỡ đơn khỏi «centralBuffer» Danh sách đơn phụ trách, cập nhật «datastore» Đơn giao hàng, đẩy lại vào «centralBuffer» Danh sách các đơn chờ phân công, hiển thị MSG\_TO\_05. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Process B: Điều phối viên hủy đơn trước khi Shipper xác nhận** | | | |
| 1 | Shipper bấm "Xác nhận đơn giao hàng" hoặc đang xem đơn. | 1a | Hệ thống phát hiện đơn đã bị Điều phối viên hủy (BR\_cancelByDispatcher\_01) → cập nhật «datastore» Đơn giao hàng (status = "Đã hủy"), gỡ khỏi «centralBuffer» Danh sách đơn phụ trách, hiển thị MSG\_TO\_03 trên Mobile App. |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| **BR\_TakingOrder\_01** | Quyền tiếp nhận đơn | Shipper chỉ được xem/xác nhận đơn được phân công cho chính mình (từ «centralBuffer» Danh sách đơn phụ trách). |
| **BR\_TakingOrder\_02** | Tự động từ chối | Nếu shipper không thực hiện bất kì thao tác [Từ chối đơn giao hàng] hay [Xác nhận đơn giao hàng] trên giao diện sau 1 phút, hệ thống sẽ tự động từ chối đơn giao hàng. |
| **BR\_cancelByShipper\_02** | Giới hạn từ chối | Shipper chỉ được từ chối tối đa 03 đơn/ngày (liên kết QD29). |
| **BR\_cancelByShipper\_03** | Thời hạn từ chối | Chỉ được từ chối trong 60 giây đầu tiên (liên kết QD30). |
| **BR\_cancelByDispatcher\_01** | Hủy đơn từ Điều phối viên | Điều phối viên có thể hủy đơn ở bất kỳ trạng thái nào trước khi đơn hoàn tất; hệ thống phải thông báo Shipper. |

**System Message**

|  |  |
| --- | --- |
| **MSG\_TO\_01** | "Xác nhận tiếp nhận đơn hàng thành công. Hãy bắt đầu hành trình giao hàng." |
| **MSG\_TO\_02** | "Đơn hàng đã được tự động từ chối do quá thời gian phản hồi." |
| **MSG\_TO\_03** | "Đơn hàng đã bị Điều phối viên hủy. Đơn được gỡ khỏi danh sách của bạn." |
| **MSG\_TO\_04** | "Mất kết nối mạng. Vui lòng kiểm tra Internet và thử lại." |
| **MSG\_TO\_05** | "Đã từ chối đơn hàng. Đơn được trả về danh sách chờ phân công." |

### Usecase **Cập nhật trạng thái giao hàng: Đang giao**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Cập nhật trạng thái giao hàng: Đang giao | **Code** | UC04 |
| **Description** | Cho phép Shipper cập nhật trạng thái đơn từ "Chờ giao hàng" sang "Đang giao" trên Mobile App khi bắt đầu lộ trình. | | |
| **Actor** | Shipper | **Trigger** | Shipper bấm nút "Bắt đầu giao hàng" trên Mobile App. |
| **Pre-condition** | (1) Shipper đã xác nhận nhận đơn giao hàng  (2) Đơn ở trạng thái "Chờ giao hàng";  (3) GPS điện thoại đã bật và cấp quyền. | | |
| **Post condition** | Đơn chuyển sang "Đang giao"; khởi động luồng GPS ngầm; đồng thời mở khóa tính năng xem tuyến đường giao hàng, hiển thị ô thêm ảnh minh chứng và 2 nút: “Giao thất bại” và “Giao thành công” | | |
| **Error situations** | (a) GPS bị tắt/chưa cấp quyền;  (b) Cố cập nhật đơn không thuộc về Shipper;  (c) Điều phối viên hủy đơn trong lúc Shipper chuẩn bị giao;  (d) Mất kết nối mạng. | | |
| **System state in error situations** | Đơn giữ nguyên "Chờ giao hàng"; không khởi động GPS; log lỗi. | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Cập nhật trạng thái thành công** | | | |
| 1 | 1. Shipper mở Mobile App, vào màn hình chi tiết đơn cần giao. | 1a | App hiển thị thông tin đơn + nút "Bắt đầu giao hàng" (đọc từ «datastore» Đơn giao hàng). |
| 2 | 2. Shipper bấm "Bắt đầu giao hàng". | 2a | Hệ thống kiểm tra BR\_updateOrderStatus\_01 và quyền GPS. |
| 3 | 3. Shipper xác nhận cho phép GPS (nếu được hỏi). | 3a | Hệ thống chuyển trạng thái sang "Đang giao", khởi động GPS tracking ngầm, cập nhật «datastore» Đơn giao hàng, hiển thị MSG\_US\_01. Đồng thời mở khóa tính năng xem tuyến đường giao hàng, hiển thị ô thêm ảnh minh chứng và 2 nút: “Giao thất bại” và “Giao thành công” |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: GPS bị tắt hoặc chưa cấp quyền** | | | |
| 1 | Shipper bấm "Bắt đầu giao hàng". | 1a | 1a. App phát hiện GPS chưa bật → hiển thị MSG\_US\_02, dẫn Shipper vào Cài đặt thiết bị. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Process A: Không phải đơn của Shipper** | | | |
| 1 | Shipper cố cập nhật đơn không thuộc về mình. | 1a | Hệ thống chặn theo BR\_updateOrderStatus\_01 → MSG\_US\_03. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Process B: Điều phối viên hủy đơn** | | | |
| 1 | Shipper bấm "Bắt đầu giao hàng" sau khi đơn đã bị Điều phối viên hủy. | 1a | Hệ thống phát hiện đơn ở trạng thái "Đã hủy" (BR\_cancelByDispatcher\_01), gỡ khỏi «centralBuffer» Danh sách đơn phụ trách, cập nhật «datastore» Đơn giao hàng, hiển thị MSG\_US\_05. |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| **BR\_updateOrderStatus\_01** | Quyền cập nhật trạng thái | Chỉ Shipper được giao đơn mới được cập nhật trạng thái (liên kết QD06). |
| **BR\_updateOrderStatus\_02** | Mở khóa theo dõi cho khách | Sau khi cập nhật "Đang giao", hệ thống phải mở khóa UC12 cho khách hàng. |
| **BR\_collectCoordinates\_01** | Khởi động GPS ngầm | Hệ thống bắt buộc khởi động GPS tracking khi đơn chuyển sang "Đang giao" (liên kết QD10). |
| **BR\_cancelByDispatcher\_01** | Hủy đơn từ Điều phối viên | Đơn ở trạng thái "Đã hủy" không thể chuyển sang "Đang giao". |

**System Message**

|  |  |
| --- | --- |
| **MSG\_US\_01** | "Đã bắt đầu giao đơn hàng. Chúc bạn giao hàng an toàn." |
| **MSG\_US\_02** | "Vui lòng bật GPS và cấp quyền vị trí cho ứng dụng để bắt đầu giao hàng." |
| **MSG\_US\_03** | "Bạn không có quyền cập nhật trạng thái đơn hàng này." |
| **MSG\_US\_04** | "Không thể cập nhật trạng thái do lỗi kết nối. Vui lòng thử lại." |
| **MSG\_US\_05** | "Đơn hàng đã bị Điều phối viên hủy. Vui lòng kiểm tra danh sách đơn." |

### Usecase **Xem chi tiết thông tin đơn hàng**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Xem chi tiết thông tin đơn giao hàng | **Code** | UC05 |
| **Description** | Cho phép Shipper xem thông tin chi tiết đơn hàng được phân công ở dạng chỉ đọc trên Mobile App. | | |
| **Actor** | Shipper | **Trigger** | Shipper bấm vào đơn hàng trong danh sách các đơn chờ giao, đang giao |
| **Pre-condition** | (1) Shipper đã đăng nhập;  (2) Đơn được phân công cho chính Shipper (có trong «centralBuffer» Danh sách đơn phụ trách);  (3) Đơn ở trạng thái "Chờ giao hàng" hoặc "Đang giao". | | |
| **Post condition** | Hiển thị thông tin đơn hàng (đọc từ «datastore» Đơn giao hàng) ở dạng read-only; Shipper có thể chuyển sang UC06 hoặc gọi điện người gửi/nhận. | | |
| **Error situations** | (a) Đơn không thuộc về Shipper;  (b) Đơn đã ở "Đã giao"/"Đã hủy" → chỉ xem lịch sử;  (c) Lỗi tải dữ liệu;  (d) Điều phối viên vừa hủy đơn. | | |
| **System state in error situations** | Không hiển thị chi tiết hoặc hiển thị ở chế độ lịch sử/cảnh báo. | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Xem chi tiết thành công** | | | |
| 1 | Shipper chọn 1 đơn từ danh sách công việc. | 1a | Hệ thống kiểm tra BR\_viewOrderInfo\_01 trên «centralBuffer» Danh sách đơn phụ trách. |
| 2 | Shipper đợi tải dữ liệu. | 2a | Đọc «datastore» Đơn giao hàng, hiển thị thông tin chi tiết ở dạng read-only. |
| 3 | Shipper có thể bấm "Xem tuyến đường” hoặc tiến hành đăng tải ảnh minh chứng . |  |  |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Đơn không thuộc Shipper** | | | |
| 1 | Shipper truy cập đơn không thuộc về mình. | 1a | Hệ thống chặn theo BR\_viewOrderInfo\_01 → MSG\_VO\_01. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Process A: Đơn đã kết thúc vòng đời** | | | |
| 1 | Shipper truy cập đơn ở "Đã giao"/"Đã hủy". | 1a | Hệ thống hiển thị chế độ lịch sử + MSG\_VO\_02. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Process B: Điều phối viên vừa hủy đơn** | | | |
| 1 | Shipper xem chi tiết đơn vừa bị hủy. | 1a | Hệ thống phát hiện đơn "Đã hủy" do Điều phối viên (BR\_cancelByDispatcher\_01), gỡ khỏi «centralBuffer» Danh sách đơn phụ trách, hiển thị MSG\_VO\_04. |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| **BR\_viewOrderInfo\_01** | Quyền xem chi tiết | Chỉ Shipper được phân công đơn mới có quyền xem chi tiết (liên kết QD07). |
| **BR\_viewOrderInfo\_02** | Chỉ đọc | Thông tin hiển thị ở dạng read-only, không cho phép Shipper chỉnh sửa. |
| **BR\_cancelByDispatcher\_01** | Hủy đơn từ Điều phối viên | Đơn bị hủy phải được thông báo ngay cho Shipper khi xem chi tiết. |

**System Message**

|  |  |
| --- | --- |
| **MSG\_VO\_01** | "Đơn hàng không tồn tại hoặc bạn không có quyền xem." |
| **MSG\_VO\_02** | "Đơn hàng đã được hoàn tất hoặc đã hủy. Chỉ hiển thị ở chế độ lịch sử." |
| **MSG\_VO\_03** | "Không thể tải thông tin đơn hàng. Vui lòng thử lại." |
| **MSG\_VO\_04** | "Đơn hàng vừa bị Điều phối viên hủy. Đơn đã được gỡ khỏi danh sách của bạn." |

### Usecase **Xem chi tiết tuyến đường giao hàng**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Xem chi tiết tuyến đường giao hàng | **Code** | UC06 |
| **Description** | Cho phép Shipper xem tuyến đường ngắn nhất từ vị trí hiện tại đến điểm giao trên bản đồ tích hợp trong Mobile App. | | |
| **Actor** | Shipper | **Trigger** | Shipper bấm "Xem tuyến đường" trên Mobile App. |
| **Pre-condition** | (1) Đơn ở trạng thái "Đang giao";  (2) Điện thoại có Internet và GPS đang bật;  (3) API bản đồ hoạt động bình thường. | | |
| **Post condition** | Hiển thị bản đồ với tuyến đường tối ưu, marker Shipper và điểm giao; tự động cập nhật khi đi sai tuyến | | |
| **Error situations** | (a) Mất kết nối Internet;  (c) API bản đồ không phản hồi;  (d) Đơn không phải "Đang giao";  (e) Điều phối viên hủy đơn trong lúc Shipper đang xem tuyến đường. | | |
| **System state in error situations** | Bản đồ giữ trạng thái cuối hoặc hiển thị thông báo lỗi. | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Xem tuyến đường thành công** | | | |
| 1 | Shipper bấm "Xem tuyến đường" trên Mobile App. | 1a | Hệ thống kiểm tra BR\_viewRoute\_01, lấy tọa độ Shipper qua GPS, đọc địa chỉ giao từ «datastore» Đơn giao hàng. |
| 2 | Shipper chờ tính toán. | 2a | Hệ thống gọi API bản đồ, hiển thị bản đồ với marker Shipper (xanh), điểm giao (đỏ), tuyến đường và ETA. |
| 3 | Shipper di chuyển theo tuyến đường. | 3a | Hệ thống cập nhật định kỳ vị trí, tự động tính lại khi đi sai tuyến (BR\_viewRoute\_04), hiển thị MSG\_VR\_01. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Mất kết nối Internet** | | | |
| 1 | Mất Internet khi đang xem. | 1a | Hệ thống hiển thị MSG\_VR\_02, giữ bản đồ trạng thái cuối, dừng cập nhật real-time. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Alternative Process C: Điều phối viên hủy đơn trong lúc xem tuyến** | | | |
| 1 | Shipper đang theo bản đồ thì Điều phối viên hủy đơn. | 1a | Hệ thống phát hiện đơn "Đã hủy" (BR\_cancelByDispatcher\_01), cập nhật «datastore» Đơn giao hàng, gỡ khỏi «centralBuffer» Danh sách đơn phụ trách, hiển thị MSG\_VR\_06 và dừng điều hướng. |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| **BR\_viewRoute\_01** | Phạm vi xem tuyến đường | Chỉ xem địa chỉ và tuyến đường của các đơn do mình phụ trách. |
| **BR\_viewRoute\_02** | Hiển thị đầy đủ marker | Bản đồ phải hiển thị rõ vị trí Shipper, điểm giao, khoảng cách và ETA. |
| **BR\_viewRoute\_03** | Tuyến đường tối ưu | Tuyến đường được đề xuất phải là ngắn nhất/thuận tiện nhất. |
| **BR\_viewRoute\_04** | Tự động cập nhật lộ trình | Khi Shipper đi sai tuyến, hệ thống phải tự động tính lại. |
| **BR\_cancelByDispatcher\_01** | Hủy đơn từ Điều phối viên | Phải dừng điều hướng và thông báo Shipper ngay khi đơn bị hủy. |

**System Message**

|  |  |
| --- | --- |
| **MSG\_VR\_01** | "Đã cập nhật lại tuyến đường tối ưu." |
| **MSG\_VR\_02** | "Mất kết nối mạng. Bản đồ hiển thị dữ liệu cuối cùng." |
| **MSG\_VR\_03** | "Không thể xác định vị trí chính xác. Vui lòng ra khu vực thoáng để bắt sóng GPS." |
| **MSG\_VR\_04** | "Chức năng xem tuyến đường chỉ khả dụng khi đơn ở trạng thái Đang giao." |
| **MSG\_VR\_05** | "Dịch vụ bản đồ tạm thời không khả dụng. Vui lòng thử lại sau." |
| **MSG\_VR\_06** | "Đơn hàng đã bị Điều phối viên hủy. Hệ thống dừng điều hướng." |

### Usecase **Thu thập tọa độ GPS shipper**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Thu thập tọa độ GPS shipper | **Code** | UC07 |
| **Description** | Ứng dụng di động tự động chạy ngầm, liên tục thu thập tọa độ GPS của Shipper theo chu kỳ và gửi về máy chủ. | | |
| **Actor** | shipper | **Trigger** | Khi shipper vào app, tự động chuyển sang trạng thái “Active” |
| **Pre-condition** | Shipper phải đăng nhập trên hệ thống và thiết bị di động đã cấp quyền truy cập vị trí (GPS) cho ứng dụng. | | |
| **Post condition** | Tọa độ vị trí hiện tại của shipper được thu thập định kỳ, lưu trữ và cập nhật liên tục trên hệ thống máy chủ. | | |
| **Error situations** | (1) Thiết bị di động của shipper không cấp quyền cho hệ thống lấy vị trí  (2) Mất kết nối mạng (Internet) trong quá trình đang di chuyển | | |
| **System state in error situations** | (1) Hiển thị thông báo MS\_CollectCoordinates\_01 tới shipper  (2) Tự động lưu trữ tọa độ tạm thời vào bộ nhớ cục bộ (cache) của thiết bị và chờ đồng bộ. | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Thu thập và gửi tọa độ GPS thành công** | | | |
| 1 | Đăng nhập thành công vào hệ thống với role “Shipper” | 2 | Ghi nhận tài khoản của shipper đang “Active”, tự động kích hoạt tiến trình chạy ngầm thu thập tọa độ |
|  |  | 3 | Ứng dụng trên thiết bị Shipper phát hiện Shipper di chuyển (khoảng cách > 20m) |
|  |  | 4 | Sau khi thu thập được tọa độ, gửi thông tin tọa độ về máy chủ và lưu làm lần cuối lấy được vị trí shipper |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Thiết bị không cấp quyền lấy vị trí** | | | |
|  |  | 3a | Hệ thống phát hiện không thể lấy được tín hiệu GPS. Hiển thị thông báo MS\_CollectCoordinates\_01 trên màn hình thiết bị của shipper. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Mất kết nối mạng** | | | |
|  |  | 4b | Kích hoạt cơ chế offline, tự động lưu tạm lịch sử tọa độ GPS vào bộ nhớ đệm (cache) của ứng dụng. |
| 5b | Shipper kết nối lại được mạng Internet | 6b | Nhận diện có kết nối trở lại, hệ thống đóng gói dữ liệu tọa độ đã được lưu ở bộ nhớ đệm và đẩy chúng lên máy chủ |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| BR\_collectCoordinates\_01 | Chạy ngầm liên tục | Phải thực hiện chạy ngầm từ lúc shipper bắt đầu ca làm việc cho đến khi kết thúc ca làm việc. |
| BR\_collectCoordinates\_02 | Chặn tắt thủ công | Không cho phép shipper tự ý tắt thủ công tính năng thu thập tọa độ trên ứng dụng. |
| BR\_collectCoordinates\_03 | Khoảng cách kích hoạt GPS | Hệ thống chỉ gửi tọa độ GPS mới lên Server khi Shipper di chuyển tối thiểu **20 mét** so với vị trí đã gửi trước đó |
| BR\_collectCoordinates\_04 | Gửi dữ liệu lên máy chủ | Phải thực hiện gửi dữ liệu vị trí về hệ thống máy chủ sau khi thu thập được từ thiết bị. |
| BR\_collectCoordinates\_05 | Xử lý khi mất kết nối | Trường hợp mất kết nối, ứng dụng phải tự động lưu tạm lịch sử tọa độ GPS tính từ lúc mất kết nối vào bộ nhớ tạm. Sau khi có lại kết nối, phải thực hiện đồng bộ với hệ thống. |

**System Message**

|  |  |
| --- | --- |
| MS\_CollectCoordinates\_01 | "Ứng dụng LogiRoute cần quyền truy cập vị trí (Luôn cho phép) để điều phối đơn hàng. Vui lòng vào Cài đặt và cấp quyền để có thể bắt đầu ca làm việc."  Message thông báo khi hệ thống phát hiện thiết bị di động của shipper không cấp quyền vị trí. |

### Usecase Đăng tải ảnh minh chứng

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Đăng tải ảnh minh chứng | **Code** | UC08 |
| **Description** | Cho phép Shipper chụp và đăng tải ảnh minh chứng giao hàng trực tiếp từ camera tích hợp trong Mobile App. UC này là tiền đề BẮT BUỘC để mở khóa UC "Xác nhận giao hàng thành công"/"Xác nhận giao hàng thất bại". | | |
| **Actor** | Shipper | **Trigger** | Shipper bấm "Tải ảnh minh chứng" trên Mobile App khi đã đến điểm giao. |
| **Pre-condition** | (1) Đơn ở trạng thái "Đang giao";  (2) Có Internet (hoặc cache để đồng bộ sau). | | |
| **Post condition** | Ảnh được hiển thị lên giao diện thay cho khung nhập ảnh lúc ban đầu; mở khóa nút "Giao thất bại" và “Giao thành công” | | |
| **Error situations** | (c) Upload thất bại;  (d) Hệ thống không được cấp quyền truy cập ứng dụng ảnh của thiết bị | | |
| **System state in error situations** | (c) Hiển thị thông báo **MSG\_CI\_03**  (d) Hiển thị thông báo **MSG\_CI\_04** | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow A: Đăng tải thành công** | | | |
| 1 | Shipper đến điểm giao, mở Mobile App, bấm "Đăng tải ảnh minh chứng". | 1a | Mở giao diện đăng tải hình từ ứng dụng chứa ảnh của shipper. |
| 2 | Chọn ảnh và nhấn đăng tải hình | 2a | Ghi nhận ảnh minh chứng được đăng tải |
|  |  | 3a | Hiển thị ảnh minh chứng lên giao diện |
|  |  | 4a | Mở khóa 2 nút “Giao thành công” và “Giao thất bại”. |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow B: Shipper muốn xem ảnh minh chứng được đăng tải** | | | |
| 4 | Shipper bấm vào ảnh đang được hiển thị trên giao diện | 4a | Hiển thị ảnh minh chứng đã được đăng tải |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow A: Upload thất bại** | | | |
|  |  | 3a | Không thể ghi nhận được ảnh, hiển thị thông báo **MSG\_CI\_03** |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow B: Hệ thống không được cấp quyền truy cập ứng dụng ảnh của thiết bị** | | | |
|  |  | 1a | Không thể truy cập và ứng dụng có ảnh, hiển thị thông báo **MSG\_CI\_04** |

**System Message**

|  |  |
| --- | --- |
| **MSG\_CI\_03** | "Đăng tải thất bại do mất kết nối. Ảnh đã được lưu và sẽ tự động đồng bộ khi có mạng." |
| **MSG\_CI\_04** | Ứng dụng không truy cập được ảnh. Vui lòng cấp quyền cho phép truy cập. |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| **BR\_CaptureOrderImage\_01** | Ràng buộc giữa ảnh và các nút chức năng | BR\_CaptureOrderImage\_01: Khi upload ảnh minh chứng thành công, phải mở khóa 2 nút "Giao thất bại" và "Giao thành công" ngay trên giao diện |

### Usecase Xác nhận giao hàng thành công

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Xác nhận giao hàng thành công | **Code** | UC09 |
| **Description** | Cho phép Shipper xác nhận hàng đã được giao thành công cho khách hàng, sau đó hệ thống cập nhật trạng thái đơn hàng và lưu mốc thời gian hoàn thành. | | |
| **Actor** | Shipper | **Trigger** | Shipper bấm nút “Xác nhận đã giao” sau khi đã hoàn tất giao tới tay khách hàn |
| **Pre-condition** | (1) Shipper đã đăng nhập ứng dụng, trạng thái "Active"  (2) Đơn hàng đang ở trạng thái "Đang giao" | | |
| **Post condition** | Ghi nhận thành công vị trí, mốc thời gian đã xác nhận của shipper. Đơn hàng chuyển sang trạng thái "Đã giao" | | |
| **Error situations** | (1) Ghi nhận vị trí hoặc thời gian thất bại  (2) Shipper chọn “Hủy” trong thông báo xác nhận lại của hệ thống  (3) Đơn hàng đã được xác nhận “Đã giao” hoặc “Đã hủy” từ trước đó | | |
| **System state in error situations** | (1) Hiển thị thông báo MS\_ConfirmDelivery\_01  (2) Trả về giao diện chi tiết đơn giao hàng  (3) Hiển thị thông báo MS\_ConfirmDelivery\_04 | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Xác nhận giao hàng thành công** | | | |
| 1 | Shipper bấm nút “Giao thành công” tại giao diện chi tiết đơn hàng | 2 | Hệ thống hỏi xác nhận lại bằng dòng thông báo MS\_ConfirmDelivery\_02 |
| 3 | Nhấn nút “Xác nhận” | 4 | Tiến hành lưu mốc thời gian xác nhận đã giao cũng như vị trí xác nhận. |
|  |  | 5 | Chuyển trạng thái đơn vận chuyển thành “Dã giao” |
|  |  | 6 | Hiển thị thông báo MS\_ConfirmDelivery\_03 |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Ghi nhận vị trí hoặc thời gian thất bại** | | | |
|  |  | 5a | Không thể ghi nhận vị trí hoặc thời gian xác nhận. Hiển thị thông báo MS\_ConfirmDelivery\_01 |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Shipper chọn “Hủy” trong thông báo xác nhận lại của hệ thống** | | | |
| 3b | Nhấn nút “Hủy” | 4b | Trả về giao diện chi tiết đơn giao hàng |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Đơn hàng đã được xác nhận “Đã giao” hoặc “Đã hủy” từ trước đó** | | | |
|  |  | 6c | Phát hiện đơn vận chuyển đang ở trạng thái “Đã giao” hoặc “Đã hủy”. Hiển thị thông báo MS\_ConfirmDelivery\_04 |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| BR\_confirmShipping\_01 | Điều kiện để xác nhận | Hệ thống chỉ có thể xác nhận giao đơn giao hàng thành công sau khi shipper đã thực hiện thành công bước chụp và đăng tải ảnh minh chứng |
| BR\_confirmShipping\_02 | Cập nhật trạng thái | Ngay sau khi xác nhận đơn hàng thành công, hệ thống ghi nhận mốc thời gian hoàn thành và chuyển trạng thái đơn hàng từ "Đang giao" sang "Đã giao" |
| BR\_confirmShipping\_03 | Trạng thái yêu cầu | Chỉ có thể thực hiện xác nhận giao hàng đối với đơn vận chuyển trong trạng thái “Đang giao” |

**System Message**

|  |  |
| --- | --- |
| MS\_ConfirmDelivery\_01 | Không thể ghi nhận vị trí hoặc thời gian xác nhận. Vui lòng kiểm tra lại kết nối Internet |
| MS\_ConfirmDelivery\_02 | Xác nhận đã giao thành công tới khách hàng?  Message thông báo khi Shipper chưa đính kèm ảnh minh chứng |
| MS\_ConfirmDelivery\_03 | Đã xác nhận giao hàng thành công  Message thông báo khi Shipper hoàn tất xác nhận đã giao hàng |
| MS\_ConfirmDelivery\_04 | Đơn hàng đã được xác nhận giao hoặc đã bị hủy bởi điều phối viên từ trước  Message thông báo khi đơn hàng mà shipper chọn để xác nhận đã trong trạng thái “Đã giao” từ trước |

### Use Case Đặt đơn vận chuyển

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Đặt đơn vận chuyển | **Code** | UC10 |
| **Description** | Cho phép Khách hàng tạo yêu cầu vận chuyển/giao hàng thông qua ứng dụng di động | | |
| **Actor** | Khách hàng | **Trigger** | Người dùng bấm nút "Đặt đơn" hoặc chọn chức năng tạo đơn |
| **Pre-condition** | Người dùng đã đăng nhập thành công vào hệ thống | | |
| **Post condition** | Đơn hàng được tạo thành công trên hệ thống với trạng thái mặc định ban đầu là "Chờ phân công" | | |
| **Error situations** | 1. Khách hàng bỏ trống các trường thông tin bắt buộc (Địa chỉ, SĐT, thông tin hàng hóa...) | | |
| **System state in error situations** | 1. Hệ thống hiển thị thông báo MSG10 | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Đặt đơn thành công** | | | |
| 1 | Khách hàng nhập đầy đủ các thông tin bắt buộc: Thông tin người gửi, thông tin người nhận (Họ tên, SĐT, địa chỉ), thông tin hàng hóa (Loại hàng, khối lượng, số lượng) tại màn hình tạo đơn | 2 | Hệ thống tự động tính toán khoảng cách và hiển thị phí cước vận chuyển dự kiến dựa trên thông tin đã nhập |
| 3 | Khách hàng kiểm tra chi phí và nhấn nút "Đặt đơn" | 4 | Sau khi xác nhận đặt đơn thành công, hệ thống lưu thông tin đơn hàng với trạng thái "Chờ giao" và hiển thị thông báo thành công |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Thiếu thông tin bắt buộc** | | | |
| 1 | Khách hàng bỏ trống một trong các trường thông tin bắt buộc và nhấn "Đặt đơn" | 2 | Hệ thống không tạo đơn, giữ nguyên màn hình nhập liệu và hiển thị thông báo lỗi MSG10 |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| BR01 | Kiểm tra thông tin bắt buộc | Các thông tin về khách hàng bắt buộc phải được điền đầy đủ trước khi tạo yêu cầu vận chuyển. |
| BR02 | Tính toán cước phí tự động | Hệ thống phải tự động tính toán khoảng cách và hiển thị giá cước vận chuyển trước khi khách hàng bấm "Đặt đơn" |
| BR03 | Trạng thái đơn hàng mặc định | Trạng thái ban đầu của đơn hàng sau khi tạo thành công mặc định là "Chờ giao" |

**System Message**

|  |  |
| --- | --- |
| MSG10 | "Vui lòng điền đầy đủ các thông tin bắt buộc (Thông tin người nhận, Địa chỉ, Khối lượng...)” |

### Usecase **Theo dõi tiến độ đơn hàng**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Theo dõi tiến độ đơn hàng | **Code** | UC11 |
| **Description** | Cho phép Khách hàng xem lịch sử và tiến độ trạng thái hiện tại của đơn hàng đã đặt | | |
| **Actor** | Khách hàng | **Trigger** | Khách hàng bấm chọn một đơn hàng cụ thể trong danh sách đơn hoặc nhấn vào mục lịch sử |
| **Pre-condition** | Đơn hàng đã tồn tại trên hệ thống | | |
| **Post condition** | Hệ thống hiển thị chi tiết tiến trình xử lý của đơn hàng đó | | |
| **Error situations** | Không tìm thấy mã dữ liệu đơn hàng trong hệ thống hoặc lỗi kết nối máy chủ khiến dữ liệu không tải lên được | | |
| **System state in error situations** | Hệ thống hiển thị thông báo MSG11 | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Xem tiến độ đơn hàng thành công** | | | |
| 1 | Khách hàng truy cập vào danh sách đơn hàng và nhấn chọn đơn hàng cần theo dõi | 2 | Hệ thống truy xuất dữ liệu từ cơ sở dữ liệu và hiển thị mã đơn hàng, trạng thái đơn hàng hiện tại, cùng thời gian dự kiến được giao |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| BR01 | Bản quyền xem thông tin đơn | Khách hàng chỉ có thể xem đơn hàng của mình để đảm bảo tính bảo mật |
| BR02 | Thời gian dự kiến giao hàng | Hệ thống sẽ ước tính ngày mà đơn hàng sẽ được giao đến dựa trên khoảng cách và tình trạng vận chuyển hiện tại |

**System Message**

|  |  |
| --- | --- |
| MSG11 | Hệ thống hiển thị thông báo lỗi do truy xuất dữ liệu không thành công |

### Usecase Theo dõi vị trí shipper

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Theo dõi vị trí shipper | **Code** | UC12 |
| **Description** | Cho phép khách hàng theo dõi vị trí thực tế của shipper đang đảm nhận đơn hàng của mình trên bản đồ | | |
| **Actor** | Khách hàng | **Trigger** | Khách hàng nhấn vào nút "Xem vị trí shipper" khi đơn hàng đang ở trạng thái giao |
| **Pre-condition** | Đơn hàng phải ở trạng thái "Đang giao hàng" và Shipper đang bật chia sẻ vị trí GPS | | |
| **Post condition** | Hiển thị bản đồ định vị vị trí thực tế của Shipper và thời gian ước tính đến nơi | | |
| **Error situations** | 1. Thiết bị bị mất kết nối mạng 2. Bản đồ Google Map hiện đang gặp 1 số lỗi hiển thị | | |
| **System state in error situations** | 1. HIển thị thông báo MSG12 | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Theo dõi vị trí thành công** | | | |
| 1 | Khách hàng vào chi tiết đơn hàng đang ở trạng thái "Đang giao" và bấm nút "Xem vị trí shipper" | 2 | Hệ thống gọi kết nối với Hệ thống Bản đồ (OpenStreetMap) để lấy dữ liệu tọa độ thời gian thực được gửi lên từ thiết bị của Shipper |
|  |  | 3 | Hệ thống hiển thị vị trí của Shipper trên bản đồ theo thời gian thực và cập nhật thời gian ước tính đến nơi của Shipper |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Không lấy được vị trí Shipper** | | | |
| 1 | Khách hàng bấm nút "Xem vị trí shipper" nhưng Shipper đang tắt định vị hoặc mất kết nối mạng | 2 | Hệ thống hiển thị thông báo lỗi MSG12 |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| BR01 | Điều kiện xem vị trí | Khách hàng chỉ được cấp quyền xem vị trí thực tế của shipper khi đơn hàng thuộc quyền sở hữu của họ chuyển sang trạng thái "Đang giao hàng" |
| BR02 | Ước tính thời gian | Hệ thống sẽ ước tính thời gian mà shipper giao hàng tới địa điểm dựa trên vận tốc di chuyển và tuyến đường thực tế |

**System Message**

|  |  |
| --- | --- |
| MSG12 | "Không thể kết nối với định vị của Shipper vào lúc này. Vui lòng thử lại sau” |

### UseCase Xuất hóa đơn thanh toán

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Xuất hóa đơn thanh toán | **Code** | UC013 |
| **Description** | Hệ thống tự động khởi tạo và hiển thị hóa đơn thanh toán chi tiết cho khách hàng dựa trên phí dịch vụ thực tế sau khi đã xác nhận thanh toán thành công. | | |
| **Actor** | Khách hàng | **Trigger** | UC14 (Xác nhận thanh toán) vừa được hoàn tất. |
| **Pre-condition** | (a) Khách hàng phải thực hiện thanh toán thành công với hệ thống từ trước | | |
| **Post condition** | Hóa đơn mới được tạo và lưu trữ trên máy chủ hệ thống. Gửi MS\_PrintBill\_01 tới Khách hàng | | |
| **Error situations** |  | | |
| **System state in error situations** |  | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Xuất hóa đơn thành công** | | | |
| 1 | Khách hàng hoàn tất thanh toán (Include UC14). | 2 | Truy xuất thông tin của được ghi nhận từ giao dịch |
|  |  | 3 | Tạo thành một hóa đơn điện tử, lưu vào cơ sở dữ liệu của hệ thống. Gửi MS\_PrintBill\_01 tới Khách hàng |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| BR\_issueInvoice\_01 | Điều kiện xuất hóa | Chỉ xuất hóa đơn sau khi khách hàng đã thực hiện thanh toán thành công trước đó |
| BR\_issueInvoice\_02 | Thuộc tính dữ liệu | Hóa đơn kể từ khi được xuất ra chỉ là thông tin dạng "Chỉ đọc" |

**System Message**

|  |  |
| --- | --- |
| MS\_PrintBill\_01 | Bạn có hóa đơn điện tử vừa được tạo  Message thông báo sau khi hệ thống tạo hóa đơn thành công |

### Usecase **Xác nhận thanh toán**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Xác nhận thanh toán | **Code** | UC14 |
| **Description** | Xử lý việc kiểm tra, ghi nhận thanh toán tiền phí vận chuyển/giao hàng thông qua phương thức thanh toán mà khách hàng chọn | | |
| **Actor** | Khách hàng, Cổng thanh toán | **Trigger** | Hệ thống tự động gọi khi khách hàng thực hiện đặt đơn hoặc khách hàng bấm nút "Thanh toán" |
| **Pre-condition** | Đơn hàng đã có tổng chi phí vận chuyển hợp lệ | | |
| **Post condition** | Trạng thái hóa đơn chuyển sang "Đã thanh toán", ghi nhận giao dịch thành công | | |
| **Error situations** | Tài khoản/Thẻ của khách hàng không đủ số dư, hoặc Cổng thanh toán bên thứ ba (Ngân hàng) bị bảo trì, phản hồi chậm quá thời gian quy định (Timeout) | | |
| **System state in error situations** | Hệ thống hiển thị MSG14 | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Thanh toán trực tuyến thành công** | | | |
| 1 | Khách hàng chọn phương thức thanh toán trực tuyến (MoMo, VISA, Mastercard, PayPal) và thực hiện thao tác xác thực thanh toán trên giao diện | 2 | Hệ thống tự động kiểm tra và ghi nhận thanh toán từ cổng thanh toán bên thứ ba gửi về |
|  |  | 3 | Khi xác nhận thanh toán thành công, hệ thống chuyển trạng thái hóa đơn của đơn hàng thành "Đã thanh toán" |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Thanh toán thất bại/Hủy giao dịch** | | | |
| 1 | Khách hàng nhập sai thông tin thẻ/tài khoản hoặc chủ động hủy giao dịch trên giao diện cổng thanh toán | 2 | Hệ thống hiển thị thông báo lỗi MSG14 |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| BR01 | Tự động kiểm tra hóa đơn | Hệ thống phải tự động kiểm tra và ghi nhận thanh toán từ cổng thanh toán ngoại vi mà khách hàng chọn |
| BR02 | Chuyển trạng thái hóa đơn | Sau khi xác nhận thanh toán thành công, hệ thống chuyển trạng thái hóa đơn đơn hàng thành "Đã thanh toán" |

**System Message**

|  |  |
| --- | --- |
| MSG14 | Hệ thống hủy bỏ tiến trình thanh toán hiện tại, giữ nguyên trạng thái hóa đơn là "Chưa thanh toán", đồng thời trả người dùng về trang lựa chọn phương thức thanh toán để lựa chọn lại phương thức thanh toán |

### Usecase **Xem ảnh minh chứng**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Xem ảnh minh chứng | **Code** | UC15 |
| **Description** | Cho phép khách hàng xem lại hình ảnh làm bằng chứng xác nhận từ shipper sau khi chuyến đi giao hàng hoàn tất | | |
| **Actor** | Khách hàng, Shipper | **Trigger** | Khách hàng chọn xem ảnh xác nhận trong phần chi tiết của đơn hàng đã hoàn thành |
| **Pre-condition** | Đơn hàng phải ở trạng thái "Đã giao" và Shipper đã chụp ảnh tải lên hệ thống trước đó | | |
| **Post condition** | Hệ thống hiển thị hình ảnh minh chứng kèm các thông tin liên quan (URL ảnh, vị trí chụp) | | |
| **Error situations** | File ảnh chụp gửi lên bị lỗi do kết nối mạng hoặc bị xóa | | |
| **System state in error situations** | Hệ thống hiển thị thông báo MSG15 | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Xem ảnh thành công** | | | |
| 1 | Khách hàng vào chi tiết đơn hàng đã hoàn thành (Trạng thái "Đã giao") và nhấn vào mục "Xem ảnh minh chứng giao hàng" | 2 | Hệ thống truy xuất URL ảnh, thông tin vị trí được chụp từ hệ thống và hiển thị lên màn hình cho Khách hàng kiểm tra |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| BR01 | Trạng thái hiển thị | Khách hàng chỉ được phép xem ảnh minh chứng khi đơn hàng đang trong trạng thái "Đã giao" |
| BR02 | Bản quyền xem ảnh | Khách hàng chỉ được phép xem những hình ảnh minh chứng từ đơn hàng do chính tài khoản họ đã đặt |

**System Message**

|  |  |
| --- | --- |
| MSG15 | Hệ thống hiện thị thông báo file ảnh chụp gửi lên bị lỗi do kết nối mạng hoặc bị xóa |

### Usecase **Hủy đơn đặt giao hàng từ điều phối viên**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Hủy đơn đặt giao hàng từ điều phối viên | **Code** | UC016 |
| **Description** | Cho phép người điều phối (Admin) can thiệp hủy đơn hàng trên hệ thống khi phát hiện có sự cố hoặc bất thường. | | |
| **Actor** | Admin (Điều phối viên) | **Trigger** | Điều phối viên chọn “Hủy đơn hàng” trên danh sách các đơn đang được giao hoặc chờ được giao |
| **Pre-condition** | (1) Admin đã đăng nhập hệ thống Quản lý;  (2) Đơn hàng nằm trong danh sách các đơn hàng chờ được giao hoặc đang được giao. | | |
| **Post condition** | Đơn chuyển sang "Đã hủy" và gỡ bỏ khỏi luồng thực thi của Shipper | | |
| **Error situations** | Thao tác hủy khi đơn hàng đã hoàn tất Xác nhận giao hàng thành công  Thao tác hủy khi đơn hàng đang trong trạng thái “Đang giao” | | |
| **System state in error situations** | Hiển thị thông báo MS\_CancelDelivery\_03  Hiển thị thông báo MS\_CancelDelivery\_02 | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Hủy đơn đặt giao hàng thành công** | | | |
| 1 | 1. Admin bấm nút "Hủy đơn" đối với đơn hàng cụ thể trên danh sách các đơn đang được giao hoặc chờ được giao | 2 | Hiển thị thông báo MS\_CancelDelivery\_01 để xác nhận lại với Điều phối viên |
| 3 | Điều phối viên chọn “Xác nhận” | 4 | Trạng thái đơn giao hàng là “Chờ giao” hệ thống chuyển trạng thái đơn hàng thanh “Đã hủy” và gửi thông báo MS\_CancelDelivery\_04 tới Khách hàng |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Hủy khi đơn đang giao** | | | |
|  |  | 4a | Trạng thái đơn giao hàng là “Đang giao”, hệ thống gửi thông báo MS\_CancelDelivery\_02 tới Shipper |
|  |  | 5a | hệ thống chuyển trạng thái đơn hàng thanh “Đã hủy” và gửi thông báo MS\_CancelDelivery\_04 tới Khách hàng |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Process: Hủy khi đơn hàng đã giao** | | | |
|  |  | 4b | Trạng thái đơn hàng là “Đã giao”, hệ thống gửi thông báo MS\_CancelDelivery\_03 tới Điều phối viên |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| BR\_canceledByCoordinator\_01 | Điều kiện trạng thái | Chỉ có thể thao tác hủy khi đơn hàng đang ở trạng thái "Chờ giao", "Chờ nhận" hoặc "Đang giao" |
| BR\_canceledByCoordinator\_02 | Xử lý sau khi hủy | Trường hợp nếu đơn hàng ở trạng thái "Đang giao", phải thực hiện thông báo ngay lập tức tới thiết bị của shipper, đồng thời loại bỏ đơn hàng khỏi danh sách các đơn cần giao trên thiết bị của shipper và không cho phép điều phối viên và khách hàng xem vị trí shipper đang giao nữa |

**System Message**

|  |  |
| --- | --- |
| MS\_CancelDelivery\_01 | Bạn có chắc hủy đơn hàng của khách hàng?  Message thông báo khi hệ thống muốn xác nhận hủy đơn giao hàng của Khách hàng |
| MS\_CancelDelivery\_02 | Có một đơn hàng bạn phụ trách bị hủy |
| MS\_CancelDelivery\_03 | Đơn hàng đã được giao, không thể thao tác hủy |
| MS\_CancelDelivery\_04 | Đã hủy đơn giao hàng thành công |

### Usecase **Từ chối đơn đặt giao hàng từ shipper**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Từ chối đơn đặt giao hàng từ shipper | **Code** | UC017 |
| **Description** | Cho phép Shipper từ chối nhận đơn hàng trên ứng dụng di động kèm theo lý do từ chối cụ thể | | |
| **Actor** | Shipper | **Trigger** | Shipper chọn “Từ chối” khi trang thông báo nhận đơn hiện ra |
| **Pre-condition** | (1) Shipper có đơn hàng mới hiển thị pop-up yêu cầu tiếp nhận. | | |
| **Post condition** | Đơn hàng được dội ngược về hệ thống để người điều phối phân công cho người khác | | |
| **Error situations** | (a) Shipper đã từ chối giao đơn giao hàng 3 lần/ngày  (b) Shipper không nhập thông tin nào trong phần lý do cụ thể | | |
| **System state in error situations** | (a) Hiển thị thông báo MS\_DeniedOrder\_02  (b) Hiển thị thông báo MS\_DeniedOrder\_04 | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Từ chối đơn hàng thành công** | | | |
| 1 | Khi đơn xuất hiện trong tab “Đơn mới”, Shipper bấm "Từ chối đơn giao hàng". | 2 | Hệ thống đối chiếu thời gian thao tác với (BR\_cancelByShipper\_03). Nếu hợp lệ, hệ thống hiển thị form yêu cầu nhập/chọn lý do |
| 3 | Shipper chọn lý do từ chối cụ thể và nhấn “Gửi lý do” | 4 | Hệ thống kiểm tra số lần đã từ chối trong ngày (BR\_cancelByShipper\_02) |
|  |  | 5 | Hợp lệ, hệ thống thu hồi đơn khỏi ứng dụng của Shipper, đẩy đơn trở lại "Danh sách chờ phân công" của Admin. |
|  |  | 6 | Gửi thông báo BR\_cancelByShipper\_03 tới Điều phối viên |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow A: Shipper chọn lý do “Khác” khi từ chối** | | | |
| 3a | Shipper chọn lựa chọn “Khác” | 4a | Hiển thị ô văn bản để nhập lý do cụ thể |
| 5a | Nhập lý do cụ thể và nhấn “Gửi lý do” | 6a | Hệ thống kiểm tra số lần đã từ chối trong ngày (BR\_cancelByShipper\_02) |
|  |  | 7a | Hợp lệ, hệ thống thu hồi đơn khỏi ứng dụng của Shipper, đẩy đơn trở lại "Danh sách chờ phân công" của Admin. |
|  |  | 8a | Gửi thông báo BR\_cancelByShipper\_03 tới Điều phối viên |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Quá 3 lần từ chối của Shipper** | | | |
|  |  | 5b | Không hợp lệ vì Shipper đã từ chối 3 lần nhận đơn hàng trong cùng một ngày |
|  |  | 5b | Gửi thông báo MS\_DeniedOrder\_02 |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Shipper không nhập thông tin nào trong phần lý do cụ thể** | | | |
|  |  | 6ab | Phát hiện không có bất kì kí tự nào trong phần lý do cụ thể. Hiển thị thông báo MS\_DeniedOrder\_04 |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| BR\_cancelByShipper\_01 | Bắt buộc nhập lý do | Shipper bắt buộc phải chọn lý do từ chối cụ thể hoặc tự nhập trên giao diện văn bản nếu chọn [Từ chối đơn giao hàng]. |
| BR\_cancelByShipper\_02 | Giới hạn từ chối | Shipper chỉ có thể từ chối tối đa 03 đơn hàng trong 1 ngày. |
| BR\_cancelByShipper\_03 | Thời gian khả dụng | Quyền được từ chối của shipper chỉ được cấp trong 01 phút đầu khi nhận được đơn giao hàng. |

**System Message**

|  |  |
| --- | --- |
| MS\_DeniedOrder\_01 | Xác nhận từ chối?  Message thông báo khi hệ thống muốn xác nhận lại với shipper |
| MS\_DeniedOrder\_02 | Không thể từ chối vì bạn đã từ chối quá 3 lần trong ngày hôm nay  Message thông báo khi hệ thống muốn xác nhận lại với shipper |
| MS\_DeniedOrder\_03 | Đơn hàng bạn giao đã bị shipper từ chối  Message thông báo tới Điều phối viên khi Shipper từ chối giao đơn vận chuyển mà họ phân công |
| MS\_DeniedOrder\_04 | Vui lòng nhập lý do cụ thể  Message thông báo khi hệ thống không thấy kí tự nào trong ô nhập lý do cụ thể mà shipper đã nhấn gửi |

### Usecase **Xác nhận giao hàng thất bại từ shipper**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Xác nhận giao hàng thất bại từ shipper | **Code** | UC018 |
| **Description** | Cho phép Shipper báo cáo tình trạng giao hàng thất bại về hệ thống khi phát sinh sự cố từ phía khách hàng (không nhận hàng, không bắt máy) | | |
| **Actor** | Shipper | **Trigger** | Shipper bấm nút “Giao hàng thất bại” trong giao diện Chi tiết đơn giao |
| **Pre-condition** | (1) Đơn hàng đang ở trạng thái "Đang giao". | | |
| **Post condition** | Đơn hàng được chuyển trạng thái sang "Giao hàng thất bại" | | |
| **Error situations** | (a) Không đính kèm ảnh bằng chứng khi chọn lý do không liên lạc được | | |
| **System state in error situations** | Gửi MS\_ConfirmDelivery\_02 để yêu cầu Shipper đăng tải ảnh minh chứng | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Xác nhận giao hàng thất bại do Khách hàng từ chối** | | | |
| 1 | Shipper bấm "Giáo hàng thất bại" tại màn hình chi tiết đơn. | 2 | Chuyển sang giao diện xác nhận giao thất bại |
| 3 | Chọn lí do “Khách hàng từ chối nhận” | 4 | Thay đổi trạng thái đơn giao hàng thành “Giao hàng thất bại” và gửi thông báo MS\_FailedDelivery\_01 |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Xác nhận giao hàng thất bại do không liên lạc được với Khách hàng** | | | |
| 3a | Shipper chọn lý do "Không thể liên lạc được với khách hàng". | 4a | Hệ thống hiển thị mục gắn ảnh chụp mình chứng của danh sách cuộc gọi |
| 5a | Shipper đăng tải ảnh minh chứng | 6a | Hệ thống ghi nhận ảnh và thay đổi trạng thái đơn hàng thành “Giao hàng thất bại” và gửi thông báo MS\_FailedDelivery\_01 |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| BR\_deliveryFailed\_01 | Bắt buộc chọn lý do | Hệ thống bắt buộc Shipper phải chọn lí do giao hàng thất bại (khách từ chối nhận, không thể liên lạc được với khách hàng) |
| BR\_deliveryFailed\_02 | Bằng chứng hình ảnh | Nếu chọn "không thể liên lạc được với khách hàng", phải đính kèm thêm ảnh chụp màn hình danh sách cuộc gọi nhớ tới số điện thoại của người nhận |

**System Message**

|  |  |
| --- | --- |
| MS\_FailedDelivery\_01 | Đã xác nhận giao hàng thất bại  Message thông báo khi Shipper xác nhận giao hàng thất bại thành công |

### Usecase **Hủy yêu cầu vận chuyển từ khách hàng**

|  |  |  |  |
| --- | --- | --- | --- |
| **Name** | Hủy yêu cầu vận chuyển từ khách hàng | **Code** | UC19 |
| **Description** | Cho phép khách hàng được quyền chủ động hủy yêu cầu vận chuyển trên ứng dụng di động khi đơn hàng đang ở trạng thái chờ | | |
| **Actor** | Khách hàng | **Trigger** | Khách hàng nhấn nút "Hủy đơn" tại chi tiết đơn hàng thỏa mãn điều kiện hủy |
| **Pre-condition** | Đơn hàng phải đang nằm trong trạng thái "Chờ giao hàng" | | |
| **Post condition** | Đơn hàng bị hủy thành công, trạng thái chuyển sang "Đã hủy" | | |
| **Error situations** | Đơn hàng đã thay đổi trạng thái ngay trước thời điểm bấm nút ( chuyển từ trạng thái chờ đang giao -> đang giao) sẽ xảy ra lỗi | | |
| **System state in error situations** | Hệ thống hiển thị thông báo MSG19 | | |

**Activities**

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Main Flow: Hủy đơn hàng thành công** | | | |
| 1 | Khách hàng chọn đơn hàng đang ở trạng thái "Chờ giao hàng" cần hủy |  |  |
| 2 | Khách hàng thực hiện thao tác "Hủy đơn" và nhập lý do hủy đơn vào ô yêu cầu | 3 | Hệ thống kiểm tra điều kiện trạng thái của đơn hàng. Nếu hợp lệ, hệ thống tự động chuyển trạng thái đơn hàng từ "Chờ giao hàng" sang "Đã hủy" kèm lý do hủy đơn và thông báo thành công |

|  |  |  |  |
| --- | --- | --- | --- |
| **Actor** | | **System** | |
| **Alternative Flow: Hủy đơn thất bại do sai trạng thái** | | | |
| 1 | Khách hàng cố tình ấn nút hủy khi đơn hàng đã được Shipper lấy đi (Trạng thái đã chuyển sang "Đang giao") | 2 | Hệ thống kiểm tra trạng thái thấy không còn là "Chờ giao hàng" nữa, từ chối hành động hủy đơn và hiển thị lỗi MSG19 |

**Business Rules**

|  |  |  |
| --- | --- | --- |
| **Rule No.** | **Rule** | **Description** |
| BR01 | Điều kiện cho phép hủy | Chỉ có thể thao tác hủy đơn khi đơn giao hàng đang ở trạng thái "Chờ giao hàng" |
| BR02 | Chuyển trạng thái hệ thống | Sau khi hủy, hệ thống chuyển trạng thái đơn giao hàng thành "Đã hủy" |

**System Message**

|  |  |
| --- | --- |
| MSG19 | Hệ thống từ chối lệnh hủy đơn, tự động tải lại (refresh) và cập nhật giao diện chi tiết đơn hàng sang trạng thái mới nhất để hiển thị cho khách hàng |

## Sơ đồ khai thác hệ thống (Deployment Diagram)

### Cách thức triển khai

Hệ thống được triển khai dưới dạng ứng dụng di động (Mobile Application), cho phép người dùng tải về thông qua file APK và truy cập trên hệ điều hành Android. Ứng dụng hoạt động trong môi trường mạng WAN (mạng diện rộng) nhằm hỗ trợ truy cập từ mọi nơi.

Ứng dụng sử dụng cơ sở dữ liệu là Firebase, tập trung lưu trữ và xử lý dữ liệu thời gian thực (real-time) để có thể theo dõi đơn giao hàng. Hệ thống được xây dựng theo kiến trúc phân lớp, bao gồm các thành phần giao diện người dùng (frontend), logic nghiệp vụ (backend), và dữ liệu (database).

# LAB 3: THIẾT KẾ DỮ LIỆU
## Chi tiết các bảng

### Bảng **Khách hàng**

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **TT** | **Tên thuộc tính (Field name)** | **Kiểu dữ liệu** | **Độ rộng** | **Not NULL** | **Ràng buộc / Miền giá trị** | **Mã hóa** | **Diễn giải** |
| **1** | **MaKH** | **VARCHAR** | **10** | **Yes** | **PK** | No | Mã khách hàng (duy nhất) |
| 2 | TenKH | NVARCHAR | 50 | **Yes** | - | No | Họ và tên khách hàng |
| 3 | PhoneKH | VARCHAR | 10 | **Yes** | Bắt đầu bằng số 0, đủ 10 chữ số | No | Số điện thoại liên hệ |
| 4 | Email | VARCHAR | 50 | **NO** | Đúng định dạng email (ví dụ: abc@domain.com) | No | Ðịa chỉ email |
| 5 | DiaChi | NVARCHAR | 100 | **NO** | - | No | Địa chỉ giao hàng mặc định |

### Bảng **SHIPPER**

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **TT** | **Tên thuộc tính (Field name)** | **Kiểu dữ liệu** | **Độ rộng** | **Not NULL** | **Ràng buộc / Miền giá trị** | **Mã hóa** | **Diễn giải** |
| **1** | **MaShipper** | **VARCHAR** | **10** | **Yes** | **PK** | No | Mã tài xế (duy nhất) |
| 2 | TenShipper | NVARCHAR | 50 | **Yes** | - | No | Họ và tên tài xế |
| 3 | PhoneShipper | VARCHAR | 10 | **Yes** | Bắt đầu bằng số 0, đủ 10 chữ số | No | Số điện thoại liên hệ |
| 4 | BienSoXe | VARCHAR | 15 | **No** | - | No | Biển số xe |
| 5 | TrangThaiActive | BIT | - | **Yes** | 1: Online, 0: Offline | No | Trạng thái hoạt động của tài xế |
| 6 | ViDoHienTai | DECIMAL | (8,6) | **No** | Từ -90.000000 đến 90.000000 | No | Vĩ độ GPS hiện tại |
| 7 | KinhDoHienTai | DECIMAL | (9,6) | **No** | Từ -180.000000 đến 180.000000 | No | Kinh độ GPS hiện tại |
| 8 | CapNhatLanCuoi | DATETIME | - | **No** | GETDATE() | No | Thời điểm cập nhật vị trí lần cuối |

### Bảng **DIEUPHOIVIEN**

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **TT** | **Tên thuộc tính (Field name)** | **Kiểu dữ liệu** | **Độ rộng** | **Not NULL** | **Ràng buộc / Miền giá trị** | **Mã hóa** | **Diễn giải** |
| **1** | **MaDPV** | **VARCHAR** | **10** | **Yes** | **PK** | No | Mã điều phối viên (duy nhất) |
| 2 | TenDPV | NVARCHAR | 50 | Yes | - | No | Họ và tên điều phối viên |
| 3 | PhoneDPV | VARCHAR | 10 | Yes | Bắt đầu bằng số 0, đủ 10 chữ số | No | Số điện thoại liên hệ |

### Bảng **DONHANG**

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **TT** | **Tên thuộc tính (Field name)** | **Kiểu dữ liệu** | **Độ rộng** | **Not NULL** | **Ràng buộc / Miền giá trị** | **Mã hóa** | **Diễn giải** |
| **1** | **orderId** | **VARCHAR** | **20** | **Yes** | **PK** | No | Mã đơn hàng (duy nhất) |
| 2 | MaKH | VARCHAR | 10 | Yes | FK → KHACHHANG(MaKH) | No | Mã khách hàng đặt đơn |
| 3 | MaShipper | VARCHAR | 10 | No | FK → SHIPPER(MaShipper) | No | Mã tài xế phụ trách (NULL nếu chưa phân công) |
| 4 | MaDPV | VARCHAR | 10 | No | FK → DIEUPHOIVIEN(MaDPV) | No | Mã điều phối viên phân công (NULL nếu chưa phân công) |
| 5 | TenNguoiNhan | NVARCHAR | 50 | Yes | - | No | Tên người nhận hàng |
| 6 | SDTNguoiNhan | VARCHAR | 10 | Yes | Bắt đầu bằng số 0, đủ 10 chữ số | No | Số điện thoại người nhận |
| 7 | DiaChiLay | NVARCHAR | 150 | Yes | - | No | Địa chỉ lấy hàng (dạng văn bản) |
| 8 | ViDoLay | DECIMAL | (8,6) | No | Từ -90.000000 đến 90.000000 | No | Vĩ độ GPS của điểm lấy hàng |
| 9 | KinhDoLay | DECIMAL | (9,6) | No | Từ -180.000000 đến 180.000000 | No | Kinh độ GPS của điểm lấy hàng |
| 10 | DiaChiGiao | NVARCHAR | 150 | Yes | - | No | Địa chỉ giao hàng (dạng văn bản) |
| 11 | ViDoGiao | DECIMAL | (8,6) | No | Từ -90.000000 đến 90.000000 | No | Vĩ độ GPS của điểm giao hàng |
| 12 | KinhDoGiao | DECIMAL | (9,6) | No | Từ -180.000000 đến 180.000000 | No | Kinh độ GPS của điểm giao hàng |
| 13 | KhoiLuong | FLOAT | - | No | > 0 (kg) | No | Trọng lượng hàng hóa |
| 14 | GhiChu | NVARCHAR | 200 | No | - | No | Ghi chú từ khách hàng |
| 15 | TienCOD | DECIMAL | (10,2) | Yes | ≥ 0 | No | Tiền thu hộ khi giao hàng (COD) |
| 16 | PhiShip | DECIMAL | (10,2) | Yes | > 0 | No | Phí vận chuyển |
| 17 | TrangThaiDon | NVARCHAR | 30 | Yes | Chờ phân công, Chờ xác nhận, Chờ giao, Đang giao, Đã giao, Đã hủy, Giao thất bại | No | Trạng thái hiện tại của đơn hàng |
| 18 | ThoiGianTao | DATETIME | - | Yes | DEFAULT GETDATE() | No | Thời điểm tạo đơn |
| 19 | ThoiGianPhanCong | DATETIME | - | No | - | No | Thời điểm phân công cho Shipper |
| 20 | ThoiGianHoanThanh | DATETIME | - | No | - | No | Thời điểm hoàn thành đơn hàng |
| 21 | LyDoHuy | NVARCHAR | 200 | No | - | No | Lý do hủy đơn (nếu có) |
| 22 | DanhMucHang | NVARCHAR | 50 | No | - | No | Danh mục hàng hóa |
| 23 | KichThuoc | VARCHAR | 20 | No | - | No | Kích thước gói hàng (Dài x Rộng x Cao) |
| 24 | SoLuong | INT | - | No | > 0 | No | Số lượng mặt hàng |

### Bảng **HOADON\_MINHCHUNG**

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **TT** | **Tên thuộc tính (Field name)** | **Kiểu dữ liệu** | **Độ rộng** | **Not NULL** | **Ràng buộc / Miền giá trị** | **Mã hóa** | **Diễn giải** |
| **1** | **MaHD** | **VARCHAR** | **10** | **Yes** | **PK** | No | Mã hóa đơn (duy nhất) |
| 2 | orderId | VARCHAR | 20 | Yes | FK → DONHANG(orderId) | No | Mã đơn hàng tương ứng |
| 3 | UrlAnhMinhChung | VARCHAR | 255 | No | - | No | Đường dẫn ảnh minh chứng (lưu trên Cloud) |
| 4 | ThoiGianXacNhan | DATETIME | - | No | - | No | Thời điểm xác nhận giao hàng thành công |
| 5 | TrangThaiTT | NVARCHAR | 30 | No | Chưa thanh toán, Đã thanh toán | No | Trạng thái thanh toán của hóa đơn |
| 6 | PhuongThucTT | NVARCHAR | 30 | No | Mã QR ngân hàng | No | Phương thức thanh toán |
| 7 | ViDoChup | DECIMAL | (8,6) | No | Từ -90.000000 đến 90.000000 | No | Vĩ độ GPS tại thời điểm chụp ảnh |
| 8 | KinhDoChup | DECIMAL | (9,6) | No | Từ -180.000000 đến 180.000000 | No | Kinh độ GPS tại thời điểm chụp ảnh |
| 9 | GhiChuShipper | NVARCHAR | 200 | No | - | No | Ghi chú của Shipper khi chụp ảnh |
| 10 | ViDoXacNhan | DECIMAL | (8,6) | No | Từ -90.000000 đến 90.000000 | No | Vĩ độ GPS tại thời điểm xác nhận giao hàng |
| 11 | KinhDoXacNhan | DECIMAL | (9,6) | No | Từ -180.000000 đến 180.000000 | No | Kinh độ GPS tại thời điểm xác nhận giao hàng |
| 12 | MaGiaoDich | VARCHAR | 50 | No | - | No | Mã giao dịch từ cổng thanh toán điện tử |
| 13 | ThoiDiemThanhToan | DATETIME | - | No | - | No | Thời điểm hoàn tất thanh toán |

### Bảng **LICHSU\_TUCHOI\_DON**

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **TT** | **Tên thuộc tính (Field name)** | **Kiểu dữ liệu** | **Độ rộng** | **Not NULL** | **Ràng buộc / Miền giá trị** | **Mã hóa** | **Diễn giải** |
| **1** | **IdTuChoi** | **INT** | **-** | **Yes** | **PK, IDENTITY(1,1)** | No | Mã định danh tự động tăng |
| 2 | orderId | VARCHAR | 20 | Yes | FK → DONHANG(orderId) | No | Mã đơn hàng bị từ chối |
| 3 | MaShipper | VARCHAR | 10 | Yes | FK → SHIPPER(MaShipper) | No | Mã tài xế đã từ chối đơn |
| 4 | LyDoTuChoi | NVARCHAR | 200 | Yes | - | No | Lý do từ chối |
| 5 | ThoiGianTuChoi | DATETIME | - | Yes | DEFAULT GETDATE() | No | Thời điểm từ chối |

### Bảng **BAOCAO\_GIAO\_THATBAI**

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **TT** | **Tên thuộc tính (Field name)** | **Kiểu dữ liệu** | **Độ rộng** | **Not NULL** | **Ràng buộc / Miền giá trị** | **Mã hóa** | **Diễn giải** |
| **1** | **MaBaoCao** | **INT** | **-** | **Yes** | **PK, IDENTITY(1,1)** | No | Mã báo cáo tự động tăng |
| 2 | orderId | VARCHAR | 20 | Yes | FK → DONHANG(orderId) | No | Mã đơn hàng giao thất bại |
| 3 | MaShipper | VARCHAR | 10 | Yes | FK → SHIPPER(MaShipper) | No | Mã tài xế báo cáo thất bại |
| 4 | LyDoThatBai | NVARCHAR | 200 | **Yes** | Khách từ chối, Không liên lạc được | No | Nguyên nhân giao hàng thất bại |
| 5 | UrlAnhCuocGoi | VARCHAR | 255 | No | - | No | Ảnh chụp màn hình cuộc gọi nhỡ |
| 6 | ThoiGianBaoCao | DATETIME | - | Yes | DEFAULT GETDATE() | No | Thời điểm báo cáo |

## Nội dung bảng tham số

|  |  |  |
| --- | --- | --- |
| **MaThamSo** | **GiaTri** | **GhiChu** |
| TS1 | 60 | Thời gian (giây) hệ thống tự động từ chối tiếp nhận đơn hàng nếu Shipper không thao tác từ chối khi nhận thông báo. |
| TS2 | 60 | Thời gian tối đa (giây) tính từ lúc phân công đơn hàng mà Shipper được quyền từ chối. |
| TS3 | 3 | Số lượng đơn hàng mà một Shipper được phép từ chối trong một ngày làm việc. |
| TS4 | 1 | Phải có ít nhất 1 hình ảnh minh chứng giao hàng khi tải lên. |
| TS5 | 500 | Dung lượng ảnh là 500KB cho ảnh minh chứng |
| TS6 | 20 | Khoảng cách di chuyển tối thiểu để hệ thống gửi tọa độ GPS mới lên Server là 20 mét |

## Các thuộc tính tối ưu tốc độ xử lý

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **TT** | **Thuộc tính** | **Bảng của thuộc tính** | **Bảng của thông tin gốc** | **Xử lý tự động cập nhật** |
| 1 | KinhDo, ViDo | Vị trí Shipper | Vị trí Shipper | Cập nhật ngay khi thiết bị Shipper gửi dữ liệu tọa độ GPS mới lên server. |
| 2 | SLDonDaGiao | Shipper | Shipper | **+1** khi đơn chuyển sang Đã giao. |
| 3 | TongTienThanhToan | Hóa Đơn | Hóa Đơn | Tự động tính toán khi khách hàng bấm đặt hàng |

# LAB 4: THIẾT KẾ GIAO DIỆN
## Giao diện chi tiết
### Màn hình Đăng nhập

**Tên màn hình**: Màn hình đăng nhập

**Ý nghĩa**: Cho phép người dùng xác thực tài khoản để truy cập hệ thống. Sau khi đăng nhập thành công, hệ thống điều hướng đến giao diện phù hợp với vai trò của người dùng (Khách hàng, Shipper hoặc Điều phối viên).

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Nhập Email/Tài khoản | Nhập định danh người dùng để đăng nhập. | Kiểm tra định dạng Email hợp lệ. Bắt buộc nhập. |  |
| 2 | Nhập Mật khẩu | Nhập chuỗi bảo mật của tài khoản. | Ẩn/hiện ký tự mật khẩu khi bấm vào icon con mắt. Bắt buộc nhập. |  |
| 3 | Bấm nút Đăng nhập | Xác thực tài khoản với hệ thống. | Gửi yêu cầu xác thực API. Nếu thành công, điều hướng đến Trang chủ tương ứng với vai trò (Khách/Shipper/Admin). Nếu thất bại, hiển thị thông báo lỗi. | Phím Enter trên bàn phím ảo kích hoạt nút này. |
| 4 | Bấm Đăng ký | Chuyển sang màn hình tạo tài khoản mới. | Điều hướng sang Màn hình Đăng ký tài khoản. | Dành cho người dùng mới chưa có tài khoản. |

### Màn hình Đăng ký

**Tên màn hình**:Màn hình đăng ký tài khoản

**Ý nghĩa**: Cho phép người dùng mới tạo tài khoản bằng cách cung cấp thông tin cá nhân và thiết lập mật khẩu để sử dụng các chức năng của hệ thống.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Nhập Họ tên, Email, SĐT | Cung cấp thông tin cá nhân cơ bản. | Validation kiểm tra định dạng Email và chuẩn hóa SĐT. | Bắt buộc điền đầy đủ. |
| 2 | Nhập & Xác nhận mật khẩu | Thiết lập chuỗi mật khẩu bảo mật. | Kiểm tra độ dài mật khẩu và so khớp giữa 2 ô nhập liệu. | Báo lỗi ngay nếu 2 mật khẩu không trùng khớp. |
| 3 | Bấm Đăng ký | Yêu cầu tạo tài khoản mới. | Gửi dữ liệu đăng ký tới Backend. Nếu thành công, hiển thị thông báo thành công và chuyển về Màn hình Đăng nhập. |  |
| 4 | Bấm Quay lại đăng nhập | Hủy thao tác đăng ký. | Điều hướng về Màn hình Đăng nhập. |  |

### Màn hình Trang chủ của khách hàng

**Tên màn hình**: Màn hình Trang chủ của khách hàng

**Ý nghĩa**: Là màn hình chính của khách hàng, hiển thị danh sách đơn hàng đã tạo và cung cấp các chức năng như tạo đơn mới, xem chi tiết đơn hàng và đăng xuất.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Bấm Tạo đơn | Bắt đầu quy trình đặt đơn vận chuyển mới. | Điều hướng tới Màn hình Đặt đơn. | Thao tác nhanh trên Trang chủ. |
| 2 | Chọn một thẻ đơn hàng | Xem thông tin chi tiết đơn hàng đã tạo. | Điều hướng tới Màn hình Chi tiết đơn hàng (Khách hàng). | Lấy ID đơn hàng làm tham số. |
| 3 | Vuốt danh sách đơn | Xem danh sách các đơn hàng đã tạo. | Cuộn trang và tải thêm dữ liệu (Pagination/Lazy load). | Danh sách sắp xếp theo thời gian mới nhất. |
| 4 | Bấm Đăng xuất | Thoát khỏi tài khoản hiện tại. | Xóa token xác thực, chuyển về Màn hình Đăng nhập. | Đặt ở góc trên AppBar. |

### Màn hình Hồ sơ khách hàng

**Tên màn hình**: Màn hình Hồ sơ khách hàng

**Ý nghĩa**: Hiển thị thông tin cá nhân của khách hàng, giúp người dùng kiểm tra thông tin tài khoản và truy cập chức năng chỉnh sửa hồ sơ.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Thay đổi Họ tên/SĐT/Địa chỉ | Cập nhật các thông tin cá nhân. | Ghi nhận dữ liệu mới trên các ô Input. Kiểm tra hợp lệ dữ liệu đầu vào. |  |
| 2 | Bấm Lưu thay đổi | Gửi thông tin đã cập nhật lên hệ thống. | Gọi API cập nhật thông tin. Hiển thị thông báo thành công và chuyển về Màn hình Hồ sơ. | Phản hồi lỗi nếu kết nối thất bại. |
| 3 | Bấm nút Back | Hủy chỉnh sửa. | Quay lại Màn hình Hồ sơ khách hàng mà không lưu thay đổi. |  |

### Màn hình Chỉnh sửa thông tin tài khoản

**Tên màn hình**: Màn hình Chỉnh sửa thông tin tài khoản

**Ý nghĩa**: Cho phép khách hàng cập nhật thông tin cá nhân như họ tên, số điện thoại và địa chỉ

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| STT | Thao tác | Ý nghĩa | Xử lý liên quan | Ghi chú |
| 1 | Nhập thông tin người gửi/nhận | Cung cấp tên, SĐT, địa chỉ lấy và giao hàng. | Validate địa chỉ, số điện thoại. Tự động tính khoảng cách khi điền xong địa chỉ. | Bắt buộc điền đầy đủ. |
| 2 | Nhập thông tin hàng hóa & Thanh toán | Cung cấp trọng lượng, loại hàng, người trả cước. | Hệ thống tự động tính cước phí vận chuyển dự kiến dựa trên địa chỉ và khối lượng. | Phí cước cập nhật tức thì. |
| 3 | Bấm Xác nhận đặt đơn | Gửi yêu cầu tạo đơn vận chuyển mới. | Lưu đơn hàng với trạng thái Chờ phân công, sau đó chuyển sang Chi tiết đơn hàng. | Hiển thị dialog xác nhận trước khi gửi. |

### Màn hình Chi tiết đơn hàng

**Tên màn hình**: Màn hình Chi tiết đơn hàng

**Ý nghĩa**: Hiển thị đầy đủ thông tin của đơn hàng bao gồm trạng thái, lộ trình, phí vận chuyển và các thao tác như theo dõi hoặc hủy đơn (nếu đủ điều kiện).

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Xem thông tin chi tiết | Kiểm tra trạng thái, lộ trình, phí cước đơn hàng. | Hiển thị chi tiết theo mã đơn hàng. | Read-only. |
| 2 | Bấm Theo dõi đơn | Mở bản đồ theo dõi tiến trình. | Điều hướng sang Màn hình Theo dõi đơn hàng. | Chỉ khả dụng khi đơn đang vận chuyển. |
| 3 | Bấm Hủy đơn | Hủy yêu cầu đặt đơn. | Cập nhật trạng thái thành Đã hủy nếu đủ điều kiện nghiệp vụ. | Chỉ hiển thị khi đơn chưa được lấy. |

### Màn hình Theo dõi đơn hàng

**Tên màn hình**: Màn hình Theo dõi đơn hàng

**Ý nghĩa**: Cho phép khách hàng theo dõi vị trí và tiến trình giao hàng theo thời gian thực trên bản đồ, đồng thời xem thông tin của Shipper đang thực hiện đơn hàng.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Kéo/Phóng to/Thu nhỏ bản đồ | Quan sát lộ trình và vị trí thực tế của Shipper. | Tương tác trên bản đồ OSM, cập nhật vị trí theo thời gian thực. | Cần Internet và GPS. |
| 2 | Xem thông tin Shipper | Lấy thông tin liên hệ tài xế. | Hiển thị tên, SĐT và biển số xe. | Cho phép gọi nhanh SĐT. |
| 3 | Bấm nút Back | Thoát giao diện theo dõi. | Quay lại Chi tiết đơn hàng hoặc Trang chủ. |  |

### Màn hình Trang chủ của Điều phối viên(Tab điều phối đơn)

**Tên màn hình**: Màn hình Trang chủ của Điều phối viên(Tab điều phối đơn)

**Ý nghĩa**: Hiển thị các đơn hàng chưa được phân công Shipper và cho phép Điều phối viên thực hiện phân công hoặc hủy đơn khi cần thiết.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Chuyển giữa các Tab | Xem đơn theo từng trạng thái. | Tải danh sách đơn tương ứng. | 4 Tab: Chờ phân công, Đang giao, Đã giao, Đã hủy. |
| 2 | Bấm PHÂN CÔNG | Mở danh sách lựa chọn Shipper. | Hiển thị Dialog điều phối Shipper. | Thực hiện trên từng đơn. |
| 3 | Bấm HỦY ĐƠN | Hủy đơn từ phía Admin. | Chuyển trạng thái sang Đã hủy và lưu lý do. | Cần xác nhận qua Dialog. |

### Màn hình Trang chủ của Điều phối viên(Điều phối shipper)

**Tên màn hình**: Màn hình Trang chủ của Điều phối viên(Điều phối shipper)

**Ý nghĩa**: Hỗ trợ Điều phối viên lựa chọn Shipper phù hợp để giao đơn dựa trên vị trí, trạng thái hoạt động hoặc khoảng cách đến điểm lấy hàng.
**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Xem danh sách Shipper khả dụng | Chọn Shipper tối ưu. | Lấy danh sách Shipper khả dụng | Sắp xếp theo khoảng cách gần nhất. |
| 2 | Bấm Chọn Shipper | Gán đơn cho Shipper. | Cập nhật người nhận đơn, chuyển trạng thái và gửi thông báo. | Đóng Dialog sau khi thành công. |
| 3 | Chạm ngoài Popup | Đóng cửa sổ. | Hủy thao tác phân công. | Giữ nguyên trạng thái đơn. |

### Màn hình Trang chủ của Điều phối viên(Tab Đang giao)

**Tên màn hình**: Màn hình Trang chủ của Điều phối viên(Tab Đang giao)

**Ý nghĩa**: Hiển thị danh sách các đơn hàng đang được vận chuyển để Điều phối viên theo dõi tiến độ và xử lý các tình huống phát sinh.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Xem danh sách đơn đang vận chuyển | Giám sát đơn hàng. | Hiển thị đơn đang giao và Shipper phụ trách. | Cập nhật theo thời gian thực. |
| 2 | Bấm HỦY ĐƠN khẩn cấp | Can thiệp khi có sự cố. | Cập nhật trạng thái Đã hủy và thông báo cho Shipper, Khách hàng. | Yêu cầu nhập lý do hủy. |

### Màn hình Trang chủ của Điều phối viên(Tab Đã giao)

**Tên màn hình**:Màn hình Trang chủ của Điều phối viên(Tab Đã giao)

**Ý nghĩa**: Hiển thị lịch sử các đơn hàng đã hoàn thành, hỗ trợ Điều phối viên tra cứu và kiểm tra thông tin vận chuyển.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Vuốt xem danh sách | Kiểm tra lịch sử đơn thành công. | Tải danh sách đơn Đã giao. | Dữ liệu chỉ đọc. |
| 2 | Chọn một thẻ đơn | Xem chi tiết đơn | Chuyển tới màn hình chi tiết. |  |

### Màn hình Trang chủ của Điều phối viên(Tab Đã hủy)

**Tên màn hình**: Màn hình Trang chủ của Điều phối viên(Tab Đã hủy)

**Ý nghĩa**: Hiển thị danh sách các đơn hàng đã bị hủy cùng nguyên nhân hủy, phục vụ việc theo dõi và thống kê.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Xem danh sách đơn đã hủy | Theo dõi các đơn không hoàn thành. | Hiển thị danh sách đơn bị hủy. |  |
| 2 | Chọn một thẻ đơn | Xem thông tin chi tiết đơn | Hiển thị chi tiết lý do hủy. |  |

### Màn hình Trang chủ của Shipper(Tab Đơn mới)

**Tên màn hình**: Màn hình Trang chủ của Shipper(Tab Đơn mới)

**Ý nghĩa**: Hiển thị các đơn hàng mới được phân công để Shipper quyết định nhận hoặc từ chối trong khoảng thời gian quy định.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Bấm XÁC NHẬN | Nhận đơn được điều phối. | Cập nhật trạng thái sang Chờ giao. | Phải thao tác trước khi hết thời gian. |
| 2 | Bấm TỪ CHỐI | Từ chối nhận đơn. | Trả đơn về Chờ phân công. |  |
| 3 | Quan sát đồng hồ đếm ngược | Theo dõi thời gian nhận đơn. | Tự động từ chối nếu hết thời gian. | Tránh giữ đơn quá lâu. |

### Màn hình Trang chủ của Shipper(Tab Chờ giao)

**Tên màn hình**:Màn hình Trang chủ của Shipper(Tab Chờ giao)

**Ý nghĩa**: Hiển thị các đơn hàng Shipper đã nhận nhưng chưa bắt đầu giao, giúp quản lý danh sách công việc cần thực hiện.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Xem danh sách đơn đã nhận | Kiểm tra các đơn đang chờ xử lý. | Tải danh sách đơn đã nhận. |  |
| 2 | Bấm vào thẻ đơn hàng | Thực hiện quy trình giao hàng. | Điều hướng tới Chi tiết đơn hàng Shipper. |  |

### Màn hình Chi tiết đơn hàng

**Tên màn hình**: Màn hình Chi tiết đơn hàng

**Ý nghĩa**: Hiển thị đầy đủ thông tin của đơn hàng để Shipper theo dõi, bao gồm thông tin người gửi, người nhận, ghi chú, tiền COD và hỗ trợ liên hệ nhanh với khách hàng.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Xem đầy đủ thông tin đơn hàng | Kiểm tra thông tin người gửi, người nhận, ghi chú và tiền COD. | Hiển thị chi tiết đơn hàng từ cơ sở dữ liệu theo ID. | Chế độ xem (Read-only). |
| 2 | Bấm Gọi điện cho Khách / Người gửi | Liên hệ nhanh với người gửi hoặc người nhận. | Mở trình gọi điện mặc định trên điện thoại với số điện thoại tương ứng. | Thao tác nhanh, thuận tiện cho Shipper. |
| 3 | Bấm nút Back | Quay lại màn hình danh sách trước đó. | Điều hướng về Màn hình Trang chủ Shipper. |  |

### Màn hình Xem bản đồ

**Tên màn hình**: Màn hình Xem bản đồ

**Ý nghĩa**: Cung cấp bản đồ dẫn đường theo thời gian thực, giúp Shipper xác định lộ trình tối ưu đến điểm lấy hoặc giao hàng, đồng thời hỗ trợ cập nhật trạng thái khi đã đến nơi.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Quan sát bản đồ lộ trình | Xem vị trí hiện tại của Shipper và điểm lấy/giao hàng. | Tích hợp bản đồ (OSM/Google Maps), vẽ đường đi ngắn nhất từ vị trí Shipper đến địa điểm mục tiêu. | Cần bật vị trí (GPS) và kết nối mạng. |
| 2 | Kéo / Phóng to / Thu nhỏ bản đồ | Điều chỉnh góc nhìn bản đồ để quan sát chi tiết tuyến đường. | Xử lý tương tác cảm ứng trên giao diện bản đồ realtime. |  |
| 3 | Bấm nút Mở chỉ đường (Google Maps/OSM) | Chuyển sang ứng dụng bản đồ chuyên dụng để dẫn đường bằng giọng nói. | Mở Intent/Deep Link chuyển hướng sang ứng dụng bản đồ ngoài với tọa độ điểm đến. | Hỗ trợ Shipper di chuyển an toàn khi đang lái xe. |
| 4 | Bấm nút Đã đến nơi | Xác nhận Shipper đã tới địa điểm lấy hoặc giao hàng. | Cập nhật mốc thời gian đến nơi lên hệ thống, gửi thông báo tới Khách hàng và Admin. | Chuyển tiếp sang bước giao hàng hoặc gọi khách. |
| 5 | Bấm nút Back | Quay lại màn hình danh sách hoặc chi tiết đơn hàng. | Điều hướng trở về giao diện trước đó. |  |

### Màn hình Xác nhận giao hàng thành công/thất bại

**Tên màn hình**: Màn hình Xác nhận giao hàng thành công/thất bại

**Ý nghĩa**: Cho phép Shipper xác nhận kết quả giao hàng, tải lên bằng chứng giao hàng hoặc ghi nhận lý do giao thất bại để cập nhật trạng thái đơn hàng trên hệ thống.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Chọn Giao thành công / Giao thất bại | Xác định kết quả giao hàng thực tế. | Thay đổi giao diện form nhập liệu tương ứng với kết quả được chọn. | Bắt buộc chọn 1 trong 2. |
| 2 | Tải ảnh chụp bằng chứng / Chữ ký | Cung cấp minh chứng cho kết quả giao hàng. | Mở Camera hoặc Thư viện để tải ảnh lên server lưu trữ. | Bắt buộc đối với Giao thành công. |
| 3 | Chọn lý do (Nếu thất bại) | Ghi nhận nguyên nhân không giao được hàng. | Lưu mã lý do (Khách không nghe máy, sai địa chỉ, khách hủy, ...). | Bắt buộc nếu chọn Giao thất bại. |
| 4 | Bấm Xác nhận hoàn tất | Gửi kết quả cuối cùng lên hệ thống. | Cập nhật trạng thái đơn thành Đã giao hoặc Giao thất bại, đồng thời thông báo cho Khách hàng và Admin. | Chuyển đơn về Tab Lịch sử sau khi hoàn tất. |

### Màn hình Trang chủ của Shipper(Tab Đang giao)

**Tên màn hình**: Màn hình Trang chủ của Shipper(Tab Đang giao)

**Ý nghĩa**: Hiển thị các đơn hàng đang trong quá trình vận chuyển, đồng thời hỗ trợ Shipper mở bản đồ chỉ đường và cập nhật trạng thái giao hàng.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Xem danh sách đơn đang giao | Theo dõi các đơn hàng đang trong tiến trình vận chuyển đến người nhận. | Tải danh sách đơn hàng có trạng thái Đang giao do Shipper đảm nhận. |  |
| 2 | Bấm Mở bản đồ / Chỉ đường | Điều hướng đến địa chỉ giao hàng. | Mở ứng dụng bản đồ (OSM/Google Maps) với tọa độ người nhận. | Hỗ trợ định vị realtime. |
| 3 | Bấm Cập nhật trạng thái | Tiến hành xác nhận kết quả giao hàng. | Điều hướng tới Màn hình Xác nhận giao hàng thành công/thất bại. |  |

### Màn hình Trang chủ của Shipper(Tab Lịch sử)

**Tên màn hình**: Màn hình Trang chủ của Shipper(Tab Lịch sử)

**Ý nghĩa**: Hiển thị lịch sử các đơn hàng mà Shipper đã xử lý, bao gồm giao thành công, giao thất bại hoặc bị hủy.

**Bảng mô tả chi tiết**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **STT** | **Thao tác** | **Ý nghĩa** | **Xử lý liên quan** | **Ghi chú** |
| 1 | Xem danh sách lịch sử | Kiểm tra các đơn đã xử lý. | Tải dữ liệu lịch sử hoạt động. | Phân biệt trạng thái bằng màu sắc chip. |
| 2 | Chạm xem chi tiết đơn | Kiểm tra thông tin hoặc bằng chứng giao hàng. | Hiển thị màn hình chi tiết lịch sử đơn. |  |

# LAB 5: Tổng Kết

### **Kết quả đạt được**

* Đã xây dựng ứng dụng LogiRoute bằng Flutter.
* Hoàn thành các chức năng chính:
  + Đăng nhập/Đăng ký.
  + Đặt đơn vận chuyển.
  + Phân công đơn hàng.
  + Nhận đơn.
  + Cập nhật trạng thái giao hàng.
  + Theo dõi tiến độ đơn hàng.
  + Theo dõi vị trí shipper trên OpenStreetMap.
  + Xem tuyến đường giao hàng.
  + Hủy đơn, từ chối đơn, xác nhận giao hàng thất bại.
  + Thanh toán trực tuyến
  + Tích hợp Camera để chụp ảnh minh chứng
  + Tích hợp GPS và realtime database theo dõi vị trí shipper
* Thiết kế giao diện theo đúng các màn hình đã xây dựng ở LAB 4.
* Áp dụng OpenStreetMap để hiển thị bản đồ và tuyến đường.

### **Hạn chế**

* Chưa tích hợp nhiều cổng thanh toán.
* Chưa triển khai push notification.
* Chưa triển khai đầy đủ các tính năng thống kê
* Chưa tối ưu bảo mật ở quy mô lớn
* Chưa kiểm thử trên quy mô lớn
* Chưa phát triển phiên bản đa nền tảng
