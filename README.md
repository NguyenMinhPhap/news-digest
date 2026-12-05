giới thiệu: news digest là dự án python tự động thu thập tin tức từ cafe f và các trang bất động sản, phần loại theo chủ đề, sau đó gửi email tổng hợp vào gamil mỗi ngày vào lúc 7 giờ sáng( giờ vietnam). Dự án chạy bằng github actions nên không cần bật máy tính. Giờ gửi được điều khiển bởi dịch vụ hẹn giờ cron_job.org đảm bảo đúng giờ.
tính năng chính: - lấy tin từ 10 nguồn(RSS VÀ HTML), chỉ giữ các tin trong 26 giờ gần nhất
                 - loại bỏ các tin trùng lâp theo đường dẫn và tiêu đề.
                 - nhóm tin tài chính theo từng chuyên mục của cafef.
                 - tự động phân loại tin bất động sản thành 3 mục bằng từ khoá
                 - gửi email định dạng HTM kèm văn bản thuần qua gmai
Nguồn tin: - tài chính: cafef( chứng khoán,vĩ mô,ngân hàng, doanh nghiệp),lấy qua RSS
           - bất động sản: cafef mục bất động sản, lấy qua RSS
           - bất động sản: VnExpress mục bất động sản, lấy qua RSS
           - bất động sản: dân trí mục bất động sản, lấy qua RSS
           - bất động sản: tuổi trẻ nhà đất, lấy qua RSS.
           - bất động sảnL vietnamnet mục bất động sản, lấy qua RSS
           - bất động sản: batdongsan.com.vn mục tin tức, trích xuất trực tiếp từ HTML
4, Cách phân loại tin bất dộng sản: tiêu đề mỗi bài viết được so khớp với danh từ khoá theo thứ tự ưu tiên, bài chứa từ khoá chính sách được xếp vào hạng mục thứ nhất, bài chứa khoá về giá và giao dịch đưỡc xếp vào hạng mục thứ hai,các bài còn lại đượ xếp vào hạng mục thứ ba.
- chính sách-pháp lý bất động sản: luật, nghị định,thông tư, quy hoạch, sổ đỏ, bảng giá đất, lãi suất, tín dụng.
- giá-nguồn cung- giao dịch bất động sản: giá, nguồn cung, giao dịch, mở bán, căn hộ, chung cư, đất nền, đấu giá
- thị trường- doanh nghiệp bất dộng sản : các tin còn lại
danh sách từ khoá nằm trong 2 biến POLICY_KW VÀ PRICE_KW
