## Đáp án tối ưu: Phương án C
## Lý do chọn C
- Phương án C giữ nguyên vector_store với vector(1536) ở cả Local và Production, đồng thời chọn model embedding Local có output 1536 chiều.

-Điều này phù hợp nhất vì:
 - Không thay đổi schema Database Production hiện tại.
 - Tránh lỗi dimension mismatch giữa vector 384 và 1536.
 - Dev và Prod sử dụng cùng dimension, giúp kết quả code và cấu trúc dữ liệu nhất quán.
 - Không cần đổi bảng hoặc chạy SQL migration mỗi lần chuyển môi trường.
 - Có thể dùng Spring Profiles để thay đổi model/provider, nhưng không thay đổi contract của Vector Store.
 - Dễ bảo trì và triển khai lâu dài.
## Phân tích phương án A
### Cách làm
- Local:embedding vector(384)
- Production: embedding vector(1536)
### Nhược điểm
- Đây là phương án không tối ưu vì schema của cùng một bảng bị thay đổi qua lại.
- Ví dụ:

Local
vector(1536)
      ↓
ALTER
      ↓
vector(384)
      ↓
Deploy Production
      ↓
ALTER
      ↓
vector(1536)

- Rủi ro:
  - Dễ quên chạy migration khi deploy.
  - Có thể gây downtime hoặc lỗi migration.
  - Dữ liệu vector cũ có dimension khác không thể sử dụng trực tiếp.
  - Code Dev/Prod không còn cùng một schema.
  - Nếu chạy nhầm script trên Production có thể gây sự cố nghiêm trọng.
  - Việc đổi dimension không phải là thao tác chuyển đổi dữ liệu đơn giản; vector 384 không thể tự động trở thành vector 1536 bằng cách đổi kiểu.
## Phân tích phương án B
- Phương án B tạo:
vector_store_local  → vector(384)
vector_store_prod   → vector(1536)
### Ưu điểm
- Không làm thay đổi bảng Production.
- Local có thể sử dụng all-minilm.
- Hai môi trường được tách biệt dữ liệu.
### Nhược điểm
- Phải duy trì hai bảng vector store.
- Cấu hình tên bảng và dimension phải đồng bộ chính xác.
-Code triển khai phức tạp hơn.
- Nếu ứng dụng dùng tên bảng động qua @Value, cần bảo đảm property đó thực sự được Spring AI/PGVector hỗ trợ ở đúng version đang sử dụng.
- Dữ liệu Local và Production có dimension khác nhau nên không thể dễ dàng chuyển dữ liệu vector giữa hai môi trường.
- Khi phát triển thêm môi trường Staging/Testing sẽ tiếp tục phát sinh thêm cấu hình/bảng.